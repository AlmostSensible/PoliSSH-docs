# User guide

For public beta 0.17.0 and later, macOS 14+ on Apple Silicon. See [availability](../status.md).

## Updates outside the App Store

Starting with 0.17.0, the native app includes **PoliSSH → Check for Updates…**. Enable or disable automatic checks in **Settings → General → Updates**. Installation requires confirmation and restarts the app; finish sessions and transfers first.

Versions 0.16.1 and earlier do not include an updater. Install the first version with updates manually: extract the official ZIP and copy `PoliSSH.app` to Applications, replacing the previous app after quitting it. Later releases can be installed through the updater. See [availability](../status.md) for published downloads. The SwiftPM development build has no updater.

## First connection

1. Open PoliSSH and select **New host**.
2. Enter the server address and check the SSH port (default `22`) and username. Leave the name blank to save the host under its address.
3. Choose an authentication profile, or create one under **Identities**.
4. Optionally choose **Test default** to verify SSH authentication and SFTP before saving. Save and open **Terminal** or **Files**; Files does not start a shell.
5. For a new server, compare its SSH fingerprint with a trusted value from the server administrator before accepting it.
6. Complete any password, key-passphrase or keyboard-interactive challenge.

When connected, use the connection tab's **Terminal**, **Files** or **Terminal + files** switch. Switching views keeps the connection and the file-pane state.

For a quick connection, press `⌘K` and enter:

```text
ssh user@example.com -p 2222
```

You can also enter `user@example.com` or search for a saved host or open session. A saved host uses its configured profile. **Connect without saving** uses ssh-agent; it does not create a saved host.

In the `⌘K` palette, the Return hint tells you whether you will connect to a host or switch to an open session.

## Hosts and authentication

Click a group header to expand or collapse it, including nested groups. Switch the library between list and tiles. The **Root** badge indicates configured root access, and the ellipsis opens host actions. Opening a terminal selects an existing session for that connection, not another account on the same host. In a wide list, tags appear in a separate column; in a narrow list, they sit below the address. If the connection uses a jump host, its name appears alongside the address.

Add tags under **Organization** in the host form and use **Tags** in the toolbar to filter hosts. Colored pills identify tags across hosts. If a row shows **+N**, select the host to see all its tags in **Details**.

### Two accounts, one key

![Edit host: operator and root use the same SSH agent. A star marks the default account.](../assets/connections-en.png)

1. Save your key once in **Identities**. Edit the host (for example, `prod`). Under **Connections**, enter `deploy` and choose the saved identity.
2. Choose **Add connection** and enter `ops`. The new row starts with the default identity, not a copy of the key. You can also use the same login with two different identities.
3. Click the star to set the default. **Test default** checks that row. Use the sliders for a label, color, startup command and administrator access. Changing the login clears its startup and administrator settings. Use **…** to remove a non-default row.
4. Save, then open the connections menu on the host or search for `ops@prod` with `⌘K`. Use the tab context menu to open another account alongside it. Files and reconnects keep the selected account. A tunnel can follow the default or use a fixed connection.

**Before changing the default:** MCP sharing applies to the host and uses its default connection. Review agent access first.

**Existing hosts and iCloud:** The original login becomes the default without reimporting keys. Update all Macs before editing: older versions can overwrite extra rows. iCloud syncs the list with the host, not row by row. Avoid editing the same host on two Macs at once. If a referenced identity is missing, restore or reassign it rather than expecting another key to be used.

### Identity types

Under **Identities**, create a profile to reuse across hosts:

| Method | What you need |
| --- | --- |
| Password | The SSH account's password. |
| OpenSSH key | A private key and, if encrypted, its passphrase. PoliSSH can generate an Ed25519 key and export its public key. |
| Hardware key (YubiKey) | An EdDSA-capable FIDO2 key and the built-in PoliSSH agent. |
| ssh-agent | A running agent with the appropriate key loaded. |
| Keyboard-interactive | Answers to the server's prompts, including supported 2FA challenges. |

In the host form, choose an identity for each login. **Test default** checks SSH authentication and SFTP before saving; unavailable SFTP is reported separately from authentication failure.

