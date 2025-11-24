# Socket Chat Prototype

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9+-C71A36?style=flat&logo=apache-maven)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat)

A multi-threaded Java socket-based chat application featuring both command-line and graphical user interfaces for server and client components.

## ✨ Features

- **Dual Interfaces**: Both CLI and GUI implementations
- **Multi-Client Support**: Up to 50 concurrent connections
- **Thread-Safe**: Proper synchronization and client management
- **Username Validation**: Collision detection and unique usernames
- **Broadcast Messaging**: Real-time message distribution to all clients
- **Graceful Disconnection**: `/quit` command support
- **Automatic Port Allocation**: Uses `ServerSocket(0)` for dynamic ports
- **Timestamped Logs**: Professional logging in GUI mode
- **Verbose Mode**: Detailed server-side logging for debugging

## 📋 Requirements

- **JDK 21** (Temurin recommended)
- **Maven 3.9+**

## 🏗️ Components

### Server Options
- **CLI**: `ChatServerCLI.java` - Command-line server with verbose logging
- **GUI**: `UI/ServerUI.java` - Swing interface with visual logs and controls

### Client Options
- **CLI**: `ChatClientCLI.java` - Terminal-based chat client
- **GUI**: `UI/ClientUI.java` - Swing interface with message input and display

## 🚀 Quick Start

### Using Maven (Recommended)

```powershell
# Build the project
mvn clean package

# Run the application
java -jar target/socket-chat-prototype-1.0.0.jar
```

### Running Individual Components

#### CLI Server (with verbose logging)
```powershell
javac ChatServerCLI.java
java ChatServerCLI verbose
```

#### CLI Client (connect to localhost)
```powershell
javac ChatClientCLI.java
java ChatClientCLI localhost
```

#### GUI Server
```powershell
javac UI/*.java ChatServerCLI.java
java UI.ServerUI
```

#### GUI Client
```powershell
javac UI/*.java ChatClientCLI.java
java UI.ClientUI
```

## 📖 Usage

### Server
1. Start the server (CLI or GUI)
2. Note the port number displayed
3. Server begins listening for client connections

### Client
1. Launch client (CLI or GUI)
2. Enter server IP address (or localhost)
3. Choose a unique username
4. Start chatting!
5. Type `/quit` to disconnect

## 🏗️ Building from Source

```powershell
# Clone the repository
git clone https://github.com/maxwell-hauser/java_socket_chat_prototype.git
cd java_socket_chat_prototype

# Build with Maven
mvn clean install

# Run tests
mvn test
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Maxwell Hauser**

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/maxwell-hauser/java_socket_chat_prototype/issues).

## ⚠️ Notes
- Server allocates a random available port automatically
- CLI client accepts IP address as first argument (defaults to localhost)
- CLI client accepts port as second argument (defaults to 9090)
- GUI provides manual port entry
- All network errors are logged with descriptive messages
