# Socket Chat Prototype

A multi-threaded Java socket chat application with both CLI and Swing GUI interfaces for server and client.

## Requirements
- JDK 21 (Temurin recommended)
- Maven 3.9+

## Components

### Server
- **CLI**: `ChatServerCLI.java` - Command-line server with verbose logging
- **GUI**: `UI/ServerUI.java` - Swing interface with visual logs and controls

### Client
- **CLI**: `ChatClientCLI.java` - Terminal-based chat client
- **GUI**: `UI/ClientUI.java` - Swing interface with message input and display

## Run

### CLI Server (verbose mode)
```powershell
javac ChatServerCLI.java
java ChatServerCLI verbose
```

### CLI Client (connect to localhost)
```powershell
javac ChatClientCLI.java
java ChatClientCLI localhost
```

### GUI Server
```powershell
javac UI/*.java ChatServerCLI.java
java UI.ServerUI
```

### GUI Client
```powershell
javac UI/*.java ChatClientCLI.java
java UI.ClientUI
```

### Maven Build
```powershell
mvn -DskipTests package
java -jar target/socket-chat-prototype-1.0.0.jar
```

## Features
- Multi-client support (up to 50 concurrent connections)
- Automatic port allocation using `ServerSocket(0)`
- Username validation and collision detection
- Broadcast messaging to all connected clients
- `/quit` command to disconnect gracefully
- Thread-safe client management
- Timestamped logs in GUI

## Notes
- Server allocates a random available port automatically
- CLI client accepts IP address as first argument (defaults to localhost)
- CLI client accepts port as second argument (defaults to 9090)
- GUI provides manual port entry
- All network errors are logged with descriptive messages