The agent panel lists public identities with their algorithm and SHA-256 fingerprint. Use **Use key** to create a reusable agent profile pinned to one public identity. If it is missing or rejected, the connection stops instead of trying another key or a password. Older profiles without a pin retain their available-key behavior. With several keys, select a specific identity to avoid server authentication-attempt limits.

For a system agent, choose **System** in the **Agent** list. For 1Password, Bitwarden (direct or App Store version), or Strongbox, enable the SSH agent in that app, then choose **Refresh** in PoliSSH and select the detected provider. Detection checks standard socket locations; listing a provider does not guarantee it is responding or has keys. For other agents, choose **Custom agent…**, paste its socket path and choose **Apply**. This local setting applies to all agent profiles on this Mac and is not synchronized. Existing settings are preserved; detection never switches providers automatically. PoliSSH does not edit OpenSSH configuration or provider settings. Signing may require provider approval and can be cancelled.

Saved keys can be imported or generated as Ed25519. An encrypted import requires the correct passphrase before replacing the editor draft. Inspect, copy or export the public key after import/generation. **Add saved key to system agent** is an explicit action for supported saved keys; external-provider keys are managed in that provider. No private-key export, automatic server installation, certificates or agent forwarding is provided.

Passwords and private keys are stored in macOS Keychain. Deleting a profile identifies dependent hosts and asks for confirmation. Those hosts remain in the library, but need another authentication method before their next connection. Existing sessions stay open.

**Known hosts** lists saved server fingerprints. Forgetting a fingerprint asks for confirmation and causes another trust decision on the next connection. A changed fingerprint is not automatically accepted.

### YubiKey without Terminal

1. Plug in your FIDO2 key. Under **Identities → New identity → Method**, select **Hardware key (YubiKey)**. Click **Refresh** if you connected it after opening the form. Detection alone does not confirm EdDSA support.
2. **Generate ed25519-sk** creates a **non-resident** key by default. You need both the device and the handle saved in Keychain. The public file cannot recover this handle. Keep an alternative way to sign in before deleting the profile or moving to a new Mac.
3. To store a credential on the device, enable **Resident key** before generating and confirm. Cancelling the editor afterwards or deleting the profile does not remove this credential from the device. On another Mac choose **Import resident keys** and select the correct SHA-256 fingerprint. This cannot recover a non-resident key.
4. If prompted, enter your FIDO2 PIN, not the SSH password. PoliSSH does not store the PIN. Touch the flashing key. Choose **Copy public key** or **Export…**, then **Save**. Authorize only the public key for the intended server account. PoliSSH does not change the server.
5. Assign the identity to a connection. The bundled OpenSSH agent is independent of your system agent settings and loads saved handles on save and at launch. New SSH and SFTP connections require the selected key's signature. Unplugging the key leaves existing sessions open but blocks new logins without falling back to RSA.

With Keychain sync enabled, handles follow the same sync settings as saved SSH keys. Private signing material stays on the device. Configuration exports do not include handles.

**Alternative:** if a FIDO-capable external OpenSSH agent already has your key, choose **ssh-agent** and **Use key** beside the matching `sk-ssh-ed25519@openssh.com` fingerprint. Do not import a handle as an ordinary private key.

### Import an OpenSSH configuration

In the host library's **…** menu, choose **Import SSH config…**. Select a UTF-8 configuration file or paste its contents, review the preview and warnings, then choose **Import selected**. Existing hosts are retained and duplicates are skipped.

The importer reads explicit `Host` entries with `HostName`, `User` and `Port`. Patterns, inherited settings, keys and other directives are not applied. Imported hosts use ssh-agent; check each connection and assign an authentication profile before connecting if needed.

## Terminal workspace

By default, PoliSSH opens the host library. Enable **Settings → General → Startup → Open a local terminal at launch** to start in a terminal on this Mac instead. Additional windows do not open a terminal automatically.

Open multiple connection tabs, or press `⌘T` for a local shell. The split control creates panes side by side or above and below. Click a pane to make it the target for terminal actions and snippets.

Press `⌘F` to search output. Terminal appearance, cursor, scrollback and mouse behavior are configured under **Settings → Terminal**. Disable **Use Option as Meta** if you need Option-based characters, such as Polish letters.

Use **… → Record session** to select a log destination. Recording captures terminal output and can be stopped from the same menu. Log files can contain application output and command text.

### Reconnecting

