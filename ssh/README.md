# SSH Lab

Hands-on practice connecting to a remote Linux server over SSH, using two authentication methods:

1. Password authentication via the VM's IP address
2. Key-based authentication (ed25519)

> **Educational use only:** This lab is for learning. Steps such as disabling password login or changing SSH settings can lock you out of a machine, so take a VM snapshot before trying them. For real or production servers, follow your organisation's security policy and proper hardening guidance.

> **Disclaimer:** Run these labs only in your own environment (your own machine and your own VMs). Do not connect to systems you do not own or have permission to test. IPs, usernames and network settings here are specific to my setup and will differ on yours.

## Environment

| Item | Details |
|------|---------|
| Host | Ubuntu Linux |
| Hypervisor | VirtualBox |
| VM | Ubuntu Server (OpenSSH server installed) |
| VM username | `server` |
| VM network | Bridged Adapter (host WiFi interface) |
| VM IP | `10.47.229.213` |

## Setup

1. Created a VM in VirtualBox from the Ubuntu Server ISO and selected **Install OpenSSH server** during installation.
2. Set Adapter 1 to **Bridged Adapter** (selecting the host WiFi interface) so the VM gets its own IP on the same network as the host.
3. Checked that the OpenSSH server is installed and running (inside the VM):

```bash
systemctl status ssh
```

If it is not installed or not active, install and enable it:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

4. Found the VM's IP from inside the VM:

```bash
hostname -I
```

## Method 1: Password authentication via IP

```bash
ssh server@10.47.229.213
```

Steps:
1. Accept the host fingerprint (`yes`) on first connection.
2. Enter the VM user's password.

To disconnect from the server and return to the local machine, use either:

```bash
exit
```

or

```bash
logout
```

(`Ctrl+D` works too.)

Result:

```text
$ ssh server@10.47.229.213
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec  6 08:56:21 PM UTC 2026

  System load:             0.11
  Usage of /:              14.2% of 24.44GB
  Memory usage:            15%
  Swap usage:              0%
  Processes:               106
  Users logged in:         1
  IPv4 address for enp0s3: 10.47.229.213
  IPv6 address for enp0s3: <redacted>

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.
```

> **Note:** The IPv6 address is hidden (`<redacted>`) in all outputs and screenshots, because it is a public address that can reveal location and hardware (MAC) details.

## Method 2: Key-based authentication

All commands in this method are run on my **local machine** (the host), not on the VM.

**Step 1: Generate a key pair on the local machine**

```bash
ssh-keygen -t ed25519
```

- `ssh-keygen` is the tool that generates SSH key pairs.
- `-t` sets the **type** of key to create (e.g. `rsa`, `ecdsa`, `ed25519`).
- `ed25519` is a modern algorithm based on elliptic curves. It gives strong security with short keys, is fast, and is the recommended default today. (RSA is older and needs much longer keys, 3072+ bits, for similar security.)

Files created:

- Private key: `~/.ssh/id_ed25519` (stays on my local machine, never shared or committed)
- Public key: `~/.ssh/id_ed25519.pub` (this is the one that gets copied to the server)

**Step 2: Copy the public key from the local machine to the VM**

```bash
ssh-copy-id server@10.47.229.213
```

I ran this command on my own (local) system. It sends my local public key to the VM, where it is saved in the VM's `~/.ssh/authorized_keys`. In `server@10.47.229.213`, `server` is the username on the VM and `10.47.229.213` is the VM's IP address. It asks for the VM user's password **one time**.

```text
Local machine (public key)  --ssh-copy-id-->  VM (~/.ssh/authorized_keys)
```

**Step 3: Log in again**

```bash
ssh server@10.47.229.213
```

This time it does not ask for a password, because the VM recognises my key.

**Step 4: Verify the key matches**

Show my public key on the local machine:

```bash
cat ~/.ssh/id_ed25519.pub
```

Show the keys stored on the server:

```bash
ssh server@10.47.229.213 'cat ~/.ssh/authorized_keys'
```

The `ssh-ed25519 AAAA...` line from the local machine should be identical to one of the lines in the server's `authorized_keys`.

Result:

```text
$ ssh-copy-id server@10.47.229.213
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: ssh-add -L
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
server@10.47.229.213's password:

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'server@10.47.229.213'"
and check to make sure that only the key(s) you wanted were added.
```

Login after copying the key (no password prompt):

```text
$ ssh server@10.47.229.213
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec  6 09:38:08 PM UTC 2026

  System load:             0.0
  Usage of /:              14.3% of 24.44GB
  Memory usage:            15%
  Swap usage:              0%
  Processes:               104
  Users logged in:         1
  IPv4 address for enp0s3: 10.47.229.213
  IPv6 address for enp0s3: <redacted>

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Last login: Sun Dec  6 20:56:21 2026 from 10.47.229.241
```

## How SSH keys work

Two different kinds of keys are involved, and they do two different jobs.

| | My key pair | Server host key |
|---|---|---|
| Purpose | Proves **who I am** (the user) | Proves **which server** I am talking to |
| Created by | Me, with `ssh-keygen` on my local machine | OpenSSH on the VM, automatically when it was installed |
| Private part | `~/.ssh/id_ed25519` (local machine) | `/etc/ssh/ssh_host_ed25519_key` (VM) |
| Public part | `~/.ssh/id_ed25519.pub` (local machine) | `/etc/ssh/ssh_host_ed25519_key.pub` (VM) |
| Public part is stored in | VM: `~/.ssh/authorized_keys` (added by `ssh-copy-id`) | Local machine: `~/.ssh/known_hosts` (saved after I answer `yes` on first connection) |

