# How to use SSH to connect to your remote VPS

Follow these steps to sign in to a Linux VPS with a password. You can connect from Windows, macOS, or Linux.

## How your first SSH session works

You type commands in a terminal on your computer. Once you sign in, the VPS runs those commands and sends the results back to your terminal.

```mermaid
sequenceDiagram
    participant PC as Your computer
    participant VPS as Linux VPS
    PC->>VPS: Start an SSH connection
    VPS-->>PC: Present the server’s host key
    Note over PC: Verify the fingerprint via VNC
    PC->>VPS: Send password over encrypted SSH
    VPS-->>PC: Open a shell after successful login
    PC->>VPS: Run hostname
    VPS-->>PC: Return the server’s name
    PC->>VPS: Run exit
    Note over VPS: The VPS keeps running
```

## Before you begin

Make sure your VPS is running, SSH access is enabled, and have the following information ready:

| Required info | Example |
|:---|---|
| VPS public IPv4 address | `192.0.2.10` |
| Username | `root` |
| VPS password | Your current login password |
| SSH port | `22` (default) |

> ⚠️ **Notes**
> 
> - The IP address used in this guide is for demonstration purposes only.
> - You can find your initial login details in the [welcome email](https://docs.edisglobal.com/getting-started/check-your-inbox) you received after purchasing your VPS.


## Connect to your VPS

### 1. Open a terminal

Open a terminal application on your local computer.

| Operating system | Instruction |
| :--- | --- |
| Windows | Open **Start**, search for **PowerShell**, and press **Enter**. |
| macOS | Press **Command + Space**, type `Terminal`, and press **Return**. |
| Linux | Open the applications menu and launch **Terminal** or **Console**. |

When you see a command prompt, you're ready to connect to your VPS.

### 2. Start the SSH connection

In your local terminal, run the following command:

```bash
ssh root@192.0.2.10
```

**Using a custom SSH port?**

SSH uses port `22` by default. If you configured a different port, use this command instead. Replace `2222` with your port number.

```bash
ssh -p 2222 root@192.0.2.10
```

### 3. Check the server identity

On your first connection, SSH asks whether you trust the server. You may see a message similar to the one below. The fingerprint here is abbreviated.

```text
The authenticity of host '192.0.2.10 (192.0.2.10)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

1. Leave the prompt open and [verify the host key in the VNC console](#verify-the-ssh-host-key).

2. If the fingerprints match, return to your local terminal, type `yes`, and press **Enter**. SSH saves the key on your computer for future connections.

If SSH asks for your password immediately, proceed with step 4.

> ⚠️ **Warning**
> 
> If you see **REMOTE HOST IDENTIFICATION HAS CHANGED**, stop and follow [the instructions for a changed host key](#remote-host-identification-has-changed).

### 4. Enter your VPS password

At the password prompt, type your Linux account password and press **Enter**.

```text
root@192.0.2.10's password:
```

> **Note** 
> 
> The cursor may stay still while you type. SSH hides the password, including any dots or asterisks.

### 5. Confirm that you’re connected

After a successful login, the terminal displays a prompt from your VPS. It might look like this:

```text
root@vps:~#
```

Commands now run on the VPS. To display the server’s name, run the following command:

```bash
hostname
```

### 6. End your session

When you’re finished, run the following command in the SSH session.

```bash
exit
```

Your local prompt returns. The VPS keeps running.

## Verify the SSH host key

Use this check both on your first connection and if SSH reports a changed host key. The fingerprint identifies the key your VPS presents to SSH.

1. In a separate browser window, open the [VNC console](https://docs.edisglobal.com/vps-management/enable-vnc-server) for the VPS you intend to reach. Sign in with your Linux credentials.

2. In your local SSH message, find the key type next to the **presented fingerprint**. In a changed-key warning, the old saved key may have a different type.

3. In the **VNC console**, run the command for the presented key type. If you’re logged in as `root`, omit `sudo`.

| Key type | Command to run in the VNC console |
| --- | --- |
| ED25519 | `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` |
| RSA | `sudo ssh-keygen -lf /etc/ssh/ssh_host_rsa_key.pub` |
| ECDSA | `sudo ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub` |

Compare the key type and the entire `SHA256:` value in the VNC output with those in your local terminal. Keep the verified fingerprint handy.

> **Warning.** 
> 
> If the values differ or you can’t verify the key, stop. Do not accept the key or remove any saved entries. Confirm the VPS address and contact support if needed.

If the values match, return to the [first connection prompt](#3-check-the-server-identity) or [remove the old entry](#remove-the-old-entry-on-your-computer) if you received a changed-key warning.

## Troubleshooting

### Remote host identification has changed

SSH remembers the host key for each server you connect to. This warning means the server is presenting a different key. Reinstalling your VPS can cause this change. You could also be reaching the wrong server, or someone could be intercepting the connection.

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

[View the full example warning in the EDIS Global documentation](https://docs.edisglobal.com/getting-started/linux-secure-shell-ssh#remote-host-identification-has-changed).

#### Verify the new key first

[Check the new fingerprint through VNC](#verify-the-ssh-host-key). Continue only if it matches and you’ve confirmed that you’re connecting to the intended VPS. Keep host key checking enabled.

#### Remove the old entry on your computer

After verification, open your **local terminal**. Use the same IP address or hostname and port you used to connect. The commands below remove the saved key for that destination and start a new connection.

**Default port (22)**

```bash
ssh-keygen -R 192.0.2.10
ssh root@192.0.2.10
```

**Custom port**

Replace `2222` in both commands with your SSH port. Keep the brackets and quotes in the first command.

```bash
ssh-keygen -R "[192.0.2.10]:2222"
ssh -p 2222 root@192.0.2.10
```

**Does the warning name a different known_hosts file?**

Use `-f` to specify the file named in the warning. Replace the example path and address with your own. For a custom port, use the same quoted `"[address]:port"` format shown above.

```bash
ssh-keygen -f "/path/to/known_hosts" -R 192.0.2.10
```

Then reconnect using the SSH command for your port. See the [OpenSSH key management manual](https://man.openbsd.org/ssh-keygen).

When SSH prompts you again, compare the fingerprint with the one you verified in VNC. If it still matches, type `yes`, press **Enter**, and sign in. Removing a saved host key leaves your VPS password unchanged.

### Permission denied

Check the Linux username and password. If you use `root` and have forgotten the password, follow the [Linux root password reset guide](https://docs.edisglobal.com/vps-management/reset-root-password-linux). If the message lists only `publickey`, check whether the server requires an SSH key.

### Connection timed out

Confirm that the VPS is running and that you used the correct IP address and SSH port. If the connection still times out, follow the [Linux network troubleshooting guide](https://docs.edisglobal.com/faq/ip-addresses/network-is-down).

### Connection refused

Check the SSH port. If it’s correct, use the [VNC console](https://docs.edisglobal.com/vps-management/enable-vnc-server) to check whether the SSH service is running and listening on that port.

## Next steps

Once you can sign in, follow the [SSH hardening guide](https://docs.edisglobal.com/getting-started/ssh-security-hardening-guide) to improve your VPS security.
