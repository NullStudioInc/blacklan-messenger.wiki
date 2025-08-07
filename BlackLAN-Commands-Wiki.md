 🧾 BlackLAN Command Reference

Welcome to the **BlackLAN Commands** Wiki. This section documents all available terminal commands used by clients and admins in the BlackLAN environment.

> This page covers usage, description, permissions, and examples.


##  Table of Contents

* [/users](#users)
* [/msg](#msg)
* [/nick](#nick)
* [/ping](#ping)
* [/status](#status)
* [/clear](#clear)
* [/exit](#exit)
* [/kick](#kick)    - admin cmd
* [/ban](#ban)      - admin cmd
* [/mute](#mute)    - admin cmd



## /users

**Description:** Lists all active users.
**Usage:** `/users`
**Example:**

```bash
/users
```

**Permission:** All users

## /msg

**Description:** Sends a private message to a specific user.
**Usage:** `/msg <username> <message>`
**Example:**

```bash
/msg alice Hello Alice!
```

**Permission:** All users

---

## /nick

**Description:** Changes your current username.
**Usage:** `/nick <new_username>`
**Example:**

```bash
/nick ghost42
```

**Permission:** All users



## /ping

**Description:** Simulates ping to another user and displays latency.
**Usage:** `/ping <username>`
**Example:**

```bash
/ping bob
```

**Permission:** All users



## /status

**Description:** Sets your current status.
**Options:** `online`, `away`, `dnd`
**Usage:** `/status <status>`
**Example:**

```bash
/status away
```

**Permission:** All users



## /clear

**Description:** Clears your terminal screen.
**Usage:** `/clear`
**Example:**

```bash
/clear
```

**Permission:** All users



## /exit

**Description:** Disconnects from the server.
**Usage:** `/exit`
**Example:**

```bash
/exit
```

**Permission:** All users



## /kick

**Description:** Kicks a user from the server.
**Usage:** `/kick <username>`
**Example:**

```bash
/kick troublemaker
```

**Permission:** Admin only



## /ban

**Description:** Bans a user from the server (temporary simulation).
**Usage:** `/ban <username>`
**Example:**

```bash
/ban spammer
```

**Permission:** Admin only



## /mute

**Description:** Mutes a user for a specified time.
**Usage:** `/mute <username> [duration_minutes]`
**Example:**

```bash
/mute loudguy 10
```

**Permission:** Admin only



> 🔐 **Note:** Admins are identified by the username `admin`. Admin-only commands will be rejected if issued by others.



<p align="center">
  <a href="https://github.com/NullStudio-dev/blacklan-messenger/wiki/BlackLAN-Wiki">
    🔙 Back to Main Wiki
  </a>
</p>