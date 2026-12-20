<div align="center">

# ⚫ barch

### The BlackArch Tools Search & Install Helper

**Search, browse, and install BlackArch security tools — right from your terminal.**

![Shell Script](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![BlackArch](https://img.shields.io/badge/BlackArch-Compatible-black?style=for-the-badge&logo=hackthebox&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Steam Deck Tested](https://img.shields.io/badge/Steam%20Deck-Tested-1A9FFF?style=for-the-badge&logo=steamdeck&logoColor=white)

</div>

![barch banner](https://i.imgur.com/EGbLv5f.jpg)

---

## 🧠 What is `barch`?

`barch` is a lightweight Bash CLI that saves you from opening a browser every time you want to find a BlackArch tool. It downloads and caches the official [BlackArch tools list](https://www.blackarch.org/tools.html), parses it, and gives you a clean, colorized way to **search**, **browse by category**, **check what's installed**, and **install** tools — all without leaving your terminal.

No more scrolling through a giant HTML table. Just `barch -s <keyword>` and go.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Smart search** | Search tools by name or description with instant, colorized results |
| 📂 **Category browsing** | List all BlackArch categories or every tool inside one |
| 📦 **One-command install** | Install by result number *or* by name — your choice |
| ✅ **Installed tracker** | Lists every installed BlackArch package (via `pacman`), with version, description & binaries |
| 🗃️ **Smart caching** | The tools list is cached in `~/.cache/barch/` and only re-downloaded once a month — it survives reboots |
| 🎨 **Colorized output** | Clean, readable terminal output — no wall of plain text |
| 🧾 **JSON export** | Every search/category result is also saved to `~/.cache/barch/search_output.json` |

---

## ⚙️ Requirements

`barch` is intentionally simple — it just wraps tools you likely already have:

- **An Arch Linux–based distribution** (see [Compatibility](#-compatibility) below)
- `bash`
- `curl`
- `gawk` (GNU awk — barch uses gawk-only features; it's the default `awk` on Arch)
- `sed`
- `grep` (GNU grep, for `grep -P`)
- `jq`
- `pacman`
- **Root access, only for installing:** `sudo` (with or without a password), `su`, or running `barch` as root

On startup, `barch` checks all of these (including that `awk` is GNU awk and `grep` supports `-P`). If anything is missing or incompatible, it lists it and offers to install it with `pacman`.

**Root is only needed to install packages** (`-i` and missing dependencies). Searching, browsing categories and listing installed tools work as a normal user. When root is needed, `barch` uses whatever is available: it runs `pacman` directly if you're already root, uses `sudo` if installed (passwordless sudo works fine), and falls back to `su` (root password) if there's no `sudo`.

---

## 💻 Compatibility

> ⚠️ **`barch` only works on Arch Linux–based distributions that use `pacman`.**

| Distro | Status |
|---|---|
| Arch Linux | ✅ Supported |
| CachyOS | ✅ Supported (pacman-based) |
| CachyOS on **Steam Deck** | ✅ Tested for months in daily use |
| SteamOS (stock Steam Deck OS) | ⚠️ Works, with caveats (see below) |
| Ubuntu / Debian | ❌ Not supported (uses `apt`) |
| Fedora / RHEL | ❌ Not supported (uses `dnf`) |

`barch` has been actively used and battle-tested over **several months on a Steam Deck running CachyOS**, in addition to standard Arch installations.

> **Stock SteamOS:** the root filesystem is read-only, so `pacman` can't install anything until you run `sudo steamos-readonly disable` (and set up the pacman keyring). SteamOS updates also wipe packages installed this way, so you'll need to reinstall your tools after each system update.

---

## 📥 Installation

```bash
# Clone the repository
git clone https://github.com/AkiAfroo/barch.git
cd barch

# Make it executable
chmod +x barch

# (Optional) Install it globally so you can run `barch` from anywhere
sudo cp barch /usr/local/bin/barch
```

---

## 🚀 Usage

```bash
barch [-s <name_or_keyword> | -i <number_or_name> | -c [<category>] | -ti | -h | --help]
```

### Options

| Option | Long form | Description |
|---|---|---|
| `-s` | `--search` | Search tools by name or description |
| `-i` | `--install` | Install a tool by result number or by name |
| `-c` | `--categories` | List all categories, or tools within one |
| `-ti` | `--tools-installed` | List all installed BlackArch tools |
| `-h` | `--help` | Show the help message |

---

### 🔍 Search for a tool

```bash
barch -s 0trace
```

```
---------------------------------
Result #1:
Name: 0trace
Version: 1.5
Description: A hop enumeration tool.
Category: blackarch-scanner
Installed: Yes
---------------------------------
```

### 📦 Install a tool

You can install a tool **by its result number** from the last search...

```bash
barch -i 1
```

...or **directly by name**:

```bash
barch -i sqlmap
```

### 📂 Browse categories

List every available category:

```bash
barch -c
```

List every tool inside a specific category:

```bash
barch -c exploitation
```

### ✅ Check what's already installed

```bash
barch -ti
```

```
Installed BlackArch tools:
Name: 0trace
Version: 1.5-7
Description: A hop enumeration tool.
Location: /usr/bin/0trace
---------------------------------
```

---

## 🗂️ How it works

1. On the first run each month, `barch` downloads BlackArch's official tools page and caches it in `~/.cache/barch/tools_DD-MM-YYYY.html` (older months are cleaned up automatically; a broken or partial download is never kept).
2. Depending on the option you pass, it parses that cached page with `gawk` to search or filter by category. `-ti` asks `pacman` directly which BlackArch packages are installed.
3. Search and category results are also saved as JSON to `~/.cache/barch/search_output.json`, which powers `barch -i <number>` for quick installs right after a search.

---

## 🤝 Contributing

Pull requests are welcome! If you'd like to add a feature, fix a bug, or improve compatibility with other pacman-based distros, feel free to open an issue or PR.

---

## 📜 License

This project is licensed under the MIT License — feel free to use, modify, and share it.

---

<div align="center">

Made with 🖤 for the Arch & BlackArch community.

</div>
