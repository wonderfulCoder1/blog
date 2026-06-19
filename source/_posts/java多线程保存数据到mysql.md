---
title: java多线程保存数据到mysql
date: 2026-06-19 17:29:18
tags:
  - java
  - JUC 
---

# 多线程保存数据到mysql

当有很多数据需要立即保存时，直接使用 `batchSaveTestMapper.insertBatch(dataList)`效率很差，可以考虑使用多线程方式批量保存数据

但是随之而来就存在一些问题，如何保存事务，多个线程批量保存，第一个线程保存成功了，而第二个失败了，第二个能够回滚成功，但是第一个已经提交了，这样并不是我们期望的。

1. 我们可以使用补偿方式来解决，当中途的一个线程失败后，我们可以再写一些sql，抵消造成的影响，一般是删除语句
2. 前面的线程都在保存好，但是没有提交时阻塞，等待最后一个线程保存完成，这里的阻塞使用`CountDownLatch` 实现 <code style="color:red"> 注意 这里需要保证所有线程同时执行，而不能有等待，即要保证线程数量和每批次数量合理，以及链接池允许的最大连接数合理</code>

经过实际测试，10w条数据，单线程插入需要10s，而多线程则需要3s，提升了大概3倍

## 补偿方式

### 事务工具类

该工具类可以简化我们使用`spring`的事务

```java
/**
 * 批量保存事务执行器（供 AOP 代理调用，保证 @Transactional 生效）
 *
 * @author ruoyi
 */
@Component
public class TransactionBatchExecutor {

    /**
     * 在单个事务中执行（整体原子性）
     */
    @Transactional(rollbackFor = Exception.class)
    public void executeInTransaction(Runnable action) {
        action.run();
    }

    /**
     * 在新事务中执行（分片独立事务）
     */
    @Transactional(rollbackFor = Exception.class, propagation = Propagation.REQUIRES_NEW)
    public void executeInNewTransaction(Runnable action) {
        action.run();
    }

}
```

### 核心方法

