# WS-Chat - WebSocket Chat Application

A real-time chat application built with Spring Boot and WebSocket technology.

## Features

- Real-time messaging using WebSocket
- STOMP protocol support
- Bootstrap UI for responsive design
- SockJS fallback support

## Technologies

- **Backend**: Spring Boot 3.5.7
- **WebSocket**: Spring WebSocket + STOMP
- **Frontend**: HTML5, Bootstrap 5.3.8
- **Build**: Maven
- **Java Version**: 21

## Getting Started

### Prerequisites

- Java 21
- Maven

### Build and Run

```bash
mvn clean package
mvn spring-boot:run
```

The application will be available at `http://localhost:8080`

## Project Structure

```
src/
├── main/
│   ├── java/com/chat/app/
│   │   ├── AppApplication.java          # Spring Boot entry point
│   │   ├── Config/WebSocketConfig.java  # WebSocket configuration
│   │   ├── Controller/ChatController.java # Chat message handler
│   │   └── Model/ChatMessage.java       # Message model
│   └── resources/
│       ├── application.properties       # Spring Boot properties
│       ├── static/                      # Static assets
│       └── templates/chat.html          # Chat UI
└── test/
    └── java/                            # Unit tests
```

## Usage

1. Open the application in your browser
2. Enter your name in the input field
3. Type messages in the message box
4. Press Enter or click Send to broadcast messages to all connected users

## License

MIT License

