# Redis Clone - Educational Implementation

**Educational Purpose Disclaimer**: This project is developed for educational purposes to learn about database systems, network protocols, and concurrent programming in Go.

## 🚀 Overview

A high-performance Redis clone implementation written in Go, featuring core Redis functionality including data persistence, key expiration, and concurrent client handling. This project demonstrates fundamental concepts in:

- **Database Systems**: In-memory data storage with persistence
- **Network Programming**: TCP server implementation with RESP protocol
- **Concurrent Programming**: Event-driven architecture with goroutines
- **System Design**: Modular architecture with clean separation of concerns

## ✨ Features

### Core Redis Commands
- **PING** - Health check endpoint returning "PONG"
- **ECHO** - Echo server functionality with message validation
- **SET** - Key-value storage with optional expiration (PX parameter)
- **GET** - Value retrieval with null handling for missing/expired keys
- **Keys** - Pattern-based key discovery

### Advanced Features
- **RDB Persistence**: Save and load database state to/from disk
- **Key Expiration**: Automatic cleanup of expired keys
- **Concurrent Connections**: Multi-client support with event loop architecture
- **RESP Protocol**: Full Redis Serialization Protocol implementation
- **Configuration Management**: Flexible configuration system

## 🏗️ Architecture

```
├── app/
│   ├── main.go           # Application entry point
│   ├── config.go         # Configuration management
│   ├── handlers.go       # Command handlers
│   ├── eventloop/        # Event-driven concurrency
│   ├── models/           # Data structures and storage
│   ├── protocol/         # RESP protocol implementation
│   └── rdb/             # Persistence layer
├── go.mod               # Go module definition
└── README.md           # Project documentation
```

## 🛠️ Installation & Usage

### Prerequisites
- Go 1.24.0 or higher
- Linux/macOS/Windows

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/net-cyber/redis-clone.git
   cd redis-clone
   ```

2. **Build and run**
   ```bash
   go mod tidy
   go run app/main.go
   ```

3. **Connect with redis-cli**
   ```bash
   redis-cli -p 6379
   ```

### Usage Examples

```bash
# Health check
redis-cli PING
# Output: PONG

# Set a key-value pair
redis-cli SET mykey "Hello World"
# Output: OK

# Get a value
redis-cli GET mykey
# Output: "Hello World"

# Set with expiration (100ms)
redis-cli SET tempkey "temporary" PX 100
# Output: OK

# Echo command
redis-cli ECHO "Hello Redis!"
# Output: "Hello Redis!"
```

## 🔧 Configuration

The server supports various configuration options:

- **Port**: Default 6379 (Redis standard)
- **RDB File**: Configurable database persistence file
- **Directory**: Working directory for data files

## 📚 Learning Objectives

This project serves as an educational tool for understanding:

1. **Network Programming**: Building TCP servers and handling concurrent connections
2. **Protocol Implementation**: Understanding and implementing the RESP protocol
3. **Data Structures**: Implementing efficient in-memory data storage
4. **Concurrency**: Event-driven architecture and goroutine management
5. **Persistence**: Database serialization and deserialization techniques
6. **System Design**: Clean architecture and modular programming

## 🧪 Testing

Test the implementation with standard Redis tools:

```bash
# Basic functionality test
redis-cli PING
redis-cli SET test "value"
redis-cli GET test

# Performance testing
redis-benchmark -p 6379 -t ping,set,get -n 1000
```

## 🤝 Contributing

This is an educational project. Feel free to:
- Fork and experiment with the code
- Suggest improvements for learning purposes
- Share your own Redis implementation variations

## 📖 Educational Resources

- [Redis Protocol Specification](https://redis.io/docs/reference/protocol-spec/)
- [Go Concurrency Patterns](https://golang.org/doc/effective_go.html#concurrency)
- [Database Systems Concepts](https://db-book.com/)

## 📄 License

This project is created for educational purposes. Feel free to use, modify, and learn from the code.

## 👨‍💻 Author

**Natnael Seyoum**
- GitHub: [@net-cyber](https://github.com/net-cyber)
- Email: devnatnaels@gmail.com

---

*Built with ❤️ for learning and education*