Automatic SSH reconnect is enabled by default. After transport loss, the session shows a countdown and allows cancellation. It makes up to five attempts with delays of 2, 4, 8, 16 and 30 seconds. **Reconnect** starts an immediate attempt.

Reconnect opens a new shell in the same tab, retaining displayed history. Automatic reconnect does not replay startup commands or automatically resume transfers, tunnels or logging. Initial authentication and server-identity failures are not automatically retried. A remote process survives transport loss only if the server-side environment keeps it running, for example through a separately configured tmux session.

## New terminal tools

These controls may be absent from older builds. They apply to local and SSH terminals unless stated otherwise.

### Highlight patterns

Open **Settings → Terminal → Pattern highlighting**. Each rule has an enable switch, pattern, color and two options:

- **Regex** interprets the pattern as a regular expression; otherwise it matches literal text.
- **Aa** enables case-sensitive matching.

Examples:

| Pattern | Regex | Result |
| --- | --- | --- |
| `ERROR` | Off | Matches the text inside longer words too. |
| `\bERROR\b` | On | Matches `ERROR` as a whole word. |
| `\b(ERROR|WARNING)\b` | On | Matches either severity. |
| `\b(?:\d{1,3}\.){3}\d{1,3}\b` | On | Highlights IPv4-shaped text; does not validate IP address ranges. |
| `\bsuccess\b` | On | Matches `success`, while excluding the substring in `.sudo_as_admin_successful`. |

New default rules match whole words. Previously saved literal rules remain literal. There are at most 12 rules, each up to 128 characters. Matching uses individual displayed rows; patterns cannot join text across wrapped rows. Empty matches are ignored. Invalid regexes show a diagnostic. A regex exceeding the matching time limit is paused with a warning until you edit the rules.

Highlights do not modify output, copied text or ANSI attributes. Bidirectional rows are excluded from the overlay.

### Paste review

**Review multiline paste** is enabled by default. Pasting line breaks or control characters opens a preview through the keyboard, context menu or configured right-click paste action.

**Cancel** sends nothing. **Paste** sends the reviewed clipboard snapshot. Depending on the shell's bracketed-paste support, line breaks can execute commands. Disconnecting invalidates a pending review.

### File references

Hold `⌘` and click a detected reference such as:

```text
/var/log/nginx/error.log
config.php:42
config.php:42:7
```

Remote UTF-8 files open in the SFTP editor; line references place the cursor at that line and optional column. Absolute paths work directly. Relative paths require a reported current directory, supplied by shell integration or OSC 7. PoliSSH does not infer it from the prompt. Links keep a subtle underline and a pointing-hand cursor. Local files open in their default macOS application.

### Shell integration and command history

At an **idle zsh or Bash 4.4+ prompt**, choose **… → Enable shell integration…** and review the explanation. Do not activate it inside an editor or another running program.

Integration adds temporary hooks to the current shell, without modifying startup files. **… → Command blocks** opens a panel with the last 100 commands, their working directories, durations and exit codes. Select an entry to copy the command or find it in terminal output. Output itself stays in the terminal; select it there for copying or AI explanation.

Use `⌘⌥↑` / `⌘⌥↓` to navigate between shell prompt marks in scrollback. **Clear** removes completed or interrupted history while retaining a running command. **Disable shell integration** removes added zsh hooks or restores prior Bash prompt settings.

History stays in session memory and is not synced with iCloud. Enable integration again after reconnecting. Nested shells and tmux/screen passthrough are not initialized automatically. If the shell provides no end marker, PoliSSH does not invent an exit code; disconnection marks unfinished commands as interrupted.

### Completion notifications

In **Settings → Terminal**, enable **Notify when a long command finishes** and allow macOS notifications. Commands lasting at least 10 seconds can notify while the session is in the background. The message includes host/session, duration and exit code without command text. Clicking it selects the session if it is still open. macOS Focus settings can defer delivery.

## Files and transfers

Choose **Files** or **Terminal + files**. Local and remote panes show their respective current folders. Use the breadcrumbs and back/forward controls to navigate. The pane's **…** menu provides refresh, sorting, view options, hidden files, new file/folder and **Go to folder…**. Folder favorites are available from the breadcrumb menu.