```java
package org.dromara.web.util;

import cn.hutool.core.collection.CollUtil;
import cn.hutool.core.collection.ListUtil;
import lombok.AccessLevel;
import lombok.NoArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.dromara.common.core.exception.ServiceException;
import org.dromara.common.core.utils.SpringUtils;
import org.dromara.common.core.utils.reflect.ReflectUtils;
import org.dromara.common.mybatis.core.mapper.BaseMapperPlus;
import org.springframework.core.task.VirtualThreadTaskExecutor;

import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicReference;
import java.util.function.Consumer;

/**
 * 多线程分片批量保存工具类
 * <p>
 * Spring 无法跨线程共享同一 JDBC 事务，因此多线程模式采用
 * 「并行提交 + 失败补偿回滚」实现全部成功或全部失败语义。
 * <ul>
 *     <li>{@link #parallelSave}：多线程并行，任一分片失败则回滚所有已成功分片</li>
 *     <li>{@link #transactionalSave}：单线程单事务顺序保存（备选方案）</li>
 * </ul>
 *
 * @author ruoyi
 */
@Slf4j
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class ParallelBatchSaveUtils {

    /**
     * 默认分片大小
     */
    private static final int DEFAULT_BATCH_SIZE = 500;

    /**
     * 默认并行度
     */
    private static final int DEFAULT_PARALLELISM = Math.max(2, Runtime.getRuntime().availableProcessors());

    private static TransactionBatchExecutor getExecutor() {
        return SpringUtils.getBean(TransactionBatchExecutor.class);
    }

    /**
     * 多线程分片批量保存，任一分片失败则回滚所有已成功分片
     *
     * @param data           待保存数据
     * @param saveAction     分片保存逻辑
     * @param rollbackAction 分片回滚逻辑（如按 ID 批量删除）
     */
    public static <T> void parallelSave(Collection<T> data, Consumer<List<T>> saveAction,
                                        Consumer<List<T>> rollbackAction) {
        parallelSave(data, saveAction, rollbackAction, DEFAULT_BATCH_SIZE, DEFAULT_PARALLELISM);
    }

    /**
     * 多线程分片批量保存，任一分片失败则回滚所有已成功分片
     * <p>
     * 执行流程：
     * <ol>
     *     <li>将数据分片后多线程并行保存，每个分片在独立事务中提交</li>
     *     <li>任一分片失败时，标记全局失败并等待所有线程结束</li>
     *     <li>对已成功提交的分片按逆序执行 {@code rollbackAction} 补偿回滚</li>
     * </ol>
     *
     * @param data           待保存数据
     * @param saveAction     分片保存逻辑
     * @param rollbackAction 分片回滚逻辑（如按 ID 批量删除）
     * @param batchSize      分片大小
     * @param parallelism    并行线程数
     */
    public static <T> void parallelSave(Collection<T> data, Consumer<List<T>> saveAction,
                                        Consumer<List<T>> rollbackAction,
                                        int batchSize, int parallelism) {
        if (rollbackAction == null) {
            throw new ServiceException("多线程批量保存必须提供 rollbackAction 以保证失败时能够回滚");
        }
        List<List<T>> partitions = partition(data, batchSize);
        if (partitions.isEmpty()) {
            return;
        }
        TransactionBatchExecutor executor = getExecutor();
        ExecutorService threadPool = createExecutor(parallelism);
        AtomicBoolean failed = new AtomicBoolean(false);
        AtomicReference<Throwable> firstError = new AtomicReference<>();
        CopyOnWriteArrayList<List<T>> successPartitions = new CopyOnWriteArrayList<>();
        try {
            CompletableFuture<?>[] futures = partitions.stream()
                .map(partition -> CompletableFuture.runAsync(
                    () -> executePartition(executor, partition, saveAction, rollbackAction,
                        failed, firstError, successPartitions),
                    threadPool))
                .toArray(CompletableFuture[]::new);
            CompletableFuture.allOf(futures).join();
        } finally {
            shutdownExecutor(threadPool);
        }
        if (failed.get()) {
            compensate(successPartitions, rollbackAction);
            throw toServiceException("多线程批量保存失败，已回滚所有已成功分片", firstError.get());
        }
    }

    /**
     * 单事务内顺序分片批量保存（整体原子性，非多线程）
     *
     * @param data       待保存数据
     * @param saveAction 分片保存逻辑
     */
    public static <T> void transactionalSave(Collection<T> data, Consumer<List<T>> saveAction) {
        transactionalSave(data, saveAction, DEFAULT_BATCH_SIZE);
    }

    /**
     * 单事务内顺序分片批量保存（整体原子性，非多线程）
     *
     * @param data       待保存数据
     * @param saveAction 分片保存逻辑
     * @param batchSize  分片大小
     */
    public static <T> void transactionalSave(Collection<T> data, Consumer<List<T>> saveAction, int batchSize) {
        List<List<T>> partitions = partition(data, batchSize);
        if (partitions.isEmpty()) {
            return;
        }
        getExecutor().executeInTransaction(() -> {
            for (List<T> partition : partitions) {
                saveAction.accept(partition);
            }
        });
    }

    /**
     * 多线程分片批量插入，失败时按主键自动回滚
     */
    public static <T> void parallelInsertBatch(BaseMapperPlus<T, ?> mapper, Collection<T> data) {
        parallelInsertBatch(mapper, data, DEFAULT_BATCH_SIZE, DEFAULT_PARALLELISM);
    }

    /**
     * 多线程分片批量插入，失败时按主键自动回滚
     */
    public static <T> void parallelInsertBatch(BaseMapperPlus<T, ?> mapper, Collection<T> data,
                                               int batchSize, int parallelism) {
        parallelSave(data, partition -> {
            if (!mapper.insertBatch(partition)) {
                throw new ServiceException("批量插入失败");
            }
        }, partition -> rollbackInsertBatch(mapper, partition), batchSize, parallelism);
    }

    /**
     * 单事务内分片批量插入（整体原子性，非多线程）
     */
    public static <T> void transactionalInsertBatch(BaseMapperPlus<T, ?> mapper, Collection<T> data) {
        transactionalInsertBatch(mapper, data, DEFAULT_BATCH_SIZE);
    }

    /**
     * 单事务内分片批量插入（整体原子性，非多线程）
     */
    public static <T> void transactionalInsertBatch(BaseMapperPlus<T, ?> mapper, Collection<T> data, int batchSize) {
        transactionalSave(data, partition -> {
            if (!mapper.insertBatch(partition)) {
                throw new ServiceException("批量插入失败");
            }
        }, batchSize);
    }

    private static <T> void executePartition(TransactionBatchExecutor executor, List<T> partition,
                                             Consumer<List<T>> saveAction, Consumer<List<T>> rollbackAction,
                                             AtomicBoolean failed, AtomicReference<Throwable> firstError,
                                             CopyOnWriteArrayList<List<T>> successPartitions) {
        if (failed.get()) {
            return;
        }
        try {
            executor.executeInNewTransaction(() -> {
                if (failed.get()) {
                    throw new ServiceException("其他分片已失败，终止当前分片保存");
                }
                saveAction.accept(partition);
                if (failed.get()) {
                    throw new ServiceException("其他分片已失败，终止当前分片保存");
                }
            });
            successPartitions.add(partition);

        } catch (Exception ex) {
            failed.set(true);
            firstError.compareAndSet(null, ex);
        }
    }

    private static <T> List<List<T>> partition(Collection<T> data, int batchSize) {
        if (CollUtil.isEmpty(data)) {
            return List.of();
        }
        if (batchSize <= 0) {
            throw new ServiceException("分片大小必须大于 0");
        }
        return ListUtil.partition(new ArrayList<>(data), batchSize);
    }

    private static <T> void rollbackInsertBatch(BaseMapperPlus<T, ?> mapper, List<T> partition) {
        List<Long> ids = extractIds(partition);
        if (CollUtil.isNotEmpty(ids)) {
            mapper.deleteByIds(ids);
        }
    }

    private static <T> List<Long> extractIds(List<T> partition) {
        List<Long> ids = new ArrayList<>(partition.size());
        for (T entity : partition) {
            Object id = ReflectUtils.getFieldValue(entity, "id");
            if (id == null) {
                continue;
            }
            if (id instanceof Long longId) {
                ids.add(longId);
            } else if (id instanceof Number number) {
                ids.add(number.longValue());
            }
        }
        return ids;
    }

    private static <T> void compensate(CopyOnWriteArrayList<List<T>> successPartitions,
                                       Consumer<List<T>> rollbackAction) {
        if (CollUtil.isEmpty(successPartitions)) {
            return;
        }
        TransactionBatchExecutor executor = getExecutor();
        List<List<T>> reversed = new ArrayList<>(successPartitions);
        List<Throwable> rollbackErrors = new ArrayList<>();
        for (int i = reversed.size() - 1; i >= 0; i--) {
            List<T> partition = reversed.get(i);
            try {
                executor.executeInNewTransaction(() -> rollbackAction.accept(partition));
            } catch (Exception ex) {
                log.error("分片补偿回滚失败, size={}", partition.size(), ex);
                rollbackErrors.add(ex);
            }
        }
        if (CollUtil.isNotEmpty(rollbackErrors)) {
            throw new ServiceException("部分分片补偿回滚失败，请人工核查数据")
                .setDetailMessage(rollbackErrors.get(0).getMessage());
        }
    }

    private static ExecutorService createExecutor(int parallelism) {
        int poolSize = Math.max(1, parallelism);
        ThreadFactory threadFactory;
        if (SpringUtils.isVirtual()) {
            threadFactory = new VirtualThreadTaskExecutor("parallel-batch-save-").getVirtualThreadFactory();
        } else {
            threadFactory = runnable -> {
                Thread thread = new Thread(runnable);
                thread.setName("parallel-batch-save-" + thread.getId());
                thread.setDaemon(true);
                return thread;
            };
        }
        return Executors.newFixedThreadPool(poolSize, threadFactory);
    }

    private static void shutdownExecutor(ExecutorService executor) {
        executor.shutdown();
    }

    private static ServiceException toServiceException(String message, Throwable error) {
        if (error instanceof ServiceException serviceException) {
            return serviceException;
        }
        if (error == null) {
            return new ServiceException(message);
        }
        return new ServiceException(message + ": " + error.getMessage()).setDetailMessage(error.toString());
    }

}

```

