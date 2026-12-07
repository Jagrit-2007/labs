# SCP Lab

Hands-on practice copying files between my local machine and a remote Linux server (a VirtualBox VM) using `scp` (Secure Copy), which runs over SSH.

This lab continues the [SSH Lab](../ssh-lab/README.md) and reuses its setup: the same VM, key-based login and the `~/.ssh/config` nickname.

> **Educational use only:** This lab is for learning. Run it only in your own environment (your own machine and your own VMs). Do not copy files to or from systems you do not own or have permission to use.

> **Disclaimer:** IPs, usernames, file names and paths here are specific to my setup and will differ on yours.

## Environment

| Item | Details |
|------|---------|
| Host (local machine) | Ubuntu Linux |
| Hypervisor | VirtualBox |
| VM | Ubuntu Server (OpenSSH server installed) |
| VM username | `server` |
| VM network | Bridged Adapter (host WiFi interface) |
| SSH nickname | `myvm` (from `~/.ssh/config`) |
| Working folder (local) | `~/Desktop/Folder1` |
| Remote folder used | `/tmp/` on the VM |

## Prerequisites

Before starting, the SSH lab should already be working:

1. The OpenSSH server is running on the VM.
2. My public key is in the VM's `~/.ssh/authorized_keys` (so no password is asked).
3. `~/.ssh/config` on the local machine has this block:

```text
Host myvm
    HostName <vm-ip>
    User server
    Port 22
```

Quick check from the local machine:

```bash
ssh myvm
```

## What is SCP

`scp` copies files between two machines over an SSH connection. It uses the same login, the same keys and the same port as `ssh`, so no extra server software is needed. Everything is encrypted in transit. In newer OpenSSH versions (9.0 and later), `scp` transfers the files using the SFTP protocol internally, while the command stays the same.

Syntax:

```text
scp <source> <destination>
```

- A path **without** `host:` in front is on the machine where I run the command (local).
- A path that starts with `myvm:` is on the VM (remote).
- Only one side of a copy is remote. The command is always run from the local machine.

```text
scp  tests.txt   myvm:/tmp/
     └─ source   └─ destination (on the VM)
     (local)
```

## Step 1: Upload (push: local -> VM)

All commands in this lab are run in the **local terminal**, inside `~/Desktop/Folder1`.

Create a test file:

```bash
echo "sending a file to server via ssh using SCP tool which stands for Secure Copy , it uses SFTP SSH File Transfer Protocol" > tests.txt
```

Send it to the VM:

```bash
scp tests.txt myvm:/tmp/
```

Result:

```text
tests.txt                                  100%  119   390.5KB/s   00:00
```

`100%` and `119` mean the whole file (119 bytes) arrived. No password was asked because the key is already installed.

## Step 2: Verify on the VM

From the local terminal:

```bash
ssh myvm 'ls /tmp'
```

```text
snap-private-tmp
systemd-private-...
test.txt
test1.txt
test2.txt
tests.txt
```

Or look inside the VM console itself:

```bash
cat /tmp/tests.txt
```

```text
sending a file to server via ssh using SCP tool which stands for Secure Copy , it uses SFTP SSH File Transfer Protocol
```

The file and its content are on the VM, so the upload worked.

### Why `/tmp/`?

- Every user can write to `/tmp/`, so there are no `Permission denied` errors (unlike `/etc` or `/var`).
- It is a temporary folder, so test files do not clutter my home folder.
- It already exists, so nothing has to be created first.

To send a file to the VM user's home folder instead:

```bash
scp tests.txt myvm:~/
scp tests.txt myvm:        # nothing after the colon = home folder
```

| Destination | When to use |
|-------------|-------------|
| `/tmp/` | Tests, files needed only for a short time |
| `~/` (home) | Files I want to keep |

The destination can be any folder, as long as the VM user has write permission there.

## Step 3: Download (pull: VM -> local)

Download is the same command with source and destination swapped. It is still run on the **local** machine.

```bash
scp myvm:/tmp/tests.txt back.txt
```

```text
tests.txt                                  100%  119   133.0KB/s   00:00
```

```text
scp  myvm:/tmp/tests.txt   back.txt
     └─ source (on VM)     └─ destination (current local folder, new name)
```

