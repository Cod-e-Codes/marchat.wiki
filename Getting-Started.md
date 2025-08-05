# Getting Started

Welcome to the **marchat** Getting Started guide. This page helps you quickly install, configure, and run marchat’s server and client so you can start chatting in your terminal.

---

## Beta Release Overview

* Current version: `v0.2.0-beta.2` (Beta release)
* New plugin system, end-to-end encryption, and security features
* Please report bugs and feedback on [[GitHub Issues](https://github.com/Cod-e-Codes/marchat/issues)](https://github.com/Cod-e-Codes/marchat/issues) or [[Discussions](https://github.com/Cod-e-Codes/marchat/discussions)](https://github.com/Cod-e-Codes/marchat/discussions)

For a full changelog, see the [[v0.2.0-beta.2 release notes](https://github.com/Cod-e-Codes/marchat/releases/tag/v0.2.0-beta.2)](https://github.com/Cod-e-Codes/marchat/releases/tag/v0.2.0-beta.2).

---

## Installation

### Download prebuilt binaries (Recommended for Beta)

1. Go to the [[Releases page](https://github.com/Cod-e-Codes/marchat/releases/tag/v0.2.0-beta.2)](https://github.com/Cod-e-Codes/marchat/releases/tag/v0.2.0-beta.2).
2. Download the archive for your OS (Linux, macOS, Windows).
3. Extract the files to a folder.

### Build from source (optional)

```bash
git clone https://github.com/Cod-e-Codes/marchat.git
cd marchat
go mod tidy
go build ./...
chmod +x marchat-server marchat-client  # Linux/macOS only
```

> **Note:** Windows executables are `.exe` and do not require chmod.

---

## Running marchat

### Start the Server

```bash
./marchat-server
```

* Use `--admin` and `--admin-key` flags to enable admin mode:

```bash
./marchat-server --admin YourName --admin-key your-admin-key
```

* For config options, see [[Configuration](https://chatgpt.com/c/Configuration)](Configuration).

### Start the Client

```bash
./marchat-client --username Cody --theme patriot --server ws://localhost:8080/ws
```

* Alternatively, use a JSON config file (see [[Configuration](https://chatgpt.com/c/Configuration)](Configuration)).

---

## Basic Configuration

marchat supports environment variables, `.env` files, and JSON config files.

* Set environment variables like `MARCHAT_PORT`, `MARCHAT_ADMIN_KEY`, `MARCHAT_USERS`
* Or use a `.env` file in your config directory
* JSON config is deprecated but still supported

More details in the [[Configuration](https://chatgpt.com/c/Configuration)](Configuration) page.

---

## Docker Usage

marchat provides an official Docker image with enhanced security and non-root execution.

See [[Docker & Deployment](https://chatgpt.com/c/Docker-Deployment)](Docker-Deployment) for setup instructions, environment variables, and best practices.

---

## Remote Access (Optional)

For chatting outside your local network, use Cloudflare Tunnel:

* Install [[cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/installation/)](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/installation/)
* Run `cloudflared tunnel --url http://localhost:8080`
* Connect clients with `wss://` URLs

More info in the [[Docker & Deployment](https://chatgpt.com/c/Docker-Deployment#remote-access)](Docker-Deployment#remote-access) section.

---

## What’s Next?

Once you have the server and client running, explore:

* [[Usage Guide](https://chatgpt.com/c/Usage)](Usage) — chat commands, plugins, encryption
* [[Admin Mode & Security](https://chatgpt.com/c/Admin-Mode-Security)](Admin-Mode-Security) — admin commands and user management
* [[Plugin Ecosystem](https://chatgpt.com/c/Plugin-Ecosystem)](Plugin-Ecosystem) — installing and developing plugins

---

## Troubleshooting

If you encounter issues, consult the [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting) page for common fixes.

---

*Ready to dive deeper?* Visit the [[marchat Home](https://chatgpt.com/c/Home)](Home) page for a full overview.

---

*This page is a work in progress — contributions welcome!*

---

---

If you want me to export this as markdown or push to your wiki repo next, just say!