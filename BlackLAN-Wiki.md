<html>
<body>
<!--StartFragment--><html><head></head><body><p>Got it! Here’s a clean, organized <strong>wiki-style Markdown</strong> structure for your project that you can use on GitHub Wiki or adapt as separate <code inline="">.md</code> files for documentation.</p>
<hr>
<h1>BlackLAN Wiki</h1>
<hr>
<h2>Home</h2>
<p>Welcome to <strong>BlackLAN</strong>, a terminal-based LAN messaging tool designed for developers who want raw control over socket programming.<br>
This wiki covers setup, features, commands, and development info.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#overview">Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#installation">Installation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#configuration">Configuration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#usage">Usage</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#commands">Commands</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#admin-features">Admin Features</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#encryption">Encryption</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#troubleshooting">Troubleshooting</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#license">License</a></p>
</li>
</ul>
<hr>
<h2>Overview</h2>
<p><strong>BlackLAN</strong> is a multi-client chat system built entirely in the terminal using Python sockets.<br>
It simulates hacker-style console apps with colored logs, commands, and encrypted messaging (XOR demo).</p>
<p>Supports multiple users communicating over LAN in real-time with admin controls.</p>
<hr>
<h2>Installation</h2>
<ol>
<li>
<p>Clone or download the repository:</p>
<pre><code class="language-bash">git clone https://github.com/NullStudio-dev/blacklan-messenger.git
cd blacklan-messenger
</code></pre>
</li>
<li>
<p>Install dependencies:</p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
</li>
<li>
<p>Edit settings if necessary (see <a href="https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#configuration">Configuration</a>).</p>
</li>
</ol>
<hr>
<h2>Configuration</h2>
<p>Settings are stored in <code inline="">config/settings.json</code>.<br>
Parameters include:</p>

Key | Description | Default
-- | -- | --
HOST | Server IP address | "127.0.0.1"
PORT | Port number | 12345
BUFFER_SIZE | Socket buffer size (bytes) | 1024
ENCRYPTION_KEY | Key for XOR encryption | "defaultkey"


<hr>
<h2>Encryption</h2>
<p>BlackLAN uses simple XOR encryption for demonstration.<br>
This is <strong>not secure</strong> for production use.</p>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p>Ensure server and clients are on the same network.</p>
</li>
<li>
<p>Check that the configured HOST and PORT match in all settings.</p>
</li>
<li>
<p>If connection fails, verify firewall and antivirus aren’t blocking sockets.</p>
</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>Contributions welcome! Please fork, improve, and submit pull requests.<br>
Report bugs or suggest features via GitHub Issues.</p>
<hr>
<h2>License</h2>
<p>This project is licensed under the <strong>GNU GPLv3 License</strong>.<br>
See the LICENSE file for details.</p>
<hr>
<p>If you want, I can also help you split this wiki into multiple <code inline="">.md</code> files or format it for your GitHub Wiki page.</p></body></html><!--EndFragment-->
</body>
</html>Got it! Here’s a clean, organized **wiki-style Markdown** structure for your project that you can use on GitHub Wiki or adapt as separate `.md` files for documentation.

---

# BlackLAN Wiki

---

## Home

Welcome to **BlackLAN**, a terminal-based LAN messaging tool designed for developers who want raw control over socket programming.
This wiki covers setup, features, commands, and development info.

---

## Table of Contents

* [[Overview](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#overview)](#overview)
* [[Installation](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#installation)](#installation)
* [[Configuration](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#configuration)](#configuration)
* [[Usage](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#usage)](#usage)
* [[Commands](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#commands)](#commands)
* [[Admin Features](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#admin-features)](#admin-features)
* [[Encryption](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#encryption)](#encryption)
* [[Troubleshooting](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#troubleshooting)](#troubleshooting)
* [[Contributing](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#contributing)](#contributing)
* [[License](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#license)](#license)

---

## Overview

**BlackLAN** is a multi-client chat system built entirely in the terminal using Python sockets.
It simulates hacker-style console apps with colored logs, commands, and encrypted messaging (XOR demo).

Supports multiple users communicating over LAN in real-time with admin controls.

---

## Installation

1. Clone or download the repository:

   ```bash
   git clone https://github.com/NullStudio-dev/blacklan-messenger.git
   cd blacklan-messenger
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Edit settings if necessary (see [[Configuration](https://chatgpt.com/c/6893f2f2-9bec-832b-9f91-13d42cdfd4e7#configuration)](#configuration)).

---

## Configuration

Settings are stored in `config/settings.json`.
Parameters include:

| Key             | Description                | Default        |
| --------------- | -------------------------- | -------------- |
| HOST            | Server IP address          | `"127.0.0.1"`  |
| PORT            | Port number                | `12345`        |
| BUFFER\_SIZE    | Socket buffer size (bytes) | `1024`         |
| ENCRYPTION\_KEY | Key for XOR encryption     | `"defaultkey"` |

Edit this file to suit your network environment.

---

## Usage

### Starting the server

Run the server on a machine inside your LAN:

```bash
python3 server.py
```

### Connecting clients

Run client instances on the same network:

```bash
python3 client.py
```

Enter your username when prompted. Multiple clients can chat simultaneously.

---

## Commands

### User commands

| Command           | Description                    |
| ----------------- | ------------------------------ |
| `/users`          | Show active users              |
| `/msg <user>`     | Send a private message         |
| `/nick <name>`    | Change your display name       |
| `/ping <user>`    | Simulate latency ping          |
| `/status <state>` | Set status (online, away, dnd) |
| `/clear`          | Clear your terminal screen     |
| `/exit`           | Exit the chat client           |

---

## Admin Features

Certain usernames (e.g. `admin`) have admin privileges.

| Command        | Description                |
| -------------- | -------------------------- |
| `/kick <user>` | Disconnect a user          |
| `/ban <user>`  | Ban a user from the server |
| `/mute <user>` | Mute a user for a duration |

---

## Encryption

BlackLAN uses simple XOR encryption for demonstration.
This is **not secure** for production use.

---

## Troubleshooting

* Ensure server and clients are on the same network.
* Check that the configured HOST and PORT match in all settings.
* If connection fails, verify firewall and antivirus aren’t blocking sockets.

---

## Contributing

Contributions welcome! Please fork, improve, and submit pull requests.
Report bugs or suggest features via GitHub Issues.

---

## License

This project is licensed under the **GNU GPLv3 License**.
See the LICENSE file for details.

---

If you want, I can also help you split this wiki into multiple `.md` files or format it for your GitHub Wiki page.