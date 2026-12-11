# Files and Permissions

Linux decides who can read, change, or run a file from three things: its **owner**, its **group**, and its **permission bits**. This page covers creating and managing files, reading permissions, and changing them safely.

## Topics Covered

1.  **File operations**: Create, copy, move, and delete (`mkdir`, `cp`, `mv`, `rm`).
2.  **Permissions**: Read the `rwx` bits in symbolic and numeric form.
3.  **Ownership**: Change owner and group (`chown`, `chgrp`).
4.  **Special bits**: `setuid`, `setgid`, and the sticky bit.
5.  **Links**: Symbolic and hard links.
6.  **Archives**: Bundle and compress files with `tar`.

---

## 1. Create, Copy, Move, Delete

| Command | Description |
| :--- | :--- |
| `mkdir -p app/logs` | Create a directory and any missing parents. |
| `touch app/notes.txt` | Create an empty file, or update the timestamp if it exists. |
| `cp source.txt backup.txt` | Copy a file. |
| `cp -r dir1 dir2` | Copy a directory and its contents. |
| `cp -p file backup` | Copy and keep permissions and timestamps. |
| `mv old.txt new.txt` | Rename a file, or move it to another directory. |
| `rm file.txt` | Delete a file. |
| `rm -r dir` | Delete a directory and its contents. |
| `rm -i file` | Ask for confirmation before deleting. |
| `rmdir dir` | Delete an empty directory only. |

!!! danger
    `rm` has no trash or undo. Never run `rm -rf` with a variable you have not checked, such as `rm -rf "$DIR/"` when `$DIR` might be empty. List the target with `ls` first.

```bash
mkdir -p ~/project/{src,docs,tests}   # create three sub-directories at once
cp /etc/nginx/nginx.conf ~/nginx.conf.bak
mv report.txt archive/report-2026.txt
rm -ri old-logs/
```

### Wildcards

| Pattern | Matches |
| :--- | :--- |
| `*` | Any number of characters. |
| `?` | Exactly one character. |
| `[abc]` | One of the listed characters. |
| `{a,b}` | Either of the listed words (brace expansion). |

```bash
ls *.log          # every file ending in .log
rm backup-?.tar   # backup-1.tar, backup-2.tar, ...
cp app.{conf,conf.bak} /tmp/
```

---

## 2. Viewing and Editing Text

| Command | Description |
| :--- | :--- |
| `nano file` | Beginner-friendly editor. `Ctrl+O` saves, `Ctrl+X` exits. |
| `vim file` | Powerful editor. `i` inserts, `Esc` then `:wq` saves and quits, `:q!` quits without saving. |
| `diff a.txt b.txt` | Show the differences between two files. |
| `sort file` | Sort lines. |
| `uniq` | Remove adjacent duplicate lines (use after `sort`). |
| `cut -d: -f1 /etc/passwd` | Print the first colon-separated field. |

---

## 3. How Permissions Read

`ls -l` prints a line like this:

```text
-rwxr-xr-- 1 alice devs 2048 Jan 10 09:30 deploy.sh
```

| Part | Value | Meaning |
| :--- | :--- | :--- |
| Type | `-` | `-` file, `d` directory, `l` symbolic link. |
| Owner | `rwx` | Owner can read, write, and execute. |
| Group | `r-x` | Group can read and execute. |
| Others | `r--` | Everyone else can only read. |
| Owner name | `alice` | The user who owns the file. |
| Group name | `devs` | The group that owns the file. |

### What each bit means

| Bit | On a file | On a directory |
| :--- | :--- | :--- |
| `r` (read) | View the contents. | List the names inside. |
| `w` (write) | Change the contents. | Create, rename, or delete files inside. |
| `x` (execute) | Run it as a program. | Enter it with `cd` and reach files inside. |

*A directory needs `x` to be usable. Without it you cannot `cd` into it, even if you can read it.*

### The same bits as numbers

Add the values you want for each of owner, group, and others.

| Number | Binary | Permission |
| :--- | :--- | :--- |
| `4` | `100` | read |
| `2` | `010` | write |
| `1` | `001` | execute |
| `7` | `111` | `4+2+1`: read, write, execute (`rwx`) |
| `6` | `110` | `4+2`: read, write (`rw-`) |
| `5` | `101` | `4+1`: read, execute (`r-x`) |
| `0` | `000` | none (`---`) |

### Common modes

| Mode | Symbolic | Typical use |
| :--- | :--- | :--- |
| `755` | `rwxr-xr-x` | Programs and scripts, public directories. |
| `644` | `rw-r--r--` | Normal files and config files. |
| `600` | `rw-------` | Private files such as SSH keys. |
| `700` | `rwx------` | Private directories such as `~/.ssh`. |
| `664` | `rw-rw-r--` | Files shared with a group. |
| `777` | `rwxrwxrwx` | Anyone can do anything. **Avoid.** |

---

## 4. Change Permissions and Ownership

### `chmod`

**Syntax:**
```bash
chmod [options] <mode> <file...>
```

**Numeric mode** sets all bits at once:

```bash
chmod 644 app.conf
chmod 755 deploy.sh
chmod 600 ~/.ssh/id_rsa
```

