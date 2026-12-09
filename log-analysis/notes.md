# Log Analysis Notes

My notes on Linux log files: what each one records, where it lives and how to read it. The hands-on part is in [README.md](README.md).

## What is a log

- A **log** is a digital record that captures what happened and at what time.
- Almost any activity on a system has a log.
- Historical logs are stored in files called **log files**, and on Linux most of them live in `/var/log/`.
- A log file can be displayed with a command like `sudo cat /var/log/<file>`. Some logs are binary and need their own command (see below).

## Quick overview

| # | Log | Records | Format | How to read it |
|---|-----|---------|--------|----------------|
| 1 | `boot.log` | Startup and shutdown messages shown on the console during boot | Text | `sudo cat` |
| 2 | `dnf.log` | History of packages installed with DNF | Text | `sudo cat` |
| 3 | `wtmp` / `wtmpdb` | All user logins and logouts, reboots, shutdowns | Binary / SQLite DB | `last` |
| 4 | `btmp` | Failed login attempts | Binary | `sudo lastb` |
| 5 | `utmp` | Users logged in right now, system startups | Binary | `who` |
| 6 | `auth.log` | SSH, sudo, login success or failure | Text | `tail -f`, `cat` |
| 7 | `syslog` | General system events | Text | `cat`, `tail -f` |
| 8 | `apt/history.log`, `apt/term.log` | Package operations done with `apt` | Text | `cat` |
| 9 | `dmesg` | Kernel messages, hardware issues | Command output | `dmesg` |
| 10 | `kern.log` | Kernel log file | Text | `cat` |
| 11 | journal | Logs of systemd, services, kernel and boot | Binary | `journalctl` |

## 1. boot.log

- Records the **startup and shutdown messages** that appeared on the console during the Linux boot sequence.
- `boot.log.1`, `boot.log.2` are **rotated copies** of the current log file.
- When a new boot happens, the old `boot.log` is renamed to `boot.log.1`, and `boot.log.1` is renamed to `boot.log.2`.
- This is how it works on **Fedora**. Check whether it exists on Ubuntu with `ls /var/log/boot.log*`.

## 2. dnf.log

- It allows me to view the **history of the packages** that were already installed on the server.
- **DNF** is the modified (newer) version of **YUM** ("Dandified YUM").
- Used on **Fedora**. Ubuntu does not have `dnf.log`, it has the `apt` directory instead (see 8).

## 3. wtmp

- A **binary log file** that records all user logins and logouts, and also system reboots and shutdowns.
- `cat /var/log/wtmp` gives unreadable (binary) output.
- To read it, use the `last` command with the `-f` flag. In `last`, **`-f` means "file"**: read the log from this file path instead of the default one.

```bash
last -f /var/log/wtmp
```

This converts the binary data into human-readable characters.

### Replacement of wtmp with wtmpdb (Y2038)

- `wtmpdb` is the new standard backend for tracking login history in Ubuntu 24.10 and newer.
- Why: `wtmpdb` uses an **SQLite database with 64-bit timestamps**, whereas `wtmp` is a flat binary file limited to **32-bit timestamps** (the Year 2038 problem).
- On newer Ubuntu versions, `last -f /var/log/wtmp` does not work. Install `wtmpdb` and read the data from the SQLite database:

```bash
sudo apt install wtmpdb
```

(My notes say this also installs the `last` command.)

| Ubuntu version | wtmpdb status |
|----------------|---------------|
| 24.04.1 LTS | Safe and active, uses `wtmp` by default. `wtmpdb` can be installed with `sudo apt install wtmpdb` |
| 24.10 | Introduced `wtmpdb`, but is now end of life |
| 26.04.1 LTS | Current, includes `wtmpdb` by default |

## 4. btmp

- A **binary** data file that stores logs of **bad or failed login attempts**.
- Reading it needs `sudo` privileges. The command `lastb` displays a log of failed login attempts:

```bash
sudo lastb
```

- It reads data from `/var/log/btmp`.
- My handwritten note also mentions `last -b`. The dedicated command is `lastb`, which works like `last -f /var/log/btmp`.

## 5. utmp

- Tracks **currently logged-in users** and system startups.
- It is a binary file too, so it is read with a command such as `who`.

## 6. auth.log

