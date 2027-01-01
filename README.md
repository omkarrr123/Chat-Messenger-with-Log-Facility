Chat Messenger with Log Facility

A Java-based peer-to-peer chat application that enables real-time text communication between connected users using Java Socket Programming. The application also maintains timestamp-based conversation logs for future reference.

Overview

Chat Messenger with Log Facility is a networking-based Java application designed to establish communication between users through socket programming.

It provides real-time text messaging and automatically maintains chat records in log files. The project demonstrates practical implementation of network communication, TCP/IP concepts, and file-based logging in Java.

## Features

- Peer-to-Peer Communication: Enables direct communication between connected clients using Java Sockets.
- Real-Time Messaging: Supports instant text-based communication.
- Chat Log Maintenance: Records conversation history with timestamps.
- Periodic Logging: Maintains chat records periodically for organized record-keeping.
- Cross-Platform Compatibility: Runs on different operating systems with a Java Runtime Environment (JRE).
- Extensible Architecture: Can be extended with group messaging, file sharing, and encryption.

echnologies Used

- Programming Language: Java
- Networking: Java Socket Programming
- Communication Protocol: TCP/IP
- File Handling: Java I/O
- Runtime Environment: JRE

Concepts Implemented

- Socket Programming
- TCP/IP Communication
- Client-Server and Peer-to-Peer Networking Concepts
- Real-Time Data Transmission
- File Handling and Logging
- Timestamp-Based Record Management

Project Structure

```text
Chat-Messenger-with-Log-Facility/
│
├── ChatServer.java
├── ChatClient.java
├── ChatLog.txt
└── README.md
```

How to Run

. Compile the Java files

```bash
javac *.java
```

. Run the application

Start the server or first peer:

```bash
java ChatServer
```

Start the client or second peer in another terminal:

```bash
java ChatClient
```

Author
Omkar Sudhir Vedpathak
