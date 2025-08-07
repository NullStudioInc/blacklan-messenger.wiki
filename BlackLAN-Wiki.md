<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BlackLAN Wiki</h1>
<hr>
<h2>Home</h2>
<p>Welcome to <strong>BlackLAN</strong>, a terminal-based LAN messaging tool designed for developers who want raw control over socket programming. This wiki covers setup, features, command references, encryption explanation, admin tools, troubleshooting, and development tips.</p>
<p>BlackLAN is more than a LAN messenger; it’s a learning tool and a developer's playground for real-time networking, Python socket programming, and command-line interface design.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#overview">Overview</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#installation">Installation</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#configuration">Configuration</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#usage">Usage</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#commands">Commands</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#admin-features">Admin Features</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#encryption">Encryption</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#terminal-ux">Terminal UX</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#testing">Testing</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#troubleshooting">Troubleshooting</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#security-warnings">Security Warnings</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#development-notes">Development Notes</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki#license">License</a></p>
</li>
</ul>
<hr>
<h2>Overview</h2>
<p><strong>BlackLAN</strong> is a multi-user LAN messaging system using Python sockets with a hacker-themed terminal UI. It's intentionally built with manual threading, custom message routers, XOR encryption, and a logger system to encourage learning and hacking mindset.</p>
<h3>Features</h3>
<ul>
<li>
<p>Server handles multiple concurrent clients</p>
</li>
<li>
<p>Real-time broadcasting</p>
</li>
<li>
<p>Private messaging</p>
</li>
<li>
<p>Command parser</p>
</li>
<li>
<p>Admin system (kick, ban, mute)</p>
</li>
<li>
<p>XOR encryption</p>
</li>
<li>
<p>Settings via JSON</p>
</li>
<li>
<p>Logger with timestamps and colored tags</p>
</li>
</ul>
<hr>
<h2>Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li>
<p>Python 3.11+</p>
</li>
<li>
<p><code inline="">colorama</code>, <code inline="">rich</code>, and standard libraries</p>
</li>
</ul>
<h3>Steps</h3>
<pre><code class="language-bash">git clone https://github.com/NullStudio-dev/blacklan-messenger.git
cd blacklan-messenger
pip install -r requirements.txt
</code></pre>
<hr>
<h2>Configuration</h2>
<p>Edit <code inline="">config/settings.json</code> for LAN environment and behavior.</p>

Key | Description | Default
-- | -- | --
HOST | IP address of the server | 127.0.0.1
PORT | Port for socket communication | 12345
BUFFER_SIZE | Socket buffer size in bytes | 1024
ENCRYPTION_KEY | Key for XOR encryption | defaultkey


<hr>
<h2>Security Warnings</h2>
<ul>
<li>
<p>XOR encryption is trivial to break</p>
</li>
<li>
<p>Admin check is username-based and easily spoofed</p>
</li>
<li>
<p>Use firewalls to restrict unauthorized access on open ports</p>
</li>
</ul>
<p><strong>Do not expose this tool to the internet without rewriting auth/encryption.</strong></p>
<hr>
<h2>Development Notes</h2>
<p>Project structure encourages modular design:</p>
<ul>
<li>
<p><code inline="">core/</code>: business logic</p>
</li>
<li>
<p><code inline="">utils/</code>: helper functions and UI</p>
</li>
<li>
<p><code inline="">config/</code>: settings</p>
</li>
<li>
<p><code inline="">chat_logs/</code>: log history</p>
</li>
</ul>
<p>Future ideas:</p>
<ul>
<li>
<p>Add chat history sync</p>
</li>
<li>
<p>UI with <code inline="">curses</code> or <code inline="">rich</code></p>
</li>
<li>
<p>File transfers via sockets</p>
</li>
<li>
<p>Plug-in system for commands</p>
</li>
</ul>
<hr>
<h2>Contributing</h2>
<ol>
<li>
<p>Fork the repository</p>
</li>
<li>
<p>Create a feature branch</p>
</li>
<li>
<p>Submit a pull request with details</p>
</li>
</ol>
<p>Bug reports and suggestions are welcome via Issues tab.</p>
<hr>
<h2>License</h2>
<p>This project is licensed under the <strong>GNU General Public License v3.0</strong>.</p>
<p>You are free to:</p>
<ul>
<li>
<p>Use</p>
</li>
<li>
<p>Modify</p>
</li>
<li>
<p>Distribute</p>
</li>
</ul>
<p>As long as you:</p>
<ul>
<li>
<p>Include the license</p>
<p>See [`LICENSE`](https://github.com/NullStudio-dev/blacklan-messenger/blob/main/LICENSE) for full details.</p>
</li>
<li>
<p>Share any changes under the same license</p>
</li>
<li>
<p>Provide attribution</p>
</li>
</ul>
<p align="center">
  <a href="https://github.com/NullStudio-dev/blacklan-messenger">
    🔙 Back to Repository
  </a>
</p>
<hr>
<p>Built with ❤️ by <a href="https://github.com/NullStudio-dev">NullStudio</a></p>