**Symbolic mode** changes only what you name. Combine *who* (`u` user, `g` group, `o` others, `a` all), an *operator* (`+` add, `-` remove, `=` set), and the *bits*.

```bash
chmod +x script.sh        # add execute for everyone
chmod u+x script.sh       # add execute for the owner only
chmod g-w shared.txt      # remove write from the group
chmod o= secret.txt       # remove all access for others
chmod -R 755 public/      # apply recursively
```

### `chown` and `chgrp`

**Syntax:**
```bash
chown [options] <owner>[:<group>] <file...>
```

```bash
sudo chown alice file.txt              # change owner
sudo chown alice:devs file.txt         # change owner and group
sudo chown -R www-data:www-data /var/www/html
sudo chgrp devs file.txt               # change group only
```

### `umask`

`umask` controls the default permissions of new files.

- New files start from `666`; new directories start from `777`.
- The umask is subtracted from that. With `umask 022`, new files get `644` and new directories get `755`.
- Run `umask` alone to see the current value.

### `sudo`

`sudo` runs one command as root. Use it for system paths such as `/etc` and `/usr`, and avoid it for everyday work in your home directory.

---


## 5. Special Permission Bits

| Bit | Number | Effect | Example |
| :--- | :--- | :--- | :--- |
| **setuid** | `4000` | Runs the file as its owner, not the caller. | `/usr/bin/passwd` |
| **setgid** | `2000` | On a file, runs as the group. On a directory, new files inherit the directory's group. | Shared project directories |
| **sticky** | `1000` | In a directory, only a file's owner can delete it. | `/tmp` |

```bash
chmod g+s /srv/shared     # new files inherit the group
chmod +t /srv/uploads     # sticky bit
chmod 1777 /tmp           # sticky bit, open to everyone
ls -ld /tmp               # shows drwxrwxrwt (the final t is the sticky bit)
```

---

## 6. Paths You Will Use Often

| Path | Purpose |
| :--- | :--- |
| `/home/user` | A person's home directory. |
| `/root` | The root user's home directory. |
| `/etc` | System configuration files. |
| `/var/log` | Logs. |
| `/var/lib` | Application data, such as databases and Docker data. |
| `/tmp` | Temporary files. Cleared across reboots on many systems. |
| `/usr/bin`, `/usr/local/bin` | Installed programs. |
| `/opt` | Optional, third-party software. |
| `/proc`, `/sys` | Live kernel and process information (not real files on disk). |
| `/dev` | Device files. |

---

## 7. Links

| Type | Command | Behaviour |
| :--- | :--- | :--- |
| **Symbolic (soft)** | `ln -s target linkname` | Points at a path. Breaks if the target is moved or deleted. Can point to directories and across filesystems. |
| **Hard** | `ln target linkname` | A second name for the same file data. Survives deletion of the original name. Cannot point at a directory. |

```bash
ln -s /etc/nginx/nginx.conf ~/nginx.conf
ls -l ~/nginx.conf       # shows: nginx.conf -> /etc/nginx/nginx.conf
```

*Deleting a symbolic link does not delete the target.*

---

## 8. Archives and Compression

| Command | Description |
| :--- | :--- |
| `tar -czf backup.tar.gz dir/` | Create a gzip-compressed archive. |
| `tar -xzf backup.tar.gz` | Extract an archive. |
| `tar -xzf backup.tar.gz -C /tmp` | Extract into a specific directory. |
| `tar -tzf backup.tar.gz` | List the contents without extracting. |
| `zip -r backup.zip dir/` | Create a zip file. |
| `unzip backup.zip` | Extract a zip file. |

The `tar` flags: `c` create, `x` extract, `t` list, `z` gzip, `f` file name, `v` verbose.

---

## 9. Troubleshooting Permission Errors

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| `Permission denied` running a script | Missing execute bit. | `chmod +x script.sh` |
| `Permission denied` editing a file in `/etc` | You are not root. | Use `sudo`. |
| `Permission denied` entering a directory | Missing `x` on the directory. | `chmod +x dir` |
| SSH says the private key is "too open" | Key is readable by others. | `chmod 600 ~/.ssh/id_rsa` |
| Web server cannot read files | Wrong owner or mode. | `chown` to the web user, `chmod 644` for files and `755` for directories. |

Check things in this order:

1. `ls -l file` to see the owner, group, and bits.
2. `id` to see who you are and which groups you belong to.
3. `ls -ld dir` for every directory on the path. You need `x` on each one.

---

## Summary Cheat Sheet

| Task | Command |
| :--- | :--- |
| Make nested directories | `mkdir -p a/b/c` |
| Copy a directory | `cp -r src dst` |
| Rename or move | `mv old new` |
| Delete a directory | `rm -r dir` |
| Make a script runnable | `chmod +x script.sh` |
| Set exact permissions | `chmod 644 file` |
| Change owner and group | `sudo chown user:group file` |
| Create a symbolic link | `ln -s target link` |
| Create a gzip archive | `tar -czf out.tar.gz dir/` |
| Extract an archive | `tar -xzf out.tar.gz` |

