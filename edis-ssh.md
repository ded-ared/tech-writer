> **About this sample**
> 
> This proposed rewrite demonstrates my approach to structure, clarity, and troubleshooting. I have not tested the procedure on an EDIS Global VPS. Before publication, I would validate the steps in a test environment and confirm product-specific details with the team.
> 
> The main changes are a numbered connection flow, explicit expected outcomes, and separate sections for host-key verification and troubleshooting. The intro **What is a Secure Shell (SSH)** is not included.
> 
> [Original article](https://docs.edisglobal.com/getting-started/linux-secure-shell-ssh#how-to-use-ssh-to-connect-to-your-remote-vps)

# Connect to your remote VPS via SSH

Follow this guide to connect to your remote VPS via SSH using a username and password. You can connect from Windows, macOS, or Linux.

<details><summary><h2>:page_facing_up: How an SSH session works (diagram)</h2></summary>
    
```mermaid
sequenceDiagram
    participant PC as Your computer
    participant VPS as Your remote VPS
    PC->>VPS: Connect via SSH
    VPS-->>PC: Present host key
    Note over PC: Verify the fingerprint via VNC
    PC->>VPS: Sign in over encrypted SSH
    VPS-->>PC: Open a shell
    PC->>VPS: Run hostname
    VPS-->>PC: Return the server name
    PC->>VPS: Run exit
    Note over VPS: The VPS keeps running
```

</details>

## Before you begin

Make sure your VPS is running and accepts SSH connections.

You’ll need an SSH client on your local computer and your VPS address, username, and password.

Check your [welcome email](https://docs.edisglobal.com/getting-started/check-your-inbox) for your initial login details.

## 1. Start the connection

On your local computer, open **PowerShell** on Windows or a terminal on macOS or Linux, and run the following command.

In every example, replace `root` with your VPS username and `remote-host` with your VPS’s public IPv4 address (for example, `192.0.2.10`).

```bash
ssh root@remote-host
```

If using a custom SSH port, run the following command instead. Replace `2222` with your port.

```bash
ssh -p 2222 root@remote-host
```

## 2. Verify the server identity

On your first connection, SSH asks you to confirm the server’s identity:

```text
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Leave the prompt open and [verify the fingerprint through VNC](#verify-the-ssh-host-key). If the key type and fingerprint match, return to your terminal, type `yes`, and press **Enter**. SSH saves the server’s host key for future connections.

If SSH asks for your password without displaying a host-key confirmation prompt, continue to [step 3](#3-sign-in).

> **⚠️ Warning**
> 
> If SSH reports **REMOTE HOST IDENTIFICATION HAS CHANGED**, stop and [check why the key changed](#remote-host-identification-has-changed).

## 3. Sign in

Type your VPS password and press **Enter**. No characters appear as you type.

```text
root@remote-host's password:
```

A prompt such as `root@vps:~#` means you’re connected. Commands now run on the VPS. To display the server’s name, run `hostname`.

## 4. Disconnect

When you’re finished, type `exit` and press **Enter**. Your local prompt returns and the VPS keeps running.

## Verify the SSH host key

Use this procedure to verify the server’s identity when connecting for the first time or when SSH warns that its host key has changed.

1. Open the [VNC console](https://docs.edisglobal.com/vps-management/enable-vnc-server) for the VPS you’re connecting to in a separate window. If prompted, log in using your VPS username and password.

2. In the SSH message on your local computer, identify the type of the key presented by the server, such as ED25519, RSA, or ECDSA. Use the type associated with the new fingerprint, which may differ from the old saved key’s type.

3. Run the matching command in the **VNC console**. Omit `sudo` if you’re signed in as `root`.

    | Key type | VNC command |
    | --- | --- |
    | ED25519 | `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` |
    | RSA | `sudo ssh-keygen -lf /etc/ssh/ssh_host_rsa_key.pub` |
    | ECDSA | `sudo ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub` |

4. Compare the key type and **full** `SHA256:` fingerprint in both windows.

> **⚠️ Warning**
> 
> If either value differs or you can’t verify the key, stop. Do not accept the key or delete saved entries. Check the VPS address and contact support if needed.

If both match, return to [step 2](#2-verify-the-server-identity) for a first login or [replace the saved key](#replace-the-saved-key) for a confirmed change.

## Troubleshooting

| SSH message | What to check |
| --- | --- |
| `Permission denied` | Check your username and password. If SSH lists only `publickey`, check whether a key is required. If you forgot the root password, [reset it](https://docs.edisglobal.com/vps-management/reset-root-password-linux). |
| `Connection timed out` | Check the VPS status, IP address, and port. If the timeout persists, [troubleshoot the network](https://docs.edisglobal.com/faq/ip-addresses/network-is-down). |
| `Connection refused` | Check the port. Use the [VNC console](https://docs.edisglobal.com/vps-management/enable-vnc-server) to confirm that SSH is listening on it. |

### Remote host identification has changed

The server’s key differs from the one SSH saved. A reinstall can explain the change, but you may also be reaching the wrong server or someone may be intercepting the connection.

[Verify the new fingerprint through VNC](#verify-the-ssh-host-key) before removing anything. If the change is unexpected, investigate it with support first.

### Replace the saved key

Once you’ve confirmed the change, run **one** command on your **local computer**.

Replace `remote-host` with the exact IP address or hostname you used to connect, and `2222` with your SSH port.

| Connection | Command |
| --- | --- |
| Default port (22) | `ssh-keygen -R remote-host` |
| Custom port (replace `2222`) | `ssh-keygen -R "[remote-host]:2222"` |

If the warning names a different `known_hosts` file, add `-f "/path/to/known_hosts"` to the command using the path shown in the warning. See the [OpenSSH manual](https://man.openbsd.org/ssh-keygen).

[Reconnect](#1-start-the-connection). Accept the key only if the fingerprint still matches the one you verified in VNC.

**Next step:** [Secure your SSH configuration](https://docs.edisglobal.com/getting-started/ssh-security-hardening-guide).
