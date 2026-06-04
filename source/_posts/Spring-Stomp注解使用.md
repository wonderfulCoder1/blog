---
title: Spring-Stomp 注解使用
date: 2026-06-04 10:00:00
categories:
  - 技术
tags:
  - java
  - spring
  - stomp
---

## Spring-STOMP 注解使用详解

### 一、概述

STOMP（Simple Text Oriented Messaging Protocol）是一个简单的文本消息协议，Spring Framework 提供了对 STOMP 协议的完整支持，通过注解方式可以快速实现 WebSocket 消息通信。

### 二、后端代码实现

#### 2.1 依赖配置 (pom.xml)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

#### 2.2 WebSocket 配置类

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        // 配置消息代理，客户端订阅的前缀
        config.enableSimpleBroker("/topic", "/queue");
        // 配置应用程序前缀，客户端发送消息的前缀
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        // 注册 STOMP 端点，客户端通过此端点连接
        registry.addEndpoint("/ws")
                .setAllowedOriginPatterns("*")
                .withSockJS();
    }
}
```

#### 2.3 STOMP 控制器

```java
import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.Payload;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.messaging.simp.annotation.SubscribeMapping;
import org.springframework.messaging.simp.annotation.SendToUser;
import org.springframework.stereotype.Controller;

@Controller
public class StompController {

    @MessageMapping("/hello")
    @SendTo("/topic/greetings")
    public Greeting handleHello(@Payload HelloMessage message) {
        return new Greeting("Hello, " + message.getName() + "!");
    }

    @MessageMapping("/chat")
    @SendToUser("/queue/messages")
    public ChatMessage handleChat(@Payload ChatMessage message) {
        return new ChatMessage(message.getFrom(), message.getContent());
    }

    @SubscribeMapping("/topic/init")
    public InitMessage handleSubscribe() {
        return new InitMessage("Welcome to STOMP WebSocket!");
    }
}
```

#### 2.4 消息实体类

```java
public class HelloMessage {
    private String name;
    
    // Getters and Setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

public class Greeting {
    private String content;
    
    public Greeting() {}
    public Greeting(String content) { this.content = content; }
    
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
}

public class ChatMessage {
    private String from;
    private String content;
    
    // Getters and Setters
    public String getFrom() { return from; }
    public void setFrom(String from) { this.from = from; }
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
}

public class InitMessage {
    private String message;
    
    public InitMessage() {}
    public InitMessage(String message) { this.message = message; }
    
    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
}
```

### 三、前端代码实现 (webstomp-client)

#### 3.1 HTML 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>STOMP WebSocket Demo</title>
    <script src="https://unpkg.com/sockjs-client@1/dist/sockjs.min.js"></script>
    <script src="https://unpkg.com/webstomp-client@latest/dist/webstomp.min.js"></script>
</head>
<body>
    <div>
        <h1>STOMP WebSocket 测试</h1>
        
        <div>
            <input type="text" id="nameInput" placeholder="输入姓名">
            <button onclick="sendHello()">发送 Hello</button>
        </div>
        
        <div>
            <input type="text" id="chatInput" placeholder="输入消息">
            <button onclick="sendChat()">发送消息</button>
        </div>
        
        <div id="messages"></div>
    </div>

    <script>
        // 连接配置
        const socket = new SockJS('http://localhost:8080/ws');
        const stompClient = Stomp.over(socket);
        
        // 连接成功回调
        stompClient.connect({}, function(frame) {
            console.log('Connected: ' + frame);
            
            // 订阅公共主题
            stompClient.subscribe('/topic/greetings', function(greeting) {
                const message = JSON.parse(greeting.body);
                showMessage('公共消息: ' + message.content);
            });
            
            // 订阅个人消息队列
            stompClient.subscribe('/user/queue/messages', function(message) {
                const chat = JSON.parse(message.body);
                showMessage('个人消息 [' + chat.from + ']: ' + chat.content);
            });
            
            // 订阅初始化消息
            stompClient.subscribe('/topic/init', function(init) {
                const data = JSON.parse(init.body);
                showMessage('系统: ' + data.message);
            });
        });

        // 发送 Hello 消息
        function sendHello() {
            const name = document.getElementById('nameInput').value;
            if (name) {
                stompClient.send('/app/hello', {}, JSON.stringify({ 'name': name }));
            }
        }

        // 发送聊天消息
        function sendChat() {
            const content = document.getElementById('chatInput').value;
            if (content) {
                stompClient.send('/app/chat', {}, JSON.stringify({ 
                    'from': 'Client', 
                    'content': content 
                }));
            }
        }

        // 显示消息
        function showMessage(message) {
            const div = document.createElement('div');
            div.textContent = message;
            document.getElementById('messages').appendChild(div);
        }
    </script>
</body>
</html>
```

### 四、核心注解说明

| 注解 | 作用 | 使用位置 |
|------|------|----------|
| `@EnableWebSocketMessageBroker` | 启用 WebSocket 消息代理 | 配置类 |
| `@MessageMapping` | 映射客户端发送的消息 | 方法 |
| `@SendTo` | 将返回值发送到指定主题 | 方法 |
| `@SendToUser` | 将返回值发送到指定用户 | 方法 |
| `@SubscribeMapping` | 处理订阅请求并立即返回数据 | 方法 |
| `@Payload` | 绑定消息体内容 | 参数 |
| `@DestinationVariable` | 绑定路径变量 | 参数 |

### 五、消息流向示意图

```
客户端                    服务器
  |                         |
  | -- /app/hello --------->| @MessageMapping("/hello")
  |                         |         |
  |                         |    处理逻辑
  |                         |         |
  | <- /topic/greetings ----| @SendTo("/topic/greetings")
  |                         |
```

### 六、总结

通过 Spring-STOMP 注解，我们可以快速构建实时消息应用：

1. `@MessageMapping` 处理客户端发送的消息
2. `@SendTo` 广播消息到所有订阅者
3. `@SendToUser` 发送消息到特定用户
4. `@SubscribeMapping` 处理订阅时的即时响应

前端使用 webstomp-client 库可以轻松实现 STOMP 协议的客户端通信。
