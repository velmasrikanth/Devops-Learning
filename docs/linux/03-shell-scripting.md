# Shell Scripting

A shell script is a text file of commands the shell runs in order. Use one when you repeat the same steps: install packages, check a service, or prepare a server.

## Topics Covered

1.  **First script**: Shebang, strict mode, and running a file.
2.  **Variables**: Assign, expand, and pass arguments.
3.  **Tests and branches**: `if`, `case`, and the common test operators.
4.  **Loops**: `for`, `while`, and reading files line by line.
5.  **Functions**: Reusable blocks and return codes.
6.  **Errors and cleanup**: Exit codes, `trap`, and logging.
7.  **Real examples**: Scripts you can adapt for servers and CI.

---

## 1. A First Script

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Host: $(hostname)"
echo "User: $(whoami)"
```

| Line | Meaning |
| :--- | :--- |
| `#!/usr/bin/env bash` | The **shebang**. Tells the system to run the file with Bash. |
| `set -e` | Stop the script when a command fails. |
| `set -u` | Stop the script when a variable is unset. |
| `set -o pipefail` | Make a pipeline fail if any command in it fails. |

Make it runnable and start it:

```bash
chmod +x check-host.sh
./check-host.sh
```

You can also run it without the execute bit: `bash check-host.sh`.

*Tip: add `set -x` while debugging. Bash prints each command before it runs it.*

---

## 2. Variables

| Syntax | Description |
| :--- | :--- |
| `name="web-01"` | Assign a value. **No spaces** around `=`. |
| `echo "$name"` | Print it. Quote the expansion so spaces stay intact. |
| `${name}` | Braces separate the name from text that follows: `${name}-prod`. |
| `$(date +%F)` | Command substitution: run a command and keep its output. |
| `readonly NAME="x"` | A constant that cannot be changed. |
| `export VAR="x"` | Make the variable visible to programs the script starts. |

### Special variables

| Variable | Meaning |
| :--- | :--- |
| `$0` | Script name. |
| `$1`, `$2`, ... | Arguments. |
| `$#` | Number of arguments. |
| `$@` | All arguments, each kept separate. Use as `"$@"`. |
| `$?` | Exit code of the last command (`0` means success). |
| `$$` | Process ID of the script. |

### Default values

| Syntax | Result |
| :--- | :--- |
| `${var:-default}` | Use `default` when `var` is unset or empty. |
| `${var:=default}` | Same, and also assign it to `var`. |
| `${var:?message}` | Stop with `message` when `var` is unset or empty. |

```bash
#!/usr/bin/env bash
set -euo pipefail

service="${1:-nginx}"
echo "Checking ${service}"
systemctl is-active "$service"
```

Run it as `./check-service.sh ssh`. If you omit the argument, it checks `nginx`.

### Reading input

```bash
read -r -p "Environment (dev/prod): " env
read -r -s -p "Token: " token   # -s hides what you type
echo
```

---

## 3. Tests and Branches

### `if`

```bash
if [[ -f /etc/os-release ]]; then
  echo "This machine has an os-release file"
elif [[ -f /etc/redhat-release ]]; then
  echo "RHEL-family release file found"
else
  echo "No release file found"
fi
```

### File tests

| Test | True when |
| :--- | :--- |
| `-f path` | It is a regular file. |
| `-d path` | It is a directory. |
| `-e path` | It exists (any type). |
| `-r path` / `-w path` / `-x path` | It is readable / writable / executable. |
| `-s path` | It exists and is not empty. |

### String and number tests

| Test | True when |
| :--- | :--- |
| `-z "$var"` | The variable is empty. |
| `-n "$var"` | The variable is not empty. |
| `[[ "$a" == "$b" ]]` | The strings are equal. |
| `[[ "$a" != "$b" ]]` | The strings differ. |
| `[[ "$a" == web-* ]]` | The string matches a pattern. |
| `(( a > b ))` | Arithmetic comparison. |
| `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Number comparison inside `[[ ]]`. |

Combine tests with `&&` (and), `||` (or), and `!` (not):

```bash
if [[ -d /var/log && -w /var/log ]]; then
  echo "Log directory is writable"