- The **authorization log file**: login attempts, used for troubleshooting.
- Records SSH, `sudo` and login success or failure.
- Security and authentication specific, useful for **auditing access and detecting brute force**.

Watching it live:

```bash
sudo tail -f /var/log/auth.log
```

- `tail` is the command, and the `-f` flag is **follow mode**: it keeps the command running and prints new lines as they are written. This helps in **real-time monitoring**.

### `-f` means different things in different commands

The same flag letter has a different meaning depending on the command:

| Command | `-f` stands for | What it does |
|---------|-----------------|--------------|
| `tail -f /var/log/auth.log` | **follow** | Keeps running and shows new lines as they are added |
| `last -f /var/log/wtmp` | **file** | Reads the login history from the given file path |
| `journalctl -u ssh -f` | **follow** | Keeps running and shows new journal entries live |

## 7. syslog

- For **system events**: general system events and service start/stop.
- Used for troubleshooting related to hardware, system monitoring, security auditing, and operational data from sensors, network devices and applications.
- Covers broad system and application activity, useful for **troubleshooting system stability and service issues**.

| | auth.log | syslog |
|---|----------|--------|
| Covers | SSH, sudo, login success or failure | General system events, service start/stop |
| Focus | Security and authentication specific | Broad system and application activity |
| Used for | Auditing access, detecting brute force | Troubleshooting system stability and service issues |

## 8. apt directory

- We do not have `dnf.log` in Ubuntu as in Fedora, but we do have the **`apt` directory**: the log directory of **APT (Advanced Package Tool)**, the package manager of Debian/Ubuntu systems.
- It records all package operations performed by the `apt` tools on the system.
- It contains **`history.log`** and **`term.log`**. Together they give a summary of `apt` package use.

| | history.log | term.log |
|---|-------------|----------|
| What it holds | Audit trail of package operations | Full terminal output of `apt` commands |
| Format | Structured text | Unstructured text |
| Size | Small | Much larger |

## 9. dmesg

- The **kernel log** (kernel messages).
- Used for **troubleshooting hardware related issues**.

```bash
dmesg
```

## 10. kern.log

- The kernel log file, kept as a text file in `/var/log/`.
- My notes for this one were incomplete, so it will be filled in during the lab.
- Difference from `dmesg`: `dmesg` prints the kernel messages held in memory since boot, while `kern.log` keeps kernel messages in a file.

## 11. journalctl

- `journalctl` reads the **systemd journal**, which collects logs from systemd, services, the kernel and boot in one place.
- The journal is stored in **binary** format, so `cat` does not work. `journalctl` is the command to read it.
- Location: `/var/log/journal/` if it is persistent, otherwise `/run/log/journal/` (lost on reboot).
- Reading it needs root, or membership of the `adm` or `systemd-journal` group. On Ubuntu the first user is in `adm`, so `sudo` was not needed.
- On Ubuntu the journal and the text logs (`auth.log`, `syslog`) exist side by side, so the same SSH events can be seen in both.
- `systemctl` controls services and `journalctl` reads their logs.

Common commands:

```bash
journalctl                          # the whole journal, oldest first
journalctl -u ssh                   # logs of one service (the SSH server)
journalctl -u ssh -n 20             # only the last 20 lines
journalctl -u ssh -f                # follow live, like tail -f
journalctl -u ssh --since "1 hour ago"
journalctl -p err                   # only errors and worse
journalctl -b                       # only the current boot
journalctl -b -1                    # the previous boot
journalctl -k                       # kernel messages, like dmesg
```

## To verify on my VM

Some parts of my handwritten notes need to be confirmed with the real system during the lab:

```bash
ls /var/log/boot.log*               # does boot.log exist on Ubuntu 26.04?
which last lastb                    # which package provides last and lastb
ls /var/log | grep -i wtmp          # is wtmp still there?
ls /var/lib/wtmpdb/                 # where does the wtmpdb database live?
wtmpdb last | head                  # read login history from wtmpdb
sudo lastb | head                   # failed logins from btmp
who                                 # utmp: who is logged in now
ls /var/log/apt/                    # history.log and term.log
journalctl --disk-usage             # size of the journal
```

My note about `last -f /var/log/wtmp.db` is unclear to me. I believe the database is kept in `/var/lib/wtmpdb/`, and that the `wtmpdb last` command reads it, so I will confirm the exact path and command with the commands above.
