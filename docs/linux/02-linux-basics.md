# Linux Basics

Linux is the operating system most servers, containers, and CI runners use. These notes cover the commands and concepts you need before moving on to Docker, Kubernetes, and shell scripts.

*New to Linux? Read [Introduction and Architecture](01-linux-introduction.md) first for the history, distributions, and how the kernel fits in.*

## Linux Learning Overview

1.  **Understand**: Know the pieces of the system (kernel, shell, distribution).
2.  **Navigate**: Move around the filesystem (`pwd`, `ls`, `cd`).
3.  **Inspect**: Read files and logs (`cat`, `less`, `head`, `tail`).
4.  **Search**: Find files and text (`find`, `grep`, `which`).
5.  **Manage**: Control processes, services, and packages (`ps`, `systemctl`, `apt`, `dnf`).
6.  **Learn**: Use built-in help (`man`, `--help`, `type`).

---

## 1. What You Are Working With

| Component | Role | Example |
| :--- | :--- | :--- |
| **Kernel** | Talks to CPU, memory, disks, and the network. | Linux kernel |
| **Shell** | Reads your commands and runs them. | `bash`, `sh`, `zsh` |
| **Distribution** | A packaged Linux: kernel + tools + package manager. | Ubuntu, Debian, RHEL, Fedora |
| **Package manager** | Installs and updates software. | `apt`, `dnf` |
| **Init system** | Starts and supervises services at boot. | `systemd` |

**Everything is a file.** Processes, disks, devices, and settings are all reached through paths. For example:

- `/proc/cpuinfo` describes your CPU.
- `/dev/sda` is a disk.
- `/etc/os-release` tells you which distribution you are on.

### Check your system

```bash
cat /etc/os-release   # distribution name and version
uname -r              # kernel version
uname -a              # full kernel and architecture info
hostname              # machine name
whoami                # current user
id                    # user ID and group memberships
uptime                # how long the machine has been running
```

---

## 2. Where You Are (Navigation)

| Command | Description |
| :--- | :--- |
| `pwd` | Print the current (working) directory. |
| `ls` | List the files in the current directory. |
| `ls -l` | Long listing: permissions, owner, size, date. |
| `ls -a` | Include hidden files (names starting with `.`). |
| `ls -la` | Long listing including hidden files. |
| `ls -lh` | Human-readable sizes (`4.0K`, `1.2M`). |
| `ls -lt` | Sort by modification time, newest first. |
| `cd /path` | Move into a directory. |
| `cd -` | Return to the previous directory. |
| `cd ~` or `cd` | Go to your home directory. |
| `cd ..` | Go up one level. |

### Absolute vs relative paths

- **Absolute** paths start at `/` and work from anywhere: `/var/log/syslog`.
- **Relative** paths start from where you are now: `logs/app.log`.
- `.` means the current directory. `..` means the parent directory.
- `~` is shorthand for your home directory.

```bash
cd /var/log          # absolute path
cd ../nginx          # relative path: up one level, then into nginx
cd ~/projects        # inside your home directory
```

---

## 3. Looking at Files

| Command | Description |
| :--- | :--- |
| `cat file` | Print a whole file. Best for short files. |
| `less file` | Scroll through a file. `q` quits, `/word` searches, `n` jumps to the next match. |
| `head -n 20 file` | Show the first 20 lines. |
| `tail -n 20 file` | Show the last 20 lines. |
| `tail -f file` | Follow a file as new lines are written. |
| `wc -l file` | Count the lines in a file. |
| `file name` | Show what type of file it is. |

```bash
less /etc/ssh/sshd_config
tail -n 50 /var/log/syslog
tail -f /var/log/nginx/access.log     # press Ctrl+C to stop following
wc -l /etc/passwd
```

*Tip: use `tail -f` while restarting a service to watch errors appear as they happen.*

---

## 4. Finding Things

| Command | Description |
| :--- | :--- |
| `which nginx` | Show the program that runs when you type that name. |
| `type cd` | Show whether a name is a builtin, an alias, or a file. |
| `find` | Search for files by name, type, size, or age. |
| `grep` | Search inside files for text. |
| `history` | List commands you already ran. |

### `find`

**Syntax:**
```bash
find <where> [tests] [actions]
```

```bash
find /etc -name "*.conf"             # by name
find /var/log -type f -size +100M    # files larger than 100 MB
find /tmp -type f -mtime +7          # files not modified for 7+ days
find . -type d -name "node_modules"  # directories with a given name
```

### `grep`

**Syntax:**
```bash
grep [options] <pattern> <file...>
```

| Option | Description |
| :--- | :--- |
| `-i` | Ignore case. |
| `-n` | Show line numbers. |
| `-r` / `-R` | Search directories recursively. |
| `-v` | Show lines that do **not** match. |
| `-c` | Count matching lines. |
| `-E` | Use extended regular expressions. |

```bash
grep -R "Listen" /etc/nginx
grep -in "error" /var/log/syslog
grep -v "^#" /etc/ssh/sshd_config    # hide comment lines
```

### Pipes and redirection

A **pipe** (`|`) sends the output of one command into the next. **Redirection** sends output to a file.

| Symbol | Meaning |
| :--- | :--- |
| `cmd1 \| cmd2` | Pass the output of `cmd1` to `cmd2`. |
| `cmd > file` | Write output to a file, replacing its contents. |
| `cmd >> file` | Append output to a file. |
| `cmd 2> file` | Write only error messages to a file. |
| `cmd > file 2>&1` | Write output and errors to the same file. |

