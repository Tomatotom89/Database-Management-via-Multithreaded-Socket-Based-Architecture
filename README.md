````markdown
# Multithreaded Database Server

A multithreaded client-server application written in C that processes concurrent film database queries using TCP sockets and POSIX threads. The project demonstrates network programming, concurrent request handling, thread synchronization, and inter-process communication in a Linux environment.

## Features

- Multithreaded TCP server using POSIX threads (`pthread`)
- Concurrent client connections
- Socket-based client-server communication
- Thread-safe access to shared database resources using mutexes
- Automated build and test scripts
- Valgrind support for memory leak detection

## Project Structure

```text
.
├── applications/     # Generated executables
├── client/           # Client application
├── comm/             # Communication modules
├── scripts/          # Build and execution scripts
├── serveur/          # Server application
├── cote.tsv          # Database
└── resultat.tsv      # Query results
````

## Requirements

* Linux
* GCC
* POSIX Threads (`pthread`)
* Valgrind (optional)

## Build

```bash
cd scripts
./compile
```

## Run

Start the server:

```bash
cd scripts
./run_serveur
```

Run a client:

```bash
cd scripts
./run_client
```

Launch multiple clients to test concurrent request handling:

```bash
cd scripts
./run_all_client
```

## Concepts Demonstrated

* TCP socket programming
* Client-server architecture
* Multithreaded server design
* Concurrent request processing
* Thread synchronization using mutexes
* Memory analysis with Valgrind

```
```

