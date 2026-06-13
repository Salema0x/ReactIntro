# Module 1 — Linux

> ~90% of cloud servers run Linux. If you can only master one tool deeply, make it Linux. This is the single highest-ROI module for a junior DevOps engineer.

Topics: Linux basics · Filesystem · Permissions · Users & Groups · SSH · Process Management · Systemd · Bash Scripting · Log Analysis · Package Management · Monitoring Linux Systems.

---

## How to practice this module

Spin up a real Linux box. Pick one:
- **WSL2** (Windows) — `wsl --install -d Ubuntu`
- **Multipass / VirtualBox** VM with Ubuntu 22.04/24.04
- A cheap cloud VM (AWS EC2 `t3.micro` free tier, or a $4/mo VPS)
- Docker: `docker run -it ubuntu:24.04 bash`

Use **Ubuntu/Debian** primarily and **be aware** of RHEL/CentOS/Amazon Linux differences (mainly the package manager: `apt` vs `dnf/yum`).

---

## 1.1 Linux Basics

**What it is.** Linux is an open-source, Unix-like operating system kernel; "distributions" (Ubuntu, Debian, RHEL, Amazon Linux, Alpine) bundle the kernel with tools. As a DevOps engineer you live in the **terminal/shell** (usually `bash` or `zsh`).

**Why companies use it.** Free, stable, secure, scriptable, runs everything from containers to Kubernetes nodes to CI runners.

**The 40 commands you'll use every single day:**

Navigation & files:
```bash
pwd                 # print working directory
ls -lah             # list, long, all (incl hidden), human sizes
cd /path            # change directory ( cd - goes to previous )
tree                # directory tree (install separately)
find / -name "*.log" -type f      # search filesystem
locate nginx.conf   # fast DB-based search (updatedb)
```
Viewing & editing:
```bash
cat file            # print file
less file           # page through (q to quit) — use for big files
head -n 50 file     # first 50 lines
tail -n 100 file    # last 100 lines
tail -f /var/log/app.log   # FOLLOW a log live — huge for debugging
nano file / vim file       # editors
```
Manipulating files:
```bash
cp src dst          # copy ( -r for dirs )
mv src dst          # move/rename
rm file             # remove ( -r dirs, -f force — DANGEROUS )
mkdir -p a/b/c      # make nested dirs
touch file          # create empty / update timestamp
ln -s target link   # symbolic link
```
Text processing (the DevOps power tools):
```bash
grep "ERROR" app.log            # search text ( -i ignore case, -r recursive, -v invert, -n line numbers )
grep -E "404|500" access.log    # regex
awk '{print $1}' access.log      # column extraction (here: 1st field)
sed 's/foo/bar/g' file           # find/replace stream
cut -d: -f1 /etc/passwd          # cut by delimiter
sort | uniq -c | sort -rn        # count & rank (top offenders)
wc -l file                       # count lines
tr 'a-z' 'A-Z'                   # translate chars
```
System & misc:
```bash
df -h               # disk free by filesystem
du -sh *            # disk usage per item
free -h             # memory usage
uptime              # load averages
whoami / id         # current user & groups
history             # command history
man <cmd> / <cmd> --help   # documentation
which <cmd>          # path of a binary
echo $PATH          # env variables
export VAR=value    # set env var
```
Pipes & redirection (master these):
```bash
cmd1 | cmd2         # pipe stdout of cmd1 into cmd2
cmd > file          # redirect stdout (overwrite)
cmd >> file         # append
cmd 2> err.log      # redirect stderr
cmd > out.log 2>&1  # both stdout+stderr
cmd < input.txt     # stdin from file
```

> 💡 The DevOps debugging combo: `grep + awk + sort + uniq` over logs answers most "what's going wrong" questions. Example: top 10 IPs hitting your server:
> ```bash
> awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
> ```

**🛠️ Exercises.**
1. From `/`, navigate to `/var/log` using both absolute and relative paths.
2. Find all `.conf` files under `/etc` modified in the last 7 days: `find /etc -name "*.conf" -mtime -7`.
3. Count how many users have `/bin/bash` as their shell from `/etc/passwd`.