Choose list, icons or columns. Double-click a folder to open it. Select multiple items using `⌘` or `⇧`. **Return/Enter** renames the selected item; another Enter commits and Escape cancels. **Delete** opens a permanent-delete confirmation.

Upload by dragging from local to remote, or download in the opposite direction. Dropping onto a folder selects that destination. Dragging within one pane moves the items to the chosen folder. You can also use item context menus.

Open **Activity** (the pulse icon) in the application bar, then choose **Transfers**. It shows transfers across connections with progress, status, cancellation and retry. Queue pause stops pending work; active transfers finish normally. **Settings → SFTP** controls the global concurrency limit. Failed or cancelled transfers may leave partial destination files; temporary failures retry automatically up to twice by default (Settings → SFTP). Completed files are retained; known partial files restart from the beginning. Cancelled transfers require an explicit retry.

Enable wildcards in the file filter and enter a pattern such as `*.log`. Choose **Select results** to select the matches. Expand the list in the transfer confirmation to review the selected files.

### Name conflicts

| Choice | Effect |
| --- | --- |
| Merge | For folder-to-folder conflicts: keeps destination-only contents and asks about conflicting children. |
| Replace | Replaces the existing item. For folders, this can replace the whole destination folder. |
| Keep Both | Creates an available numbered name for the incoming item. |
| Skip | Leaves that destination item unchanged. |
| Stop | Stops the remaining items in this batch; already-started transfers continue. |

**Apply to all** applies to the current batch, with separate decisions for files and folders. Upload/download preserve source files. If recovery after a failed replacement cannot restore the previous destination, the error includes its recovery path.

## Remote file editor

Double-click a remote UTF-8 text file or choose **Edit file**. Files up to 2 MB are supported. The editor has syntax selection, logical line numbers, cursor position, wrapping and automatic indentation, including tabs and CRLF endings.

Edit, then use **Save to server** (`⌘S`). Unsaved changes stay local to the editor until saved. The app checks for remote-content changes before upload and asks before closing unsaved edits. You can export edited or original text as a local copy. Failed uploads retain both versions for recovery. The conflict check does not prevent another application from modifying the remote file concurrently.

**Compact editor:** the header contains **Save**, with reload and local-copy export under **…**; the footer contains syntax, wrapping, encoding and cursor position. The current line is highlighted across its width.

SFTP editing uses the original SSH account's permissions, including after terminal elevation to root.

## Reusable commands

Open **Snippets** in the sidebar. Select a saved command to inspect its full text. Search the library, copy a command, or edit/delete it from the actions menu. Deletion requires confirmation.

For the current connected terminal:

- **Insert** puts the command into the shell for editing without sending Enter.
- **Execute** sends the command and Enter.

**Run on hosts…** lets you select up to ten hosts, review the command and endpoints, then choose **Collect results** or **Interactive terminals**. Collect results uses a separate non-interactive SSH exec channel per host. Identical complete responses with the same exit code are grouped. Expand a row to inspect hosts, elapsed time, stdout and stderr. The time limit for execution is five minutes and each output stream is capped at 512 KiB. If the server does not confirm an exit status after connection loss, the outcome is unknown. Closing the results discards them. Interactive terminals open separate shells as before. No target is preselected. Authentication and fingerprint checks still apply. In interactive mode a “Command sent” status reports delivery, not command success. It does not automatically retry or run the hosts' startup commands.

Each connection can have its own approved startup snippet. Changing that snippet requires renewed approval; automatic reconnect does not replay it.

## Tunnels and jump hosts

Create a forwarding profile under **Tunnels** and use it through an active SSH connection:

| Type | Typical use |
| --- | --- |
| Local forwarding | Reach a remote service through a port on your Mac. |
| Remote forwarding | Expose a locally reachable service through a server-side listener. |
| Dynamic SOCKS5 | Use the SSH connection as a SOCKS proxy for a configured client. |

Check the bind address, ports and destination before starting the tunnel. **Local** and **remote** describe the listener side; the remote SSH server may restrict forwarding.

For a bastion, configure a single **Jump host** in the destination host's settings. The jump connection has its own authentication and server-identity checks.

## Administrator access

Use **… → Switch to root…**, or explicitly enable automatic elevation in the host settings. Choose sudo or su. A saved administrator password uses a separate, local-only Keychain entry; retrieval requires Touch ID or the Mac login password. It is excluded from iCloud synchronization and export.

