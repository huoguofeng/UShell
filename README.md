# UShell

English | [简体中文](README_zh-CN.md)

UShell is an SSH / SFTP desktop client for Windows built with a **Qt 5 Widgets** frontend and a **Go** backend bridge process (`ushell-bridge`), communicating over a length-prefixed frame protocol. It ships as a self-contained portable folder with Qt and the VC++ runtime bundled in, so it runs right after download with no Go, Qt, or system dependencies to install.

**Official Website:** https://ushell.cn

## Download & Usage

UShell is distributed as portable ZIP archives on [GitHub Releases](../../releases) — no installer needed:

1. Pick the archive for your platform and version on the Releases page (named like `UShell-<version>-win64-portable.zip`) and extract it to any writable folder, not a read-only location
2. Run `UShell.exe` in the extracted folder (you can optionally create a desktop shortcut for it yourself)
3. To move to another machine, just copy the whole folder

- Supports Windows 10 / 11 x64; Windows 7 / 8.1 requires the UCRT update (KB2999226) or the VC++ runtime
- The extracted folder bundles the Qt runtime (`Qt5*.dll`, `platforms/`, `imageformats/`, etc.), the VC++ 2019 x64 runtime, and the backend process `ushell-bridge.exe` — no Go, Qt, or VC++ runtime installation required
- Data directory: `%AppData%\UShell\` (host profiles, `known_hosts`, runtime log `UShell.log`)

To use SSH Agent authentication, make sure the system `ssh-agent` service is running with your keys loaded:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

## Features

### UI & Interaction

- Unified dark theme with a blue accent and a custom line-icon set; toolbar, menus, inputs, tables, scrollbars, progress bars, and dialogs all follow one visual language
- Welcome page with quick actions for **New SSH Connection** and **Host Manager**, feature cards, and common shortcut hints
- Multi-tab sessions: each tab has its own terminal, SFTP, and resource monitor panel; status dots on tabs indicate connecting / connected / failed
- Dock panels with custom title bars that can be hidden and restored at any time
- **System tray**: closing the window minimizes to tray by default (toggleable from the File menu or tray context menu); SSH sessions, session logs, port forwards, and auto-reconnect keep running in the background; left-click / double-click restores the window; right-click menu offers New Connection, Host Manager, and Exit; a system notification appears the first time the window is hidden
- High-DPI aware rendering for crisp UI on scaled displays
- **Support UShell** entry in the About dialog (opens `https://ushell.cn`)

### Terminal

- Full PTY interactive terminal: ANSI colors, 256-color / true color, cursor control, alternate screen (`vim` / `top` / `htop` render correctly)
- Scrollback history (mouse wheel / scrollbar), auto-scroll to the latest line on input
- CJK wide-character and IME support
- Terminal mouse reporting (DECSET 1000 / 1002 / 1003 / 1006, SGR and X10 formats; hold Shift to temporarily bypass reporting and drag-select)
- Alt key combinations, Ctrl control characters, Tab completion
- Connection options: terminal type (default `xterm-256color`), character encoding (UTF-8 / GBK / GB18030 / BIG5 / Shift_JIS / EUC-KR, etc., applied to both send and receive), and an initial command run after login
- Auto-reconnect on disconnect: retries up to 5 times at 2 / 4 / 8 / 16 / 30 second intervals; SFTP directory and monitor data refresh automatically after reconnect
- Session logging: **Session → Record Session Log** appends terminal output to a local file in real time
- Keepalive: sends `keepalive@openssh.com` every 30 seconds; 3 consecutive failures mark the session disconnected and prompt to reconnect

#### Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + Shift + C` / `Ctrl + Shift + V` | Copy / paste (automatically wrapped when bracketed paste is enabled by the program) |
| `Ctrl + +` / `Ctrl + -` / `Ctrl + 0` | Zoom in / out / reset font |
| `Ctrl + wheel` | Zoom font (persisted to settings) |
| `Ctrl + F` | Open the inline find bar: Enter / ↓ next, Shift+Enter / ↑ previous, case-sensitive toggle, highlight all matches, `Esc` closes |
| `Ctrl + H` | Open Host Manager |
| `Ctrl + Shift + F` | Open port forwarding for the current session |
| `Ctrl + R` | Reconnect the current session |
| Right-click | Copy / paste / find / clear screen / font zoom |

### Security & Authentication

- **Host key verification (TOFU)**: on first connection a dialog shows the key type and SHA256 fingerprint; on confirmation the key is stored in the app's own `known_hosts`; if a fingerprint changes, the connection is refused with a clear warning (MITM protection)
  - Default paths: `%AppData%\UShell\known_hosts` (Windows), `~/.config/UShell/known_hosts` (Linux), `~/Library/Application Support/UShell/known_hosts` (macOS)
  - Override with the `USHELL_KNOWN_HOSTS` environment variable (legacy `SSHTERM_KNOWN_HOSTS` is also honored)
  - OpenSSH's `~/.ssh/known_hosts` is never modified
