<p align="center">
  <img src="assets/kalanet-banner.svg" alt="KalaNet — Client–Server E-Commerce Application" width="100%" />
</p>

<h1 align="center">KalaNet</h1>

<p align="center">
  A desktop shopping application built with <strong>C++</strong> and <strong>Qt</strong>, using a TCP client–server architecture.
</p>

<p align="center">
  <a href="https://github.com/majonet/Kalanet/stargazers"><img src="https://img.shields.io/github/stars/majonet/Kalanet?style=flat-square&logo=github" alt="GitHub stars" /></a>
  <a href="https://github.com/majonet/Kalanet/commits/master"><img src="https://img.shields.io/github/last-commit/majonet/Kalanet?style=flat-square&logo=git" alt="Last commit" /></a>
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus" alt="C++17" />
  <img src="https://img.shields.io/badge/Qt-6-41CD52?style=flat-square&logo=qt" alt="Qt" />
</p>

## Overview

**KalaNet** is a client–server shopping application developed as an Advanced Programming project. It provides a graphical desktop client for customers and administrators, alongside a separate server responsible for handling TCP connections and managing shared application data.

The project demonstrates object-oriented programming, GUI development with Qt Widgets, TCP socket communication, user and product management, and persistent data storage.

## Features

### Customer experience
- Sign up and log in
- Browse approved products and inspect product information
- Search and filter products
- Add products to a shopping cart, update quantities, or remove items
- Complete purchases using a wallet balance
- Deposit funds into the wallet
- Register products for sale and track their approval status
- Review wallet and transaction information

### Administration
- Review products awaiting approval
- Approve or reject submitted products
- Manage the product catalog
- Monitor product status and inventory

### Application capabilities
- Separate client and server applications
- TCP communication using Qt Network
- Admin and Customer user roles
- Product stock and purchase processing
- CSV-based persistence for users, products, carts, and transactions
- C++17 and Qt-based desktop interfaces

## Architecture

The client and server are separate applications. The client sends line-oriented commands over a TCP socket; the server accepts connections and processes requests through a client handler.

```mermaid
flowchart LR
    U[Customer / Admin] --> GUI[Qt Widgets Client]
    GUI --> NM[NetworkManager]
    NM <-->|TCP · port 12345| S[Qt TCP Server]
    S --> H[ClientHandler]
    H --> DM[DataManager]
    DM --> DB[(CSV data files)]
```

| Component | Responsibility |
|---|---|
| `KalaNetclient` | Desktop GUI, authentication screens, shopping cart, wallet and network client |
| `Kalanetserver` | TCP server, client request handling, business operations and data persistence |
| `NetworkManager` | Client-side TCP communication using `QTcpSocket` |
| `Server` / `ClientHandler` | Accept connections and process client commands using `QTcpServer` and `QTcpSocket` |
| `DataManager` | Manage users, products and persistent application data |

## Technology stack

- **Language:** C++17
- **Framework:** Qt 6
- **GUI:** Qt Widgets
- **Networking:** Qt Network (`QTcpSocket`, `QTcpServer`)
- **Build system:** QMake project files
- **Data storage:** CSV files

## Project structure

```text
Kalanet/
├── KalaNetclient/
│   ├── include/
│   ├── src/
│   ├── KalaNet_clinet.pro
│   └── CMakeLists.txt
│
└── Kalanetserver/
    ├── include/
    ├── src/
    ├── KalaNet_server.pro
    └── CMakeLists.txt
```

## Requirements

- Qt 6 development environment
- C++17-compatible compiler
- QMake
- MinGW on Windows, or a compatible C++ toolchain on Linux/macOS

The client uses Qt Core, Gui, Widgets and Network. The server uses Qt Core and Network.

## Build

Build the server and client separately. The commands below use the QMake project files that are present in the repository.

### 1. Build the server

**Linux / macOS**

```bash
cd Kalanetserver
mkdir -p build && cd build
qmake6 ../KalaNet_server.pro
make -j4
```

**Windows (Qt with MinGW)**

```bat
cd Kalanetserver
mkdir build
cd build
qmake ..\KalaNet_server.pro
mingw32-make -j4
```

### 2. Build the client

**Linux / macOS**

```bash
cd KalaNetclient
mkdir -p build && cd build
qmake6 ../KalaNet_clinet.pro
make -j4
```

**Windows (Qt with MinGW)**

```bat
cd KalaNetclient
mkdir build
cd build
qmake ..\KalaNet_clinet.pro
mingw32-make -j4
```

> Depending on your Qt installation, the QMake executable may be named `qmake` instead of `qmake6`. Use the executable supplied by your Qt kit.

## Run

1. Start the server application first. It listens on TCP port `12345`.
2. Start the client application.
3. The client currently connects to `127.0.0.1:12345`, so the default configuration is for running both applications on the same computer.

For a client on another computer, update the server address in `KalaNetclient/src/main.cpp` and make sure the server port is reachable through the host firewall.

## Default administrator account

On a fresh server data directory, the application initializes a default administrator account:

| Username | Password |
|---|---|
| `admin` | `Admin123` |

This is a development default. Change or remove it before using the application beyond a local demonstration.

## Data persistence

The server stores application data in a `data/` directory relative to its current working directory. The data manager maintains CSV files for:

- `users.csv`
- `products.csv`
- `transactions.csv`
- `carts.csv`

Back up this directory before cleaning build folders or changing the server's working directory.

## Security notes

KalaNet is an educational project and should not be exposed as-is to untrusted networks. The current client/server protocol sends commands over a plain TCP connection, and the login command includes the password in the transmitted request. The code also uses unsalted SHA-256 for password hashing, which is not suitable for production password storage.

Before a production deployment, add encrypted transport (such as TLS), use a dedicated password-hashing algorithm (such as Argon2id, scrypt or bcrypt), and enforce authentication and role-based authorization for every server-side operation.

## Project purpose

KalaNet was developed to practice and demonstrate:

- Object-oriented design in C++
- Building desktop interfaces with Qt
- Client–server communication over TCP
- Managing users, products, carts and transactions
- Persisting application data across sessions

## License

No license file is currently included in this repository. Contact the author before reusing or redistributing the project.

---

## Repository information

### About

A C++17 and Qt desktop shopping application built around a TCP client–server architecture. KalaNet includes customer and administrator workflows for authentication, product listings and approval, shopping carts, wallet payments, and transaction management.

**Website:** No project website is currently configured.

**Topics:** `cpp` · `qt` · `qt-widgets` · `client-server` · `tcp-networking` · `network-programming` · `e-commerce` · `shopping-cart` · `qmake`

### Resources

- [README](https://github.com/majonet/Kalanet#readme)
- [Repository activity](https://github.com/majonet/Kalanet/activity)
- [Source code](https://github.com/majonet/Kalanet/tree/master)
- [Issues](https://github.com/majonet/Kalanet/issues)

### Repository statistics

<p>
  <a href="https://github.com/majonet/Kalanet/stargazers"><img src="https://img.shields.io/github/stars/majonet/Kalanet?style=social" alt="GitHub stars" /></a>
  <a href="https://github.com/majonet/Kalanet/watchers"><img src="https://img.shields.io/github/watchers/majonet/Kalanet?style=social" alt="GitHub watchers" /></a>
  <a href="https://github.com/majonet/Kalanet/network/members"><img src="https://img.shields.io/github/forks/majonet/Kalanet?style=social" alt="GitHub forks" /></a>
</p>

### Releases

[View all releases](https://github.com/majonet/Kalanet/releases)

No releases have been published yet. When a tagged build is ready, you can [create a new release](https://github.com/majonet/Kalanet/releases/new).

