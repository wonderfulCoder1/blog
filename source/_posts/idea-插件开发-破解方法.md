---
title: idea 插件开发 破解方法
date: 2026-07-31 18:45:00
categories:
  - 技术
tags:
  - idea plugin
  - idea license
  - idea sandbox
---

# idea 插件开发 破解idea方法

在idea plugin 开发中经常会出现 运行idea 专业版会需要授权，尽管本机的idea 已经破解了，还是会出现这种问题

idea 破解相关博客https://www.quanxiaoha.com/idea-pojie/idea-pojie-2026201.html 

> 其实原理都是ja-netfilter 拦截idea 授权请求，关键在于怎么把他注入到idea 沙盒中

## build.gradle.kts

将你的路径替换D:\\pojie2024\\jetbra\\ja-netfilter.jar即可

```kts
tasks {

    withType<org.jetbrains.intellij.tasks.RunIdeTask> {
        val USER_HOME = System.getProperty("user.home")
        // 强行让沙盒启动时，也挂载上你的破解补丁
        // 注意：如果是反斜杠 \ 请改成正斜杠 / 或者用双反斜杠 \\
        jvmArgs("-XX:ReservedCodeCacheSize=512m")
        jvmArgs("-XX:+IgnoreUnrecognizedVMOptions")
        jvmArgs("-XX:+UseG1GC")
        jvmArgs("-XX:SoftRefLRUPolicyMSPerMB=50")
        jvmArgs("-XX:CICompilerCount=2")
        jvmArgs("-XX:+HeapDumpOnOutOfMemoryError")
        jvmArgs("-XX:-OmitStackTraceInFastThrow")
        jvmArgs("-ea")
        jvmArgs("-Dsun.io.useCanonCaches=false")
        jvmArgs("-Djdk.http.auth.tunneling.disabledSchemes=''")
        jvmArgs("-Djdk.attach.allowAttachSelf=true")
        jvmArgs("-Djdk.module.illegalAccess.silent=true")
        jvmArgs("-Dkotlinx.coroutines.debug=off")
        jvmArgs("-XX:ErrorFile=$USER_HOME/java_error_in_idea_%p.log")
        jvmArgs("-XX:HeapDumpPath=$USER_HOME/java_error_in_idea.hprof")
        jvmArgs("--add-opens=java.base/jdk.internal.org.objectweb.asm=ALL-UNNAMED")
        jvmArgs("--add-opens=java.base/jdk.internal.org.objectweb.asm.tree=ALL-UNNAMED")


        jvmArgs("-javaagent:D:\\pojie2024\\jetbra\\ja-netfilter.jar=jetbrains")
    }
```

## 验证

在cmd命令中执行 `gradlew.bat runIde` 会出现 ja-netfilter的文字logo 说明注入成功