Passwords are saved only after confirmed root access that used the password. If an attempt fails, choose **Switch to root…** again to enter a replacement, including for an incorrect password saved by an older version. After repeated sudo prompts, cancel the attempt or wait for its timeout before retrying. Passwordless sudo does not save an unused password.

Recording stops before administrator-password exchange. Use `exit` to leave the elevated shell. Elevating the terminal does not elevate SFTP. Initial automatic elevation is not repeated by automatic reconnect.

## External agents (MCP)

Open **Settings → Agents** and enable **Share PoliSSH through MCP**. Select the hosts to share and add a named connection. For Codex, select **Copy setup command** and run it in Terminal. For other clients, use **Copy configuration**. The copied settings point to a private credentials file on this Mac.

The connection supports MCP `2026-07-28` and earlier versions. In **Settings → Agents → Actions**, share a saved snippet (for example, `uptime`). When the agent first requests it, review the exact command and choose **Once**, **This session** or **Always**. Remembered approval applies only to that app, host and unchanged action. Revoke it under **Actions**. Editing the command removes sharing and its approvals. Custom commands, file writes and transfers still require individual approval. Revoke a connection from **Settings → Agents** when you want to remove its access.

## Settings and data

| Settings tab | What it controls |
| --- | --- |
| General | English/Polish language and dark/light/system appearance. |
| SFTP | Local start folder and global transfer concurrency. New local panes use the configured start folder. |
| Agents | MCP connections and shared hosts. |
| Terminal | Font, palette, cursor, input/mouse behavior, reconnect, scrollback and bell; newer builds add pattern/paste/notification settings. |
| iCloud | Optional configuration synchronization when the app is provisioned for it. |
| Shortcuts | Keyboard shortcut reference. |

Host configuration is stored in SQLite under `~/Library/Application Support/PoliSSH`; secrets use macOS Keychain. Optional iCloud sync is experimental. In the signed 0.34.0 release, choose **Settings → iCloud → Sync with iCloud**. Enable iCloud Keychain on each Mac as well. See [iCloud availability](../status.md#icloud). Do not infer that secrets were synchronized from configuration-sync status alone.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `⌘K` | Quick connect / find a host or session. |
| `⌘T` | New local terminal. |
| `⌘W` | Close the active connection tab. |
| `⌘F` | Search hosts or terminal output, according to the current view. |
| `⌃⌘S` | Show/hide sidebar. |
| `⌘N` | Add a host from the host library. |
| `⇧⌘N` | New window. |
| `⌘,` | Settings. |
| Return / Escape | Commit/cancel inline file rename. |
| `⌘S` | Save in the remote editor. |
| `⌘⌥↑` / `⌘⌥↓` | Previous/next shell prompt mark. |

## Current limits

The signed, notarized app is available as a public beta. Mosh, Telnet and serial connections are not implemented. OpenSSH import supports basic host fields rather than the full configuration language. Transfers do not automatically resume partial files; symbolic links and special files are rejected before writing. UTF-8 editing is limited to 2 MB. A terminal root shell does not change SFTP permissions. Shell integration is session-scoped and does not configure tmux persistence.

If something fails, start with [Troubleshooting](../en/troubleshooting.md). See [availability](../status.md) before relying on unreleased features.

## Version 0.24.0: files, host testing and Tailscale

See the bilingual [files workspace guide](../files-workspace.md) for file-only connections, keyboard controls, transfer review, cancellation and editor conflicts. See [status, actions and Tailscale](../workspace-automation.md) for program status, attention, snippets and agent setup.

## Version 0.25.0: compact workspace

Connection tabs have more room in the compact window bar. Use **+** for a new connection, local terminal or host. **Activity** combines attention, transfers and agents; **…** contains the searchable list of open connections and session actions. Branding is in the sidebar.

**Needs attention** has a fixed heading, session count and an explanation when no sessions need a response. Completed results can still be marked as read; waiting programs remain until their state changes. Terminal search, split and more actions use one compact group. In the host form, **Test default**, **Cancel** and **Save** share the footer, with test results above them. Host Terminal/Files buttons remain visible after resizing. Tailscale Android devices have a robot icon; online status still does not prove SSH access.