```bash
ps aux | grep nginx
cat /var/log/syslog | grep -i error | tail -n 10
ls -la > listing.txt
```

---

## 5. Processes and Services

### Processes

| Command | Description |
| :--- | :--- |
| `ps aux` | List all running processes. |
| `ps aux \| grep name` | Find a process by name. |
| `top` | Live CPU and memory use. `q` quits. |
| `htop` | A friendlier `top` (may need installing). |
| `kill PID` | Ask a process to stop (sends `SIGTERM`). |
| `kill -9 PID` | Force a process to stop (sends `SIGKILL`). |
| `pkill name` | Stop processes by name. |
| `free -h` | Memory usage. |
| `df -h` | Disk space per filesystem. |
| `du -sh dir` | Total size of a directory. |

!!! warning
    Try plain `kill PID` first. `kill -9` gives the process no chance to clean up, which can leave locks or half-written files.

### Services with `systemctl`

Most modern distributions use `systemd` to manage services.

| Command | Description |
| :--- | :--- |
| `systemctl status ssh` | Show whether a service is running, with recent log lines. |
| `sudo systemctl start ssh` | Start a service now. |
| `sudo systemctl stop ssh` | Stop a service now. |
| `sudo systemctl restart ssh` | Stop and start a service. |
| `sudo systemctl reload nginx` | Re-read configuration without dropping connections. |
| `sudo systemctl enable ssh` | Start the service automatically at boot. |
| `sudo systemctl disable ssh` | Do not start at boot. |
| `systemctl is-active ssh` | Print `active` or `inactive`. Handy in scripts. |

### Logs with `journalctl`

```bash
journalctl -u nginx              # logs for one service
journalctl -u nginx -f           # follow them live
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b             # errors since the last boot
```

---


## 6. Packages

### Ubuntu and Debian (`apt`)

| Command | Description |
| :--- | :--- |
| `sudo apt update` | Refresh the package index. |
| `sudo apt upgrade` | Upgrade installed packages. |
| `sudo apt install nginx` | Install a package. |
| `sudo apt remove nginx` | Remove a package, keep its config files. |
| `sudo apt purge nginx` | Remove a package and its config files. |
| `apt search nginx` | Search for packages. |
| `apt show nginx` | Show package details. |

### RHEL, CentOS, and Fedora (`dnf`)

| Command | Description |
| :--- | :--- |
| `sudo dnf install nginx` | Install a package. |
| `sudo dnf remove nginx` | Remove a package. |
| `sudo dnf update` | Update installed packages. |
| `dnf search nginx` | Search for packages. |
| `dnf info nginx` | Show package details. |

*Tip: run `sudo apt update` before `sudo apt install` on Ubuntu. Otherwise you may get an old version or a "package not found" error.*

---

## 7. Users and Privilege

| Command | Description |
| :--- | :--- |
| `whoami` | Show the current user. |
| `id` | Show UID, GID, and groups. |
| `sudo command` | Run one command as root. |
| `sudo -i` | Open a root shell. Leave with `exit`. |
| `su - username` | Switch to another user. |
| `sudo useradd -m alice` | Create a user with a home directory. |
| `sudo passwd alice` | Set a user's password. |
| `sudo usermod -aG docker alice` | Add a user to a group. |

*Users are stored in `/etc/passwd`. Groups are stored in `/etc/group`. A user must log out and back in before a new group membership takes effect.*

---

## 8. Networking Basics

| Command | Description |
| :--- | :--- |
| `ip addr` | Show network interfaces and IP addresses. |
| `ping -c 3 host` | Test reachability with 3 packets. |
| `curl -I https://example.com` | Fetch only the HTTP headers. |
| `curl -o file URL` | Download a URL to a file. |
| `ss -tulpn` | Show listening ports and the processes that own them. |
| `dig example.com` | Look up DNS records. |
| `ssh user@host` | Open a remote shell. |
| `scp file user@host:/path` | Copy a file to a remote host. |

---

## 9. Getting Help

| Command | Description |
| :--- | :--- |
| `man ls` | Open the full manual page. `q` quits. |
| `ls --help` | Print a short usage summary. |
| `type cd` | Tell whether a name is a builtin, alias, or file. |
| `apropos keyword` | Search manual pages by keyword. |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| ++tab++ | Complete a command or path. Press twice to list options. |
| ++ctrl+c++ | Stop the running command. |
| ++ctrl+d++ | Exit the shell or end input. |
| ++ctrl+l++ | Clear the screen. |
| ++ctrl+r++ | Search command history. |
| ++ctrl+a++ / ++ctrl+e++ | Jump to the start or end of the line. |

---

## Summary Cheat Sheet

| Task | Command |
| :--- | :--- |
| Where am I? | `pwd` |
| List files | `ls -la` |
| Read a file | `less file` |
| Follow a log | `tail -f file` |
| Find a file | `find /path -name "pattern"` |
| Search text | `grep -R "text" /path` |
| List processes | `ps aux` |
| Service status | `systemctl status name` |
| Install a package | `sudo apt install name` |
| Disk space | `df -h` |
| Memory | `free -h` |
| Listening ports | `ss -tulpn` |
| Help | `man command` |