```text
Local ~/.ssh/id_ed25519.pub  ------------------>  VM ~/.ssh/authorized_keys
VM /etc/ssh/ssh_host_*.pub   ------------------>  Local ~/.ssh/known_hosts
```

In short: `authorized_keys` holds my public key on the server, and `known_hosts` holds the server's host key on my machine.

### Which keys stay fixed and which can be recreated

- **Host keys in `/etc/ssh/`** belong to a machine that runs an SSH server (the VM, or my own machine if `openssh-server` is installed). They are created once and are not meant to be changed. If they are replaced, every client that saved the old one in `known_hosts` gets the `REMOTE HOST IDENTIFICATION HAS CHANGED` warning.
- **My own key pair from `ssh-keygen`** can be deleted and created again at any time. After creating a new one, its public key has to be added to the server again with `ssh-copy-id`, and the old public key can be removed from the server's `authorized_keys`.

### What happens when the VM's IP changes

- The keys stay the same. SSH does not generate anything new.
- `known_hosts` stores entries per IP address. On the new IP, SSH asks once to trust the server (`yes`) and saves the **same host key** under the new IP.
- No password is needed, because the VM's `authorized_keys` already contains my public key (it is tied to the user account, not the IP), and the matching private key is saved on my local machine.
- `ssh-copy-id` does not need to be run again. It is only needed again if the VM is reinstalled or `authorized_keys` is deleted.
- If SSH shows `REMOTE HOST IDENTIFICATION HAS CHANGED`, the host key stored for that IP no longer matches (for example the VM was reinstalled, or the IP now belongs to another device). The old entry can be removed with `ssh-keygen -R <ip>`.

### Verifying the host key

On the VM, show the server's host public key:

```bash
cat /etc/ssh/ssh_host_ed25519_key.pub
```

On my local machine, the same key is stored in `~/.ssh/known_hosts`. The entry can be found by IP, and fingerprints can be compared:

```bash
ssh-keygen -l -F <vm-ip>
```

The key part (`AAAA...`) of the VM's `ssh_host_ed25519_key.pub` matches the ed25519 entry in `known_hosts`. Compare keys of the same type only (ed25519 with ed25519). On Ubuntu the host names in `known_hosts` are hashed (`|1|...`), so lines do not start with the IP.

## SSH config shortcut (`~/.ssh/config`)

The client-side file `~/.ssh/config` lets me give a server a nickname, so I do not have to type the user, IP address and port every time. It exists only on my local machine, and nothing changes on the server.

Create the file on the local machine:

```bash
nano ~/.ssh/config
```

```text
Host myvm
    HostName <vm-ip>
    User server
    Port 22
```

| Line | Meaning |
|------|---------|
| `Host myvm` | The nickname I type after `ssh` |
| `HostName` | The real IP address (or domain) of the VM |
| `User` | The username on the VM |
| `Port` | The port to connect to (22 is the default) |

SSH only trusts the file if it is not writable by others, so set the permissions:

```bash
chmod 600 ~/.ssh/config
```

Now this:

```bash
ssh server@<vm-ip> -p 22
```

becomes:

```bash
ssh myvm
```

To confirm SSH read the config file, run `ssh -v myvm` and look for `Applying options for myvm` in the output.

Why it is useful:

- If the VM's IP changes, only the `HostName` line has to be updated.
- It also works with other commands, such as `scp file.txt myvm:/tmp/`.
- Each server can have its own `Host` block with its own IP, user and port.
- The login method does not change: with my public key in the server's `authorized_keys`, no password is asked.

## Troubleshooting: NAT vs Bridged

The way I connect depends on the VirtualBox network mode.

| | NAT | Bridged |
|---|---|---|
| VM IP | `10.0.2.15` (private network created by VirtualBox) | `10.47.229.213` (same network as the host, from the WiFi router) |
| Host can reach VM IP directly | No | Yes |
| SSH command | `ssh server@localhost -p 2222` (needs a port forwarding rule: Host 2222 -> Guest 22) | `ssh server@10.47.229.213` (default port 22) |

- `ssh server@10.0.2.15` hangs in NAT mode, because the host has no route to VirtualBox's private network.
- `-p 2222` gives `Connection refused` in Bridged mode, because the forwarding rule only exists for NAT and sshd listens on port 22.

## What I learned

- NAT vs Bridged networking, and why the VM has a different IP than the host.
- Port forwarding: host port 2222 is the entry point, guest port 22 is where sshd listens.
- Why `localhost -p 2222` works in NAT mode but the VM's `10.0.2.15` does not.
- Public/private key authentication and what `ssh-copy-id` does.
- The difference between my key (stored in the server's `authorized_keys`) and the server's host key (stored in my `known_hosts`).
- Why a new IP only asks to trust the server again, but does not need a password or a new key.
- Key-based login is stronger than passwords: the private key never leaves my machine and no secret is sent over the network when logging in, so there is nothing to guess or brute-force like a password.

## Security notes

- **IPv6 addresses are hidden** in all outputs and screenshots. A public IPv6 address is reachable from the internet, hints at the ISP and location, and can contain the machine's MAC address.
- Only private (LAN) IPv4 addresses are shown. Public IPs are never included.
- Private keys (`id_ed25519`) are never committed to this repo. Only the public key (`.pub`) may be shown.
- Passwords and passphrases are never included in outputs, screenshots or logs.
- MAC addresses, real hostnames and any other identifying details are removed or blurred from screenshots.