- **Authentication methods**: password, public key (with passphrase), **SSH Agent** (named pipe `\\.\pipe\openssh-ssh-agent` on Windows, `SSH_AUTH_SOCK` on Unix-like systems), and keyboard-interactive (auto-answered when using password authentication)
- **Credential protection**: saved passwords / key passphrases / proxy passwords are protected with OS credentials per platform — **DPAPI** (`CryptProtectData`) on Windows, Keychain on macOS, `secret-tool` on Linux; if the OS interface is unavailable, it falls back to local storage with a `plain:` prefix
- **Jump hosts (ProxyJump)**: configure multiple jump hosts to traverse in order; each hop independently selects password, private key, or SSH Agent, and host key verification covers the entire chain
- **Connection proxy**: connect the first hop or target host through HTTP CONNECT (optional Basic auth) or SOCKS5 (no auth or username/password)
- **Automatic migration from legacy SshTerm**: host list and settings, `known_hosts`, and credentials stored under the old keychain / `secret-tool` service name remain readable; old folders and configuration are not deleted

### SFTP File Management

- Directory browsing, path input navigation, parent directory, refresh, new folder, rename, delete (multi-select delete; deleting a folder recursively removes all its contents)
- Multi-select (Ctrl / Shift), context menu, double-click to enter a folder
- Edit remote files locally: double-click a file or right-click **Edit with Local Editor** — opens a temporary copy in the system default editor and uploads it back automatically on save
- **Upload**: multi-file picker via toolbar, **Upload Folder...** recursive upload from the context menu, or **drag local files / folders onto the list**; missing remote parent folders and empty folders are created automatically; overwriting existing remote files / folders asks for confirmation
- **Download**: single file Save As; for multiple selections or a folder, choose a destination directory; folders are scanned recursively preserving structure
- **Transfer queue**: tasks run serially; the progress bar shows percentage, speed, ETA, and queue length; **Cancel Transfer** clears the waiting queue and aborts the current task
- Failure cleanup: failed uploads remove the partial remote file; failed downloads remove the partial local file; when the queue finishes, a summary reports succeeded / failed counts and the last error
- Properties & permissions: view type, size, permission bits / string, UID / GID, modification time; change permissions in octal (e.g. 644 / 755)
- Symlink marker (shown as "symbolic link")
- **Follow terminal directory** (enabled by default, Linux remotes only): periodically and after pressing Enter in the terminal, queries the current directory over a separate SSH exec channel by reading `/proc/<pid>/cwd` (`pwd -P`) of the remote interactive shell; nothing is written to the terminal's stdin, so there is no echo, highlighting, or line-wrap noise; also honors directories reported by the shell via OSC 7

### Port Forwarding

Manage forwarding for the current session via **Session → Port Forwarding...** or `Ctrl+Shift+F`:

- **Local forwarding**: listen on local `address:port` and forward to `host:port` reachable from the server
- **Remote forwarding**: request the server to listen on `address:port` and forward back to `host:port` reachable from your machine
- **Dynamic SOCKS5**: run a local SOCKS5 proxy (no auth) where all connections are tunneled through the SSH server
- Forwards live with the session and are released automatically on disconnect or reconnect; any selected forward can be stopped at any time

### Server Monitoring (Linux only)

Displayed above the SFTP list once connected:

- CPU usage (dual-sample delta), memory / swap usage
- Root filesystem disk usage
- Network throughput line chart (upload / download)
- System load (1 / 5 / 15 min), process count, uptime, kernel version
- Non-Linux servers stop polling automatically and show an "unsupported" notice

### Host Management & Convenience

- **Host Manager** dialog (toolbar / File menu / `Ctrl+H`): connected hosts are saved automatically; supports search, connect, edit, delete, context menu, and new host
- **Import / Export**: export hosts to JSON (optionally including credentials); import from JSON, overwriting or adding entries matched by name + host + port + user
- Hosts with saved passwords / key passphrases (OS-protected) connect directly; otherwise the saved configuration is pre-filled and you are prompted for the password
- The connection dialog combines password, private key (with passphrase), SSH Agent, plus advanced options for jump hosts, terminal type / encoding, initial command, HTTP / SOCKS5 proxy, and auto-reconnect
- Connection and backend status shown in real time in the status bar and tabs
- Runtime log written to `%AppData%\UShell\UShell\UShell.log`, rotated to `.old` when it exceeds 2 MB

## Known Limitations

- Resource monitoring and terminal directory following support Linux remotes only (they rely on `/proc`, `df`, `uname`); after nested shells or `sudo su`, directory following may only see the outer shell's directory; on other systems, enter paths manually
- On some Linux desktop environments the system tray depends on StatusNotifier / AppIndicator; when no tray is detected, "minimize to tray on close" is disabled automatically
- Without a system credential interface such as libsecret, passwords / passphrases fall back to plaintext with a `plain:` prefix in the local config file — keep user directory permissions secure
- Remote **Change Permissions** uses SFTP `chmod` and requires server / filesystem support; recursive scans (folder download / upload) are capped at 20,000 entries, with a prompt to split larger sets; symlinks are treated as their target file / directory and are not preserved as links
- SSH Agent on Windows requires the OpenSSH Authentication Agent service
- Host key verification uses the app's own `known_hosts`, not shared with OpenSSH; edit the file manually to migrate
- Local editor round-trip uses temporary folders `UShell-edit-<sessionID>`; temporary files remain until the system cleans the temp directory

## License

This is proprietary (closed-source) software, copyright UShell. Use is subject to the End User License Agreement in [LICENSE](LICENSE). Third-party components included with this software (Qt 5.15.2, Go dependencies, etc.) are governed by their respective licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
