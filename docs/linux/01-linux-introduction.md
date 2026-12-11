# Linux Introduction

Before learning commands, it helps to know where Linux came from, what "Linux" actually means, and how a Linux system is put together. This page covers the history, the difference between the kernel and a distribution, the main distribution families, and the layers of a running system.

## What You Will Learn

1.  **History**: How Unix, GNU, and Linux came together.
2.  **Kernel vs distribution**: What "Linux" means and what Ubuntu or RHEL add on top.
3.  **Distribution families**: Debian, Red Hat, Alpine, and Arch, and when you meet each.
4.  **Architecture**: The layers from your command down to the hardware.

---

## 1. From Unix to Linux

![From Unix to Linux timeline](../images/linux_history.svg)

| Year | Event | Why it matters |
| :--- | :--- | :--- |
| **1969** | Ken Thompson and Dennis Ritchie build **Unix** at Bell Labs (AT&T). | Introduced "everything is a file", small tools, and pipes. It needed a paid licence. |
| **1983** | Richard Stallman starts the **GNU** project. | Free versions of the tools: `bash`, `gcc`, `glibc`, `ls`, `cp`. The project still had no finished kernel. |
| **1987** | Andrew Tanenbaum releases **MINIX**. | A small Unix-like system for teaching. Its code could be read but not freely shared. |
| **1991** | Linus Torvalds, a 21-year-old student in Helsinki, posts a hobby **kernel**. | Supplied the missing piece: a free kernel. |
| **1992** | Linux is released under the **GPL**. | Anyone can use, change, and share it, as long as they also share their changes. GNU tools + Linux kernel = a complete free OS. |
| **1993+** | **Distributions** appear: Slackware, Debian, Red Hat, and later Ubuntu (2004). | Packaged everything into something you can install. |
| **Today** | Linux runs most servers, nearly all cloud workloads, every Android phone, and all of the top 500 supercomputers. | Docker containers and Kubernetes nodes are Linux. |

*Tip: this is why you sometimes see the name **GNU/Linux**. The kernel is Linux, but many of the everyday tools come from GNU.*

---

## 2. Kernel vs Distribution

![Kernel vs distribution](../images/linux_kernel_distro.svg)

Strictly speaking, **Linux is only the kernel**: the core program that controls the CPU, memory, disks, and network. Nobody installs a bare kernel. You install a **distribution** (a "distro"):

| Layer | What it adds | Example |
| :--- | :--- | :--- |
| **Kernel** | Hardware control, processes, memory, file systems | Linux 6.x |
| **GNU tools and libraries** | Shell, core commands, the C library | `bash`, `coreutils`, `glibc` |
| **Package manager + repositories** | Install and update software safely | `apt`, `dnf`, `apk` |
| **Default configuration + extras** | Installer, init system, security defaults, support period | `systemd`, SELinux, AppArmor |

**Analogy:** the kernel is the engine. Nobody buys just an engine. Car makers like Maruti, Hyundai, and Tata build a complete car around one, the same way Ubuntu, RHEL, and Amazon Linux build a complete system around the Linux kernel.

### Check both on your machine

```bash
uname -r               # kernel version, e.g. 6.8.0-45-generic
cat /etc/os-release    # distribution name and version, e.g. Ubuntu 24.04
```

---

## 3. Distribution Families

![Distribution families](../images/linux_distro_families.svg)

Distributions in the same family share a package format and package manager, so your skills move easily between them.

| Family | Package format / manager | Members | Where you meet it |
| :--- | :--- | :--- | :--- |
| **Debian** | `.deb` · `apt`, `dpkg` | Debian, Ubuntu, Mint, Kali | Most cloud VMs, CI runners, tutorials |
| **Red Hat** | `.rpm` · `dnf` (older: `yum`), `rpm` | RHEL, Fedora, Rocky, AlmaLinux, Amazon Linux | Banks, enterprises, AWS default AMI |
| **Alpine** | `.apk` · `apk` | Alpine | Very small Docker images (about 5 MB) |
| **Arch** | `.pkg.tar.zst` · `pacman` | Arch, Manjaro | Personal desktops, rolling releases |

The same task in each family:

```bash
sudo apt install nginx      # Debian / Ubuntu
sudo dnf install nginx      # RHEL / Fedora / Amazon Linux
apk add nginx               # Alpine (often inside a Dockerfile)
sudo pacman -S nginx        # Arch
```

!!! tip "Which one should a DevOps learner start with?"
    Learn **Ubuntu** first, because most tutorials and CI runners use it. Then learn enough of the **RHEL** family (`dnf`, SELinux) for enterprise jobs and Amazon Linux. You will meet **Alpine** in Dockerfiles.

---

## 4. Linux Architecture

![Linux architecture layers](../images/linux_architecture.svg)

A Linux system is built in layers. Each layer talks only to the layer next to it.

| Layer | What lives there | Role |
| :--- | :--- | :--- |
| **User space** | Applications, shell, utilities, system libraries | Where your programs run. Runs in *user mode* and cannot touch the hardware directly. |
| **System call interface** | `open()`, `read()`, `write()`, `fork()`, `execve()`, `socket()` ... | The only way into the kernel. Roughly 350 calls. |
| **Kernel space** | Process management, memory, file systems, networking, device drivers | Runs in *kernel mode* with full control. Checks permissions on every request. |
| **Hardware** | CPU, RAM, disk, network card, USB | Understands only electrical signals and low-level instructions. |

### Kernel subsystems

| Subsystem | Job |
| :--- | :--- |
| **Process management** | Decides which process gets the CPU and for how long. |
| **Memory management** | Gives each process its own private memory. |
| **File systems** | Turns raw disk blocks into files and directories (`ext4`, `xfs`). |
| **Networking** | Implements TCP/IP and moves packets. |
| **Device drivers** | Talk to each specific piece of hardware. |

### Example: what happens when you run `mkdir demo`

1.  **Shell**: `bash` reads the line and finds `/usr/bin/mkdir`.
2.  **Process**: the shell starts a new process with `fork()` and `execve()`.
3.  **Library**: `mkdir` calls the `glibc` wrapper `mkdir()`.
4.  **System call**: the CPU switches from user mode to kernel mode.
5.  **Kernel**: checks that you have write permission on the current directory, then the file system code creates the directory entry.
6.  **Hardware**: the disk driver writes the change to disk.
7.  **Return**: the kernel returns success, and you get your prompt back.

You can watch the system calls yourself:

```bash
strace -e trace=mkdir,mkdirat mkdir demo   # may need: sudo apt install strace
```

*Why this matters for DevOps: containers are just processes that share the host kernel. Docker uses kernel features (namespaces and cgroups) to isolate them. That is why a Linux container needs a Linux kernel underneath.*

---

## Summary

| Concept | One-line answer |
| :--- | :--- |
| Unix | The 1969 Bell Labs system Linux is modelled on. |
| GNU | Free tools and libraries (`bash`, `gcc`, `glibc`). |
| Linux | The kernel, started by Linus Torvalds in 1991. |
| GPL | The licence that keeps Linux free to use, change, and share. |
| Distribution | Kernel + tools + package manager + configuration. |
| Families | Debian (`apt`), Red Hat (`dnf`), Alpine (`apk`), Arch (`pacman`). |
| User space | Where applications run, without direct hardware access. |
| System call | The only door from user space into the kernel. |
| Kernel space | Controls processes, memory, files, network, and devices. |

**Next:** [Linux Basics](02-linux-basics.md) covers the everyday commands.