**⚠️ Beginner mistakes.** `rm -rf` in the wrong directory (no undo!); not using `tab` completion; editing live config without a backup (`cp file file.bak` first).

---

## 1.2 Filesystem

**What it is.** Linux has a single hierarchical tree rooted at `/` (FHS — Filesystem Hierarchy Standard). Key directories:

| Path | Purpose |
|------|---------|
| `/` | root of everything |
| `/etc` | system + service **config** files (you'll edit these constantly) |
| `/var` | variable data: **`/var/log`** (logs!), `/var/lib`, spool, caches |
| `/home` | user home directories |
| `/root` | root user's home |
| `/usr` | user programs/libraries (`/usr/bin`, `/usr/local/bin`) |
| `/bin`, `/sbin` | essential binaries / system binaries |
| `/opt` | optional/3rd-party software |
| `/tmp` | temporary files (cleared on reboot) |
| `/proc`, `/sys` | virtual: kernel/process info (e.g. `/proc/cpuinfo`) |
| `/dev` | device files (`/dev/null`, `/dev/sda`) |
| `/mnt`, `/media` | mount points |
| `/boot` | kernel & bootloader |

**Why it matters.** You need to know *where* logs, configs, and data live to operate and troubleshoot anything.

**🎯 Interview questions.** "Where are logs stored?" (`/var/log`) · "Where are config files?" (`/etc`) · "What's `/proc`?" (virtual filesystem exposing kernel/process info) · "Difference between `/bin` and `/usr/bin`?"

**🛠️ Exercise.** Explore `/var/log` — open `syslog`/`messages`, `auth.log` (logins), and find your distro's package manager log.

---

## 1.3 Permissions

**What it is.** Every file has an **owner**, a **group**, and **permission bits** for *user/group/other* (ugo), each with **read (r=4), write (w=2), execute (x=1)**.

```
-rwxr-xr--  1 alice devs  4096 Jun 13 10:00 deploy.sh
│└┬┘└┬┘└┬┘
│ │  │  └ other: r-- (4)
│ │  └─── group: r-x (5)
│ └────── user:  rwx (7)
└──────── type: - file, d dir, l symlink
```
That file is mode **`754`**.

**Changing permissions & ownership:**
```bash
chmod 755 script.sh        # rwxr-xr-x (numeric/octal)
chmod u+x script.sh        # add execute for user (symbolic)
chmod -R 750 /opt/app      # recursive
chown alice:devs file      # change owner:group
chown -R www-data: /var/www # recursive owner
```
**Special bits (interview gold):**
- **setuid (4xxx)** — run as file owner (e.g. `passwd`).
- **setgid (2xxx)** — run as group / new files inherit dir group.
- **sticky bit (1xxx)** — on dirs (e.g. `/tmp`), only owner can delete their files.
- **umask** — default permissions mask for new files (e.g. `022`).

**Why it matters.** Security and "permission denied" debugging are daily. Wrong permissions break services and create vulnerabilities.

**🎯 Interview questions.** "What does `chmod 755` mean?" · "rwx numeric values?" (4/2/1) · "What is the sticky bit?" · "File can't execute — how do you fix it?" (`chmod +x`) · "Difference between `chmod` and `chown`?"

**🛠️ Exercises.**
1. Create `deploy.sh`, make it executable only by owner: `chmod 700 deploy.sh`.
2. Create a shared dir where group members can collaborate but not delete each other's files (setgid + sticky): `chmod 3775 /shared`.

**⚠️ Beginner mistakes.** `chmod 777` "to make it work" — a security red flag interviewers will catch. Always use the *least* permission that works.

---

## 1.4 Users & Groups

**What it is.** Linux is multi-user. Users defined in `/etc/passwd`, groups in `/etc/group`, password hashes in `/etc/shadow`.

```bash
sudo useradd -m -s /bin/bash deploy   # create user with home + bash
sudo passwd deploy                     # set password
sudo usermod -aG docker deploy         # ADD to a group (-aG = append!)
sudo userdel -r deploy                 # delete user + home
sudo groupadd devs                     # create group
groups deploy                          # show user's groups
id deploy                              # uid/gid/groups
su - deploy                            # switch user
sudo -i                                # become root
```
**`sudo`** grants elevated rights, configured in `/etc/sudoers` (edit with `visudo`).

**Why it matters.** Access control, service accounts (apps run as non-root users like `www-data`, `nginx`), and least privilege.

**🎯 Interview questions.** "Difference between `su` and `sudo`?" · "Where are users/passwords stored?" (`/etc/passwd`, `/etc/shadow`) · "Why `-aG` not `-G` in usermod?" (`-G` *replaces* groups; forgetting `-a` removes a user from all other groups — classic gotcha) · "How do you give a user sudo?" (add to `sudo`/`wheel` group).

**🛠️ Exercise.** Create a `deploy` user, add to a `devops` group, give passwordless sudo for a single command via sudoers, and test it.

**⚠️ Beginner mistakes.** Running everything as root; `usermod -G` without `-a`; editing `/etc/sudoers` directly instead of `visudo` (a syntax error can lock you out).

---

## 1.5 SSH (Secure Shell)

**What it is.** Encrypted protocol (port 22) to remotely access and manage servers. Your #1 way into machines.

**Key-based auth (always prefer over passwords):**
```bash
ssh-keygen -t ed25519 -C "you@email"      # generate key pair (~/.ssh/id_ed25519[.pub])
ssh-copy-id user@host                      # install your public key on a server
ssh user@host                              # connect
ssh -i ~/.ssh/mykey.pem ec2-user@1.2.3.4   # specify a key (AWS)
ssh -p 2222 user@host                      # custom port
scp file user@host:/path                   # copy file to remote
scp user@host:/path/file .                 # copy from remote
rsync -avz ./dir/ user@host:/dst/          # efficient sync
```
**`~/.ssh/config`** — save connection profiles:
```
Host prod
    HostName 1.2.3.4
    User ubuntu
    IdentityFile ~/.ssh/prod.pem
    Port 22
```
Then just `ssh prod`.

**How key auth works (interview):** You have a **private key** (never share) and a **public key** (put on servers in `~/.ssh/authorized_keys`). The server challenges you; only your private key can answer. Asymmetric crypto.

**Other power features:** SSH tunneling/port forwarding (`ssh -L 8080:localhost:80 host`), `ProxyJump`/bastion hosts, agent forwarding.

**Why it matters.** Every server interaction, every CI deploy over SSH, every `git push` over SSH.

**🎯 Interview questions.** "Password vs key auth — which and why?" (key: no transmitted secret, harder to brute force) · "Where do public keys go on a server?" (`~/.ssh/authorized_keys`) · "What's a bastion/jump host?" · "How does SSH key auth work?" · "Permission denied (publickey) — how do you debug?" (check key path, file perms `600` on key / `700` on `.ssh`, `ssh -v`).

**🛠️ Exercises.**
1. Generate an ed25519 keypair, set up passwordless SSH to a VM.
2. Create a `~/.ssh/config` entry and connect with the short name.
3. Set up a local port forward to reach a remote DB.

**⚠️ Beginner mistakes.** Committing private keys to git (catastrophic); `chmod 777 ~/.ssh` (SSH refuses keys with loose perms — must be `600`/`700`); allowing root SSH login with password.

**✅ Best practices.** Disable password auth (`PasswordAuthentication no`), disable root login (`PermitRootLogin no`), use a bastion, rotate keys, use `fail2ban`.

---

## 1.6 Process Management

**What it is.** Everything running is a process with a **PID**. You'll monitor, find, and kill them constantly.

```bash
ps aux                  # all processes (snapshot)
ps aux | grep nginx     # find a process
top                     # live process view (q to quit)
htop                    # nicer top (install)
pgrep -f myapp          # get PIDs by name
kill <PID>              # send SIGTERM (graceful)
kill -9 <PID>          # SIGKILL (force — last resort)
kill -HUP <PID>        # reload config (many daemons)
pkill -f myapp          # kill by name
nice / renice           # process priority
nohup cmd &             # run detached, survive logout
jobs / fg / bg          # job control
&                       # run in background
```
**Signals you must know:** `SIGTERM (15)` graceful stop, `SIGKILL (9)` forced (can't be caught — use last), `SIGHUP (1)` reload, `SIGINT (2)` Ctrl-C.

**Resource inspection:**
```bash
lsof -i :8080           # what's using port 8080
ss -tulpn               # listening ports + processes (modern netstat)
netstat -tulpn          # older equivalent
```

**Why it matters.** "Port already in use," runaway memory, hung services, "why is CPU 100%?" — all process work.

**🎯 Interview questions.** "Difference between SIGTERM and SIGKILL?" · "Find what's using port 80?" (`lsof -i :80` / `ss -tulpn`) · "Process is hung — how do you handle it?" (try SIGTERM, then SIGKILL) · "Zombie vs orphan process?" · "What's a daemon?"

**🛠️ Exercises.**
1. Start a long-running process, background it, then bring it foreground.
2. Find and kill a process by name.
3. Find which process owns a given port.

**⚠️ Beginner mistakes.** Jumping straight to `kill -9` (no graceful shutdown → data loss); not checking what owns a port before killing.

---

## 1.7 Systemd

**What it is.** The modern init system & service manager on most Linux distros (PID 1). It starts/stops services, manages dependencies, handles logging (journald), and restarts crashed services.

```bash
systemctl status nginx        # service state
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx        # reload config w/o full restart
systemctl enable nginx        # start on boot
systemctl disable nginx
systemctl is-active nginx
systemctl list-units --type=service   # all services
journalctl -u nginx           # logs for a service
journalctl -u nginx -f        # follow live
journalctl --since "1 hour ago"
journalctl -p err -b          # errors since last boot
```
**Writing a service unit** (`/etc/systemd/system/myapp.service`):
```ini
[Unit]
Description=My App
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/myapp/app.py
WorkingDirectory=/opt/myapp
User=appuser
Restart=on-failure
RestartSec=5
Environment=ENV=production

[Install]
WantedBy=multi-user.target
```
Then: `sudo systemctl daemon-reload && sudo systemctl enable --now myapp`.

**Why it matters.** This is *how* you run apps as reliable background services on a VM (auto-restart, boot persistence, centralized logs). Hugely common task.

**🎯 Interview questions.** "What is systemd?" · "`enable` vs `start`?" (enable = on boot, start = now) · "How do you make a custom app a service?" (unit file + daemon-reload + enable) · "Where do you read a service's logs?" (`journalctl -u`) · "`restart` vs `reload`?"

**🛠️ Exercise.** Write a systemd unit for a simple Python/Node web server, enable it, reboot the VM, confirm it auto-starts, and read its logs via `journalctl`.

**⚠️ Beginner mistakes.** Forgetting `daemon-reload` after editing a unit; not setting `Restart=on-failure`; running the service as root unnecessarily.

---

## 1.8 Bash Scripting

**What it is.** Automating tasks by stringing commands into scripts. The DevOps glue language for backups, deploys, health checks, cron jobs.

**Anatomy:**
```bash
#!/usr/bin/env bash
set -euo pipefail        # fail fast: -e exit on error, -u unset var error, -o pipefail catch pipe errors
IFS=$'\n\t'

NAME="${1:-world}"        # positional arg w/ default
echo "Hello, $NAME"

# Variables & command substitution
TODAY=$(date +%F)
COUNT=$(grep -c ERROR /var/log/app.log)

# Conditionals
if [[ "$COUNT" -gt 100 ]]; then
  echo "Too many errors!"
elif [[ -f /tmp/flag ]]; then
  echo "flag exists"
else
  echo "ok"
fi

# Loops
for f in /var/log/*.log; do
  echo "Processing $f"
done

while read -r line; do
  echo "$line"
done < input.txt

# Functions
backup() {
  local src="$1" dst="$2"
  tar czf "$dst/backup-$TODAY.tar.gz" "$src"
}
backup /etc /backups

# Exit codes
if ! command -v docker >/dev/null; then
  echo "docker not installed" >&2
  exit 1
fi
```
**Test operators:** `-f` file exists, `-d` dir, `-z` empty string, `-n` non-empty, `-eq/-ne/-gt/-lt` numeric, `==`/`!=` string, `&&`/`||` chaining.

**Real DevOps scripts you should be able to write:**
- Disk-usage alert script (email/Slack if `df` > 80%).
- Log rotation/cleanup (delete logs older than N days: `find /var/log -mtime +30 -delete`).
- Service health check + auto-restart.
- DB backup to S3.
- Bulk-user provisioning.

**Why it matters.** Daily glue, cron jobs, CI steps, bootstrap/userdata scripts.

**🎯 Interview questions.** "What does `set -euo pipefail` do?" · "Difference `$@` vs `$*`?" · "How do you check a command succeeded?" (`$?` exit code / `if cmd; then`) · "`[ ]` vs `[[ ]]`?" · "How do you debug a script?" (`bash -x script.sh` / `set -x`).

**🛠️ Exercises.**
1. Write a script that checks disk usage and prints a warning over 80%.
2. Write a backup script that tars `/etc` with a date-stamped filename and keeps only the last 7.
3. Write a script that takes a service name as `$1` and restarts it if it's not active.

**⚠️ Beginner mistakes.** Not quoting variables (`"$var"`) → word-splitting bugs; no `set -e` (errors silently continue); not handling missing arguments; using `bash`-isms in `#!/bin/sh` scripts.

**✅ Best practices.** Always `set -euo pipefail`, quote variables, validate inputs, use functions, log actions, make scripts idempotent, run through `shellcheck`.

---

## 1.9 Log Analysis

**What it is.** Reading and analyzing logs to troubleshoot. Logs live in `/var/log` (or via `journalctl` for systemd services, or stdout for containers).

**Key files:** `/var/log/syslog` or `/var/log/messages` (general), `/var/log/auth.log` (authentication), `/var/log/nginx/{access,error}.log`, `/var/log/dmesg` (kernel).

**The log-analysis toolkit:**
```bash
tail -f /var/log/nginx/error.log               # watch live
grep -i error /var/log/syslog                  # filter
grep -C 3 "OutOfMemory" app.log                # context lines
journalctl -u myapp --since "10 min ago"
# Top 10 URLs by request count:
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head
# Count 5xx errors:
awk '$9 ~ /^5/ {print}' access.log | wc -l
# Requests per hour:
awk '{print $4}' access.log | cut -d: -f2 | sort | uniq -c
```

**Why it matters.** Incident response is mostly log reading. "App is down" → logs tell you why.

**🎯 Interview questions.** "Where would you look first if a web app returns 502?" (app/proxy logs, upstream health) · "How do you find the most frequent error in a log?" (`grep | sort | uniq -c | sort -rn`) · "How do you watch a log in real time?" (`tail -f` / `journalctl -f`).

**🛠️ Exercise.** Given an Nginx access log, find: total requests, top 5 IPs, count of 4xx and 5xx, and busiest hour. (Generate one or download a sample.)

**⚠️ Beginner mistakes.** `cat`-ing huge logs (use `less`/`tail`); not using `grep` context (`-A/-B/-C`); ignoring timestamps/timezones.

---

## 1.10 Package Management

**What it is.** Installing/updating/removing software. Differs by distro family:

**Debian/Ubuntu (`apt` / `dpkg`):**
```bash
sudo apt update                 # refresh package index (always first)
sudo apt upgrade                # upgrade installed packages
sudo apt install nginx          # install
sudo apt remove nginx           # remove (keep config)
sudo apt purge nginx            # remove + config
sudo apt search keyword
dpkg -l                         # list installed
dpkg -L nginx                   # files a package installed
```
**RHEL/CentOS/Amazon Linux/Fedora (`dnf` / `yum` / `rpm`):**
```bash
sudo dnf install nginx
sudo dnf update
sudo dnf remove nginx
rpm -qa                         # list installed
rpm -ql nginx                   # files installed
```
**Others:** `apk` (Alpine — common in containers), `snap`/`flatpak`, language managers (`pip`, `npm`), and `brew` (Mac).

**Why it matters.** Provisioning servers, building Docker images, patching for security.

**🎯 Interview questions.** "apt vs yum/dnf?" (Debian vs RHEL families) · "Difference `apt remove` vs `apt purge`?" · "Why `apt update` before install?" (refresh index) · "How do you see which package owns a file?" (`dpkg -S` / `rpm -qf`).

**🛠️ Exercise.** On Ubuntu, install `nginx`, find which files it placed (`dpkg -L nginx`), then on a RHEL-family box (or Amazon Linux container) do the equivalent with `dnf`/`rpm`.

**⚠️ Beginner mistakes.** Forgetting `apt update`; mixing `apt` and `snap` versions; installing random software with `curl | bash` without reading it.

---

## 1.11 Monitoring Linux Systems

**What it is.** Watching system health: CPU, memory, disk, network, processes. First line of defense before full observability stacks ([09-monitoring-observability.md](./09-monitoring-observability.md)).

**The toolkit:**
```bash
top / htop          # CPU, memory, processes, load
free -h             # memory
df -h               # disk space (full disk = #1 outage cause)
du -sh /var/* | sort -h   # find what's eating disk
iostat              # disk I/O (sysstat package)
vmstat 1            # virtual memory / system stats every 1s
ss -tulpn           # network sockets/ports
iftop / nload       # network bandwidth
uptime              # load average (1/5/15 min)
sar                 # historical stats (sysstat)
dmesg | tail        # kernel messages (OOM kills, hardware)
```
**Understanding load average:** three numbers = avg runnable processes over 1/5/15 min. Rule of thumb: compare to CPU core count. Load 4.0 on a 4-core box ≈ fully utilized; 8.0 = overloaded.

**Why it matters.** Catch problems before users do; right-size instances; cost control; incident triage.

**🎯 Interview questions.** "Server is slow — how do you investigate?" (`top` for CPU/mem, `df` for disk, `iostat` for I/O, `ss` for connections, check logs) · "What is load average?" · "How do you find what's filling up disk?" (`du -sh /* | sort -h`) · "What's an OOM killer?" (kernel kills processes when out of memory — check `dmesg`).

**🛠️ Exercise.** Simulate load (`stress-ng` or `yes > /dev/null &`), watch it in `htop`, then identify and kill it. Fill a disk in `/tmp` with `fallocate`, find it with `du`, clean it up.

**⚠️ Beginner mistakes.** Only looking at CPU and ignoring disk/memory; not knowing baseline "normal" for the system; no historical data (install `sar`/Prometheus).

---

## Daily tasks of a DevOps engineer (Linux-centric)
- SSH into servers to investigate alerts.
- Read logs (`journalctl`, `tail -f`, `grep`) during incidents.
- Write/maintain Bash scripts for automation and cron jobs.
- Manage services with `systemctl`.
- Check disk/memory/CPU and clean up or scale.
- Manage users, permissions, and SSH access.
- Patch and update packages.
- Configure services (Nginx, etc.) by editing files in `/etc`.

---

## Module 1 capstone exercise
On a fresh Ubuntu VM, **without a GUI**:
1. Create a `deploy` user with sudo and SSH key access; disable password SSH.
2. Install Nginx, serve a custom page.
3. Write a systemd service for a small Python app on port 8000.
4. Write a Bash health-check script that restarts the app if it's down and logs the action; schedule it with `cron` (`crontab -e`).
5. Write a log-analysis one-liner for Nginx's top 5 requested paths.
6. Set up a disk-usage alert script.

Do this from memory by the end and you're genuinely Linux-job-ready.

## Module 1 checklist
- [ ] Navigate, find, and manipulate files confidently.
- [ ] Read & set permissions/ownership; explain octal modes.
- [ ] Manage users, groups, sudo, SSH keys.
- [ ] Find, inspect, and kill processes; know the signals.
- [ ] Create and manage systemd services + read journald logs.
- [ ] Write a robust Bash script with `set -euo pipefail`.
- [ ] Analyze logs with grep/awk/sort/uniq.
- [ ] Use apt and dnf; explain the difference.
- [ ] Diagnose a slow/full server with the monitoring toolkit.

Next → [02-networking.md](./02-networking.md)
