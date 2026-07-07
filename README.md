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

---

## 🧠 What is `barch`?

`barch` is a lightweight Bash CLI that saves you from opening a browser every time you want to find a BlackArch tool. It downloads and caches the official [BlackArch tools list](https://blackarch.org/tools.html), parses it, and gives you a clean, colorized way to **search**, **browse by category**, **check what's installed**, and **install** tools — all without leaving your terminal.

No more scrolling through a giant HTML table. Just `barch -s <keyword>` and go.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Smart search** | Search tools by name or description with instant, colorized results |
| 📂 **Category browsing** | List all BlackArch categories or every tool inside one |
| 📦 **One-command install** | Install by result number *or* by name — your choice |
| ✅ **Installed tracker** | See exactly which BlackArch tools are already on your system, with version & path |
| 🗃️ **Smart caching** | The tools list is only re-downloaded once a month, keeping things fast |
| 🎨 **Colorized output** | Clean, readable terminal output — no wall of plain text |
| 🧾 **JSON export** | Every search/category result is also saved to `/tmp/search_output.json` |

---

## ⚙️ Requirements

`barch` is intentionally simple — it just wraps tools you likely already have:

- **An Arch Linux–based distribution** (see [Compatibility](#-compatibility) below)
- `bash`
- `curl`
- `awk`
- `sed`
- `grep`
- `jq`
- `pacman` + `sudo`

---

## 💻 Compatibility

> ⚠️ **`barch` only works on Arch Linux–based distributions that use `pacman`.**

| Distro | Status |
|---|---|
| Arch Linux | ✅ Supported |
| BlackArch Linux | ✅ Supported (native) |
| SteamOS / **Steam Deck** | ✅ Tested for months in daily use |
| EndeavourOS / Manjaro | ✅ Should work (pacman-based) |
| Ubuntu / Debian | ❌ Not supported (uses `apt`) |
| Fedora / RHEL | ❌ Not supported (uses `dnf`) |

`barch` has been actively used and battle-tested over **several months on a Steam Deck**, in addition to standard Arch and BlackArch installations.

---

## 📥 Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/barch.git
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
barch -s nmap
```

```
---------------------------------
Result #1:
Name: nmap
Version: 7.95-1
Description: Utility for network discovery and security auditing
Category: scanner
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
Name: nmap
Version: 7.95-1
Description: Utility for network discovery and security auditing
Location: /usr/bin/nmap
---------------------------------
```

---

## 🗂️ How it works

1. On the first run each month, `barch` downloads BlackArch's official tools page and caches it in `/tmp/tools_DD-MM-YYYY.html`.
2. Depending on the option you pass, it parses that cached page with `awk` to search, filter by category, or cross-check installed packages.
3. Search and category results are also saved as JSON to `/tmp/search_output.json`, which powers `barch -i <number>` for quick installs right after a search.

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
