# Java TCP Chat Room

A console-based chat room implemented in Java. A TCP server accepts client connections, and connected clients can exchange messages through server broadcasts.

## Features

- Multiple concurrent client connections
- Username prompt and username changes
- Server broadcasts for messages and join/leave events
- Console commands: `/help`, `/user <username>`, and `/quit`

## Requirements

- JDK 11 or later
- No external dependencies

## Build and run

From the repository root, compile the source files:

```bash
mkdir -p out
javac -d out src/server/*.java src/client/*.java