fi
```

### `case`

```bash
case "${1:-}" in
  start)   echo "Starting" ;;
  stop)    echo "Stopping" ;;
  restart) echo "Restarting" ;;
  *)       echo "Usage: $0 {start|stop|restart}"; exit 1 ;;
esac
```

---


## 4. Loops

### `for`

```bash
for package in curl git vim; do
  sudo apt install -y "$package"
done
```

```bash
for file in /var/log/*.log; do
  echo "${file}: $(wc -l < "$file") lines"
done
```

```bash
for i in {1..5}; do
  echo "Attempt $i"
done
```

### `while`

```bash
while read -r host; do
  echo "Pinging ${host}"
  ping -c 1 "$host"
done < hosts.txt
```

Retry until a service is ready:

```bash
attempt=0
until curl -fsS http://localhost:8080/health > /dev/null; do
  attempt=$((attempt + 1))
  if (( attempt >= 10 )); then
    echo "Service did not become healthy" >&2
    exit 1
  fi
  sleep 3
done
```

| Keyword | Meaning |
| :--- | :--- |
| `for x in list` | Repeat for each item. |
| `while cmd` | Repeat while the command succeeds. |
| `until cmd` | Repeat until the command succeeds. |
| `break` | Leave the loop. |
| `continue` | Skip to the next round. |

---

## 5. Functions

```bash
log() {
  echo "[$(date +%T)] $*"
}

require_root() {
  if [[ $EUID -ne 0 ]]; then
    echo "Run this script with sudo" >&2
    return 1
  fi
}

log "Starting"
require_root
```

- Define a function before you call it.
- Arguments arrive as `$1`, `$2`, ... inside the function.
- `return N` sets the function's exit code. `echo` is how you return text.
- Use `local name="x"` so variables do not leak out of the function.

```bash
get_ip() {
  local iface="${1:-eth0}"
  ip -4 addr show "$iface" | awk '/inet / {print $2}'
}

addr="$(get_ip eth0)"
```

---

## 6. Errors, Exit Codes, and Cleanup

### Exit codes

- Every command returns a number. `0` means success. Anything else means failure.
- `$?` holds the code of the last command.
- `exit 1` ends your script with a failure code. CI tools use this to mark a job as failed.

```bash
if grep -q "ERROR" app.log; then
  echo "Errors found" >&2
  exit 1
fi
```

### `&&` and `||`

```bash
mkdir -p backup && cp app.conf backup/     # copy only if mkdir worked
systemctl is-active nginx || sudo systemctl start nginx
```

### `trap` for cleanup

```bash
tmpdir="$(mktemp -d)"
trap 'rm -rf "$tmpdir"' EXIT

echo "Working in ${tmpdir}"
```

The `EXIT` trap runs when the script ends, whether it succeeded or failed.

### Standard streams

| Stream | Number | Use |
| :--- | :--- | :--- |
| stdin | `0` | Input. |
| stdout | `1` | Normal output. |
| stderr | `2` | Errors. Send messages with `echo "msg" >&2`. |

---


## 7. Real Examples

### Disk space check

```bash
#!/usr/bin/env bash
set -euo pipefail

threshold="${1:-80}"
usage="$(df --output=pcent / | tail -n 1 | tr -dc '0-9')"

echo "Root filesystem is ${usage}% full"

if (( usage >= threshold )); then
  echo "WARNING: usage is above ${threshold}%" >&2
  exit 1
fi
```

### Install packages if missing

```bash
#!/usr/bin/env bash
set -euo pipefail

packages=(curl git vim)

for pkg in "${packages[@]}"; do
  if dpkg -s "$pkg" > /dev/null 2>&1; then
    echo "${pkg} is already installed"
  else
    echo "Installing ${pkg}"
    sudo apt install -y "$pkg"
  fi
done
```

### Backup a directory

```bash
#!/usr/bin/env bash
set -euo pipefail

source_dir="${1:?Usage: $0 <source-dir> [dest-dir]}"
dest_dir="${2:-/tmp/backups}"
stamp="$(date +%F-%H%M)"
archive="${dest_dir}/$(basename "$source_dir")-${stamp}.tar.gz"

mkdir -p "$dest_dir"
echo "Creating ${archive}"
tar -czf "$archive" -C "$(dirname "$source_dir")" "$(basename "$source_dir")"
echo "Done: $(du -h "$archive" | cut -f1)"
```

### Arrays

```bash
servers=(web-01 web-02 db-01)

echo "First: ${servers[0]}"
echo "All: ${servers[@]}"
echo "Count: ${#servers[@]}"

servers+=(cache-01)
```

### Text tools you will use in scripts

| Tool | Example | Purpose |
| :--- | :--- | :--- |
| `awk` | `awk '{print $1}' access.log` | Print a column. |
| `sed` | `sed -i 's/old/new/g' file` | Replace text in a file. |
| `cut` | `cut -d: -f1 /etc/passwd` | Take one field. |
| `sort` / `uniq` | `sort file \| uniq -c` | Count repeated lines. |
| `tr` | `tr 'a-z' 'A-Z'` | Translate characters. |
| `xargs` | `find . -name "*.tmp" \| xargs rm` | Turn input lines into arguments. |

---

## 8. Scheduling with `cron`

Edit your schedule with `crontab -e`. Each line has five time fields and a command.

```text
# minute hour day-of-month month day-of-week command
0 2 * * *    /home/alice/scripts/backup.sh >> /var/log/backup.log 2>&1
*/5 * * * *  /home/alice/scripts/check-service.sh nginx
```

| Field | Range |
| :--- | :--- |
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-7 (0 and 7 are Sunday) |

- Use absolute paths in cron jobs. Cron runs with a minimal `PATH`.
- Redirect output to a log file so you can see failures.
- `crontab -l` lists your jobs.

---

## 9. Best Practices

- Start every script with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Quote every expansion: `"$var"`, not `$var`.
- Prefer `[[ ]]` over `[ ]`.
- Keep scripts small and name them after the job they do.
- Print what the script is about to change before it changes it.
- Check required arguments and tools at the top of the script.
- Send errors to stderr with `>&2` and exit with a non-zero code.
- Use `local` for variables inside functions.
- Use `mktemp` for temporary files and clean them up with `trap`.
- Do not put passwords in the script. Read them from the environment or a secret store.
- Run `shellcheck script.sh` to catch common mistakes before you ship.
- Keep scripts in Git so you can review changes.

### Common mistakes

| Mistake | Problem | Fix |
| :--- | :--- | :--- |
| `name = "x"` | Spaces around `=` make Bash run a command called `name`. | `name="x"` |
| `rm -rf $dir/*` | An empty `$dir` becomes `rm -rf /*`. | Quote it and use `${dir:?}`. |
| `for f in $(ls)` | Breaks on file names with spaces. | `for f in *` |
| `cd dir; rm *` | If `cd` fails, `rm` runs in the wrong place. | `cd dir && rm *`, or use `set -e`. |
| Unquoted `$@` | Arguments with spaces are split apart. | `"$@"` |

---

## Summary Cheat Sheet

| Task | Syntax |
| :--- | :--- |
| Shebang | `#!/usr/bin/env bash` |
| Strict mode | `set -euo pipefail` |
| Variable | `name="value"` and `"$name"` |
| Argument with default | `"${1:-default}"` |
| Run a command and keep output | `out="$(command)"` |
| If file exists | `if [[ -f path ]]; then ... fi` |
| Loop over a list | `for x in a b c; do ... done` |
| Read lines from a file | `while read -r line; do ... done < file` |
| Function | `name() { ...; }` |
| Cleanup on exit | `trap 'cleanup' EXIT` |
| Fail the script | `exit 1` |
| Lint | `shellcheck script.sh` |

