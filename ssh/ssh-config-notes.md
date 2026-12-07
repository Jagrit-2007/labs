# SSH Configuration Notes

SSH has two sides, and each side has its own configuration file.

| Side | Program | Config file | Where it lives |
|------|---------|-------------|----------------|
| Client (the machine I connect **from**) | `ssh` | `/etc/ssh/ssh_config` | My local machine |
| Server (the machine I connect **to**) | `sshd` | `/etc/ssh/sshd_config` | The VM |

Easy to mix up: **`ssh_config`** is for the client, **`sshd_config`** is for the server (the `d` stands for daemon, a background service).

## Viewing the files

```bash
cat /etc/ssh/ssh_config          # client config (run on local machine)
cat /etc/ssh/sshd_config         # server config (run on the VM)
```

## Client side

### System-wide: `/etc/ssh/ssh_config`

Defaults for every user on the machine.

### Per-user: `~/.ssh/config`

My own settings for the current user, which take priority over the system-wide file.

### Common client options

| Option | Meaning |
|--------|---------|
| `Host` | A nickname for a connection |
| `HostName` | The real IP or domain |
| `User` | Username to log in with |
| `Port` | Port to connect to |
| `IdentityFile` | Which private key to use |

## Server side

### Main file: `/etc/ssh/sshd_config`

Controls how the SSH server behaves. Needs `sudo` to edit:

```bash
sudo nano /etc/ssh/sshd_config
```

### Common server options

| Option | What it does | Example |
|--------|--------------|---------|
| `Port` | Port the SSH server listens on (default 22) | `Port 2222` |
| `PasswordAuthentication` | Allow or block password login | `PasswordAuthentication no` |
| `PubkeyAuthentication` | Allow or block key-based login | `PubkeyAuthentication yes` |
| `PermitRootLogin` | Allow or block direct root login | `PermitRootLogin no` |
| `AllowUsers` | Only these users can log in | `AllowUsers server` |

Lines starting with `#` are comments. The default values are shown commented out (for example `#Port 22`). To change a setting, remove the `#` and set the new value.

## Applying changes on the server

1. Check the file for mistakes **before** restarting:

```bash
sudo sshd -t
```

No output means no errors.

2. Restart the SSH service:

```bash
sudo systemctl restart ssh
```

If the port number is changed, connect using the `-p` option followed by the new port:

```bash
ssh -p 2222 server@10.47.229.213
```

The `-p` option can be placed **before or after** `server@IP`, both work:

```bash
ssh -p 2222 server@10.47.229.213
ssh server@10.47.229.213 -p 2222
```

By convention it is written before the `user@host` part, and options should come before the host, so `ssh -p 2222 server@IP` is the safer habit.

## Safety tips

- Take a **VM snapshot** before changing SSH settings.
- Keep one working SSH session **open** while testing in a second terminal, so a mistake does not lock me out.
- Before setting `PasswordAuthentication no`, make sure key-based login already works.
- Always run `sudo sshd -t` before restarting.

## Summary

- Client config: `/etc/ssh/ssh_config` (system) and `~/.ssh/config` (per user)
- Server config: `/etc/ssh/sshd_config`
- Port number, password login, root login and more can be controlled in `sshd_config`
- Test with `sudo sshd -t`, apply with `sudo systemctl restart ssh`
