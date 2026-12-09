# Lab: Core Linux Commands (Part 3): Processes, Network and Files

**Date:** 2026-12-09
**Environment:** Ubuntu (my VM) · reference lecture uses Kali Linux
**Reference:** Linux Basic Course, Core Commands 3

---

## 🎯 Objective

Learn commands to inspect processes and network connections, work with text files, and search the file system.

---

## 1. Processes and Open Files

| Command | Purpose | Example |
|---|---|---|
| `ps` | Display running processes | `ps aux` |
| `lsof` | Display open files | `lsof -i` |
| `kill` | Terminate a process | `kill 1845` |

- `ps aux` lists processes of **all users** with their PID.
- `lsof -i` lists files opened by network connections.
- `kill <PID>` asks a process to stop. Use the PID shown by `ps aux`.

---

## 2. Network Commands

| Command | Purpose | Example |
|---|---|---|
| `netstat` | Display network connections | `netstat -antp` |
| `ifconfig` | Display network information | `ifconfig` |
| `ping` | Test network connectivity | `ping google.com` |

`netstat -antp`:

| Flag | Meaning |
|---|---|
| `-a` | all connections and listening ports |
| `-n` | numeric addresses (no name lookup) |
| `-t` | TCP only |
| `-p` | show the PID and program name |

**Observation from the lecture output:** the connections were in state `ESTABLISHED`, from a local address `192.168.1.7` to remote addresses on ports `443` (HTTPS) and `80` (HTTP), all owned by the browser process (`firefox-esr`). The header also warned that **not all processes could be identified** because the command ran without root. With `sudo`, all processes are shown.

> 💡 `netstat` and `ifconfig` are older tools. On modern distributions the equivalents are `ss -tulpn` and `ip a`. They may need to be installed separately (`net-tools` package).

---

## 3. Text and File Commands

| Command | Purpose | Example |
|---|---|---|
| `sort` | Sort the content of a file | `sort a.txt` |
| `uniq` | Remove duplicate lines (**sort first**) | `uniq a.txt` |
| `stat` | Display information about a file | `stat a.txt` |
| `ln` | Create a link file | `ln -s file link` / `ln file link` |
| `find` | Search for files | `find / -name a.txt` |
| `nano` | Text editor | `nano filename` |

- `uniq` only removes **adjacent** duplicates, so use `sort a.txt | uniq`.
- `ln -s file link` creates a **symbolic (soft) link**; `ln file link` creates a **hard link**.
- `find / -name "*.txt"` uses a wildcard; quote it so the shell does not expand it.
- In nano, `Ctrl + O` saves the file and `Ctrl + X` exits.

---

## 4. User Commands

| Command | Purpose | Example |
|---|---|---|
| `whoami` | Display the current user | `whoami` |
| `passwd` | Change a user's password | `passwd student` |

---

## 5. Common Mistakes and Fixes

| Mistake | Result | Fix |
|---|---|---|
| `uniq a.txt` on an unsorted file | Duplicates remain | `sort a.txt \| uniq` |
| `netstat` shows "Not all processes could be identified" | Missing program names | Run with `sudo` |
| `netstat: command not found` | Tool not installed | `sudo apt install net-tools` or use `ss` |
| `find / -name a.txt` | Many `Permission denied` lines | `find / -name a.txt 2>/dev/null` |
| `kill` with the wrong PID | Wrong process stopped | Check the PID with `ps aux` first |
| `*.txt` without quotes in `find` | Unexpected results | Use `"*.txt"` |
| Mixing hard and soft links | Link breaks when the target moves | Use `ln -s` for flexible links |

---

## 🧪 My Practice (fill in with my own VM results)

```bash
# processes
ps aux | head
sleep 300 &
ps aux | grep sleep
kill <PID>

# network
ping -c 3 google.com
ip a
ss -tulpn
sudo netstat -antp        # install net-tools if needed

# text files
printf "b\na\nb\nc\na\n" > a.txt
sort a.txt
sort a.txt | uniq
stat a.txt

# links
ln -s a.txt soft.txt
ln a.txt hard.txt
ls -li a.txt soft.txt hard.txt

# search
find ~ -name "*.txt" 2>/dev/null
whoami
```

---

## 📌 Command Summary

| Command | Purpose |
|---|---|
| `ps aux` | List all running processes |
| `lsof -i` | List network-related open files |
| `kill <PID>` | Terminate a process |
| `netstat -antp` | Show TCP connections with programs |
| `ifconfig` / `ip a` | Show network information |
| `ping <host>` | Test connectivity |
| `sort file` | Sort lines |
| `uniq file` | Remove adjacent duplicates |
| `stat file` | Show file details |
| `ln -s file link` | Create a symbolic link |
| `find / -name "x"` | Search for files by name |
| `whoami` | Show the current user |
| `passwd <user>` | Change a password |

---

## 💡 Key Takeaways

1. `ps aux` and `kill` go together: find the PID first, then stop the process.
2. `netstat -antp` shows who talks to whom; use `sudo` to see all program names.
3. `ss` and `ip a` are the modern replacements for `netstat` and `ifconfig`.
4. `uniq` needs sorted input.
5. Soft links point to a path, hard links point to the same data.
6. Always quote wildcards in `find`.

---

