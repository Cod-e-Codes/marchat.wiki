# marchat Wiki

> ⚠️ **Note:** This wiki is currently a Work In Progress.  
> Content and structure may change frequently. Your feedback and contributions are welcome!

Welcome to the official documentation Wiki for **marchat**, a minimalist terminal-based group chat app focused on privacy, extensibility, and real-time collaboration.

---

## Contents

### [Introduction](#introduction)  
Learn what marchat is, who it’s for, and why it exists.

### [Getting Started](#getting-started)  
Quick instructions on installing and running marchat, including prebuilt binaries and building from source.

### [Features Overview](#features-overview)  
An outline of marchat’s core features like terminal UI, end-to-end encryption, plugins, file sharing, and admin controls.

### [Usage Guide](#usage-guide)  
How to use marchat day-to-day: sending messages, commands, file sharing, encryption keys, and admin commands.

### [Configuration](#configuration)  
Details on environment variables, `.env` files, legacy JSON config, and command-line flags.

### [Admin Mode & Security](#admin-mode--security)  
Guide to privileged commands, IP logging, ban management, and best security practices.

### [Plugin Ecosystem](#plugin-ecosystem)  
Information about the plugin architecture, plugin store, development SDK, and managing plugins.

### [Docker & Deployment](#docker--deployment)  
How to run marchat with Docker, including security improvements, user permissions, and environment setup.

### [Troubleshooting](#troubleshooting)  
Common issues and how to resolve them.

### [Contributing](#contributing)  
How to contribute code, report issues, join discussions, and community guidelines.

### [Roadmap & Future Plans](#roadmap--future-plans)  
What’s next for marchat and long-term goals.

### [License & Support](#license--support)  
License terms and information about commercial plugins and support.

---

## Introduction

**marchat** is a minimalist terminal-based group chat app designed for secure, private, real-time communication. It supports optional end-to-end encryption, a plugin ecosystem, small file sharing, and a modern TUI experience—all running on a lightweight SQLite backend.

It’s ideal for developers, terminal enthusiasts, and anyone who loves self-hosted, privacy-focused collaboration tools.

---

## Getting Started

- Download prebuilt binaries or build from source.
- Run the server (`marchat-server`) and client (`marchat-client`).
- Configure via environment variables, `.env` files, or command-line flags.
- Supports Linux, macOS, and Windows.

[Full Quick Start Guide →](Getting-Started)

---

## Features Overview

- Terminal UI with Bubble Tea  
- Real-time WebSocket chat  
- Plugin ecosystem with hot reloading  
- Optional end-to-end encryption (X25519 + ChaCha20-Poly1305)  
- File sharing under 1MB  
- Admin commands and ban management  
- Themes and emoji support  
- Docker support with non-root execution

[Explore Features →](Features)

---

## Usage Guide

- Send messages and use chat commands  
- Manage plugins with the plugin store  
- Use admin commands securely  
- Share and save files  
- Configure encryption keys and sessions

[Detailed Usage →](Usage)

---

## Configuration

- Use environment variables or `.env` files for settings  
- Legacy JSON config supported (deprecated)  
- Config directory management with support for custom paths

[Configuration Details →](Configuration)

---

## Admin Mode & Security

- Authenticate with admin key for privileged commands  
- IP address logging and ban system  
- Use secure WebSocket (`wss://`) in production  
- Follow security best practices to protect your deployment

[Admin & Security →](Admin-Mode-Security)

---

## Plugin Ecosystem

- Develop and install external Go-based plugins  
- Browse plugins via terminal-native plugin store  
- Manage plugin lifecycle with install, enable, disable, uninstall

[Plugin Ecosystem Details →](Plugin-Ecosystem)

---

## Docker & Deployment

- Official Docker image with Alpine Linux base  
- Runs as non-root user for security  
- Supports user/group ID customization  
- Environment-based configuration inside containers

[Docker Guide →](Docker-Deployment)

---

## Troubleshooting

- Fix common connection and UI issues  
- Clipboard support tips  
- Network and firewall advice  
- Debug admin commands and permissions

[Troubleshooting Tips →](Troubleshooting)

---

## Contributing

- Submit issues and pull requests on GitHub  
- Join discussions for ideas and support  
- Follow Code of Conduct for respectful collaboration  
- Automated tests and CI coverage

[Contributing Guide →](Contributing)

---

## Roadmap & Future Plans

- Expand plugin ecosystem and marketplace  
- Enhance notification and remote access support  
- Optimize performance for low-resource devices  
- Develop TUI-based admin console  
- Improve NAT traversal and proxy support

[Roadmap →](Roadmap)

---

## License & Support

marchat is open source under the MIT License.

For commercial plugins, support, or licensing inquiries, contact [cod.e.codes.dev@gmail.com](mailto:cod.e.codes.dev@gmail.com).

[License Details →](License)

---

*Thank you for choosing marchat! If you have questions or want to contribute, please visit our GitHub repository and community forums.*

---

**[Back to top](#marchat-wiki)**