## 阻塞方式

### 工具类

```java

import cn.hutool.core.collection.CollUtil;
import cn.hutool.core.collection.ListUtil;
import lombok.AccessLevel;
import lombok.NoArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.dromara.common.core.exception.ServiceException;
import org.dromara.common.core.utils.SpringUtils;
import org.springframework.core.task.VirtualThreadTaskExecutor;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.TransactionDefinition;
import org.springframework.transaction.TransactionStatus;
import org.springframework.transaction.support.DefaultTransactionDefinition;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicReference;

/**
 * 基于 Spring {@link PlatformTransactionManager} 的多线程分片事务工具。
 * <p>
 * 执行流程：
 * <ol>
 *     <li>各分片在独立 {@code REQUIRES_NEW} 事务中执行写操作，暂不提交</li>
 *     <li>全部分片执行完毕后，由主线程发出统一信号</li>
 *     <li>无失败则各分片 commit，有失败则各分片 rollback</li>
 * </ol>
 * <p>
 * 注意：各 JDBC 连接上的 commit 按线程分别执行，并非 XA 两阶段提交，
 * 极端情况下（如 commit 阶段部分连接失败）仍可能出现部分落库，关键业务请优先使用
 * {@link ParallelBatchSaveUtils#transactionalSave}。
 *
 * @author ruoyi
 */
@Slf4j
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class MultiThreadSpringTransactionUtil {

    private static final int DEFAULT_BATCH_SIZE = 500;

    /**
     * 多线程分片执行，使用容器内 {@link PlatformTransactionManager}
     */
    public static <T> void executeWithSpringTransaction(List<T> dataList, int batchSize,
                                                        SpringDbOperation<T> dbOperation) {
        executeWithSpringTransaction(dataList, batchSize,
            SpringUtils.getBean(PlatformTransactionManager.class), dbOperation);
    }

    /**
     * 多线程分片执行（延迟提交 / 统一回滚）
     *
     * @param dataList             数据列表
     * @param batchSize            分片大小
     * @param transactionManager   Spring 事务管理器
     * @param dbOperation          分片数据库操作
     * @throws ServiceException 任一分片失败或提交失败时抛出
     */
    public static <T> void executeWithSpringTransaction(
            List<T> dataList,
            int batchSize,
            PlatformTransactionManager transactionManager,
            SpringDbOperation<T> dbOperation) {

        if (CollUtil.isEmpty(dataList)) {
            return;
        }
        if (batchSize <= 0) {
            throw new ServiceException("分片大小必须大于 0");
        }
        if (transactionManager == null) {
            throw new ServiceException("transactionManager 不能为空");
        }
        if (dbOperation == null) {
            throw new ServiceException("dbOperation 不能为空");
        }

        List<List<T>> partitions = ListUtil.partition(new ArrayList<>(dataList), batchSize);
        int parallelism = partitions.size();
        CountDownLatch readyLatch = new CountDownLatch(parallelism);
        CountDownLatch signalLatch = new CountDownLatch(1);
        AtomicBoolean globalFailed = new AtomicBoolean(false);
        AtomicReference<Throwable> firstError = new AtomicReference<>();

        ExecutorService executor = createExecutor(parallelism);
        try {
            CompletableFuture<?>[] futures = partitions.stream()
                .map(partition -> CompletableFuture.runAsync(
                    () -> executePartition(transactionManager, dbOperation, partition,
                        readyLatch, signalLatch, globalFailed, firstError),
                    executor))
                .toArray(CompletableFuture[]::new);

            try {
                readyLatch.await();
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                globalFailed.set(true);
                firstError.compareAndSet(null, ex);
            } finally {
                // 无论成功、失败还是主线程被中断，都必须唤醒工作线程，避免永久阻塞
                signalLatch.countDown();
            }

            CompletableFuture.allOf(futures).join();
        } finally {
            executor.shutdown();
        }

        if (globalFailed.get()) {
            throw toServiceException("多线程事务批量执行失败，已触发全部回滚", firstError.get());
        }
    }

    private static <T> void executePartition(
            PlatformTransactionManager transactionManager,
            SpringDbOperation<T> dbOperation,
            List<T> partition,
            CountDownLatch readyLatch,
            CountDownLatch signalLatch,
            AtomicBoolean globalFailed,
            AtomicReference<Throwable> firstError) {

        DefaultTransactionDefinition definition = new DefaultTransactionDefinition();
        definition.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);

        TransactionStatus status = transactionManager.getTransaction(definition);
        try {
            dbOperation.execute(partition);
        } catch (Exception ex) {
            globalFailed.set(true);
            firstError.compareAndSet(null, ex);
            rollbackQuietly(transactionManager, status);
        } finally {
            readyLatch.countDown();
        }

        try {
            signalLatch.await();
            finalizeTransaction(transactionManager, status, partition.size(), globalFailed, firstError);
        } catch (InterruptedException ex) {
            Thread.currentThread().interrupt();
            globalFailed.set(true);
            firstError.compareAndSet(null, ex);
            rollbackQuietly(transactionManager, status);
        }
    }

    private static void finalizeTransaction(PlatformTransactionManager transactionManager,
                                            TransactionStatus status,
                                            int partitionSize,
                                            AtomicBoolean globalFailed,
                                            AtomicReference<Throwable> firstError) {
        if (status.isCompleted()) {
            return;
        }
        if (globalFailed.get()) {
            rollbackQuietly(transactionManager, status);
            return;
        }
        try {
            transactionManager.commit(status);
        } catch (Exception ex) {
            globalFailed.set(true);
            firstError.compareAndSet(null, ex);
            log.error("分片事务提交失败, size={}", partitionSize, ex);
            rollbackQuietly(transactionManager, status);
        }
    }

    private static void rollbackQuietly(PlatformTransactionManager transactionManager,
                                        TransactionStatus status) {
        if (status == null || status.isCompleted()) {
            return;
        }
        try {
            transactionManager.rollback(status);
        } catch (Exception ex) {
            log.warn("事务回滚失败", ex);
        }
    }

    private static ExecutorService createExecutor(int parallelism) {
        int poolSize = Math.max(1, parallelism);
        ThreadFactory threadFactory;
        if (SpringUtils.isVirtual()) {
            threadFactory = new VirtualThreadTaskExecutor("multi-tx-batch-").getVirtualThreadFactory();
        } else {
            threadFactory = runnable -> {
                Thread thread = new Thread(runnable);
                thread.setName("multi-tx-batch-" + thread.getId());
                thread.setDaemon(true);
                return thread;
            };
        }
        return Executors.newFixedThreadPool(poolSize, threadFactory);
    }

    private static ServiceException toServiceException(String message, Throwable error) {
        if (error instanceof ServiceException serviceException) {
            return serviceException;
        }
        if (error == null) {
            return new ServiceException(message);
        }
        return new ServiceException(message + ": " + error.getMessage()).setDetailMessage(error.toString());
    }

    @FunctionalInterface
    public interface SpringDbOperation<T> {
        void execute(List<T> subList) throws Exception;
    }

}
```



