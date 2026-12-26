# Camo Connect

A fast, lightweight client for everyone who works on servers, for macOS, Windows and Linux: files,
terminal, tunnels, remote desktop, Kubernetes and server status in one app. Free, no account, no tracking.

**[Download the latest version](https://github.com/filteredmedia/camo-connect-releases/releases/latest)**

![Camo Connect: a local folder on the left, an SFTP server on the right, transfers running below](images/main-window.png)

## What it does
- **Files** in two panels: SFTP, FTP/FTPS, WebDAV, SMB, S3 and Azure Blob, with a transfer queue and folder sync.
- **Terminal**: SSH built in or in your own terminal app, plus Telnet and serial console.
- **Tunnels and proxies**: drag a connection onto a bastion and it always goes through it.
- **Remote desktop**: RDP and VNC, inside Camo or in your own app.
- **Kubernetes and OpenShift**: pods, files, shell, logs, port forwards and scaling, without SSH.
- **Databases**: a light SQL editor for MySQL/MariaDB, PostgreSQL and SQL Server, or open your own database app.
- **Server status**: CPU, memory, disks, services, containers and known vulnerabilities, with no agent to install.
- **Security you can see**: a rating per connection, and passwords in the keychain of your system.

## Which file do I need?
| System | File |
|---|---|
| macOS 11 or newer (Apple silicon and Intel) | `.dmg` |
| Windows (64-bit) | `-setup.exe`, or `.msi` for managed installs |
| Debian, Ubuntu | `.deb` |
| Fedora, Red Hat, openSUSE | `.rpm` |
| Other Linux (x86-64) | `.AppImage` |

You don't need `latest.json` and `.app.tar.gz`: the app uses those to update itself.

## First start
The installers are not signed by Apple or Microsoft yet.

**Windows** shows "unknown publisher" when you run the installer.

**macOS** may refuse to open the app or hang. Copy it to Applications, then run this once in Terminal:

```sh
sudo pkill -9 -f camo-connect
sudo codesign --force --deep --sign - "/Applications/Camo Connect.app"
sudo xattr -cr "/Applications/Camo Connect.app"
```

To check your download, compare its SHA-256 checksum with the one in `SHA256SUMS` on the release page:
`shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `Get-FileHash <file>` in PowerShell on Windows.

## Updates
From version 0.6.1 on, Camo Connect tells you when there is a new version and installs it for you. Every update
is checked against a signature first. Your connections, settings and saved passwords are kept.

## Questions or problems?
Open an [issue](https://github.com/filteredmedia/camo-connect-releases/issues). It is public, so leave out server
names, addresses and passwords. If Camo saves you time, you can
[buy me a coffee](https://buymeacoffee.com/filteredmedia).