Verify that the file arrived in the local folder:

```bash
find . -name "back.txt"
```

```text
./back.txt
```

To compare the content with the original:

```bash
diff tests.txt back.txt
```

No output means the two files are identical.

Keeping the same name instead of renaming:

```bash
scp myvm:/tmp/tests.txt ./
```

## Why I run scp from the local machine

Both directions are run from the local machine:

- **Upload (push):** local -> VM
- **Download (pull):** VM -> local

A file could also be sent to the local machine by running `scp` **inside the VM**, but this needs an SSH server on the local machine too.

An SSH connection always goes from the client to the server, and the machine being connected to must run an SSH server (`sshd`):

```text
machine running scp (client)  ---connect--->  other machine (needs sshd)
```

| Action | Command runs on | Connects to | SSH server needed on |
|--------|-----------------|-------------|----------------------|
| Upload (push): local -> VM | Local | VM | VM (already installed) |
| Download (pull): VM -> local | Local | VM | VM (already installed) |
| Run `scp` inside the VM to send to local | VM | Local | Local machine (not installed) |

- **Push and pull from local (used here):** The connection always goes from the local machine to the VM, where `sshd` is already running, so nothing extra has to be installed. It also uses the `myvm` nickname, my key and the saved `known_hosts` entry.
- **Running `scp` inside the VM (not used):** The VM would be the client and connect to my local machine. For that, the local machine needs `openssh-server`, the VM needs my local IP, and the VM would ask for my local user's password, because the VM has none of my keys.

Installing an SSH server on the local machine also opens port 22 to every device on the same WiFi, which is risky on a hotspot or public network.

That is why running `scp` from the local machine is the more convenient and safer way: only the VM needs to run an SSH server.

## Copying a whole folder

To copy a whole folder, just add the `-r` flag.

```bash
scp -r demo myvm:/tmp/          # upload (push)
scp -r myvm:/tmp/demo ./        # download (pull)
```

## Mistakes I made

**1. Typo in the file name**

```text
scp: stat local "text.txt": No such file or directory
```

The file was `test.txt`, but I typed `text.txt`.

**2. Tried to send a file from the VM to my local machine**

I ran `scp` inside the VM, and it failed:

```text
ssh: Could not resolve hostname myvm: Temporary failure in name resolution
scp: Connection closed
```

`myvm` exists only in my local machine's `~/.ssh/config`, and sending a file from the VM to the local machine would also need an SSH server on the local machine. That is how I learned to run `scp` from the local machine and pull the file from the VM instead (see the section above).

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `ssh myvm` / `scp` hangs or times out | VM got a new IP (WiFi change, laptop sleep, lost DHCP lease) | In the VM run `hostname -I`, then update `HostName` in `~/.ssh/config`. If the IP is already correct, restart the VM so it gets a fresh DHCP lease |
| Prompt `Are you sure you want to continue connecting` after an IP change | `known_hosts` has no entry for the new IP yet | Type the full word `yes`. It is asked once per IP and no password is needed |
| `Could not resolve hostname myvm` | Command run on the wrong machine, or no `Host myvm` block | Run it on the local machine, and check `~/.ssh/config` |

## What I learned

- `scp` is "copy over SSH". It uses the same authentication, keys and config as `ssh`.
- The syntax is always `scp <source> <destination>`, and the part starting with `myvm:` is the remote side.
- Upload (push) and download (pull) use the same command with source and destination swapped, and both are run from the local machine.
- The `~/.ssh/config` nickname works only on the machine that has the file, so it does not work inside the VM.
- An SSH connection goes from client to server, so the machine being connected to must run `sshd`.
- I cannot send a file from the VM to my local machine unless the local machine also runs an SSH server.
- Running `scp` from the local machine is more convenient: only the VM needs `sshd` (already installed), and nothing extra has to be set up or exposed.
- `-r` copies a whole folder.
- `/tmp/` is a safe place for test files because every user can write there.
- A changed VM IP only needs the `HostName` update in the config, with no new keys.
- `100%` and the byte count in the `scp` output, plus `ls`, `cat`, `find` or `diff`, confirm that a transfer worked.
- In newer OpenSSH versions (9.0 and later), `scp` uses the SFTP protocol internally instead of the old SCP/RCP protocol.
