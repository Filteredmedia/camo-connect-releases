# Hazewick Connect

Transfer your files, and see how safely they travel. Hazewick Connect is a free SFTP and FTP client for macOS, Windows
and Linux. Drag files between your computer and your server, over SFTP, FTP and more. The app tells you if the
connection is rated good, fair or weak, and why. A terminal, tunnels and remote desktop are in there too.

No account needed, and the app doesn't track you.

**Free for everyone**: at home, for freelancers, and for companies and other organizations of any size.

**[Download the latest version](https://github.com/filteredmedia/hazewick-connect-releases/releases/latest)**

![Hazewick Connect: a local folder on the left, an SFTP server on the right, transfers running below](images/main-window.png)

## What it does
- **Files** in two panels: SFTP, FTP/FTPS, WebDAV, SMB, S3 and Azure Blob, with a transfer queue and folder sync.
- **Terminal**: SSH built in or in your own terminal app, plus Telnet and serial console.
- **Tunnels and proxies**: drag a connection onto a bastion and it always goes through it.
- **Remote desktop**: RDP and VNC, inside the app or in your own app.
- **Kubernetes and OpenShift**: pods, deployments, websites, Secrets, logs and a shell, without SSH.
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

The "Source code" files on each release are added by GitHub. They only contain this page, not the app.

You don't need `latest.json` and `.app.tar.gz`: the app uses those to update itself.

## First start
The installers are not signed by Apple or Microsoft yet.

**Windows** shows "unknown publisher" when you run the installer.

**macOS** may refuse to open the app or hang. Copy it to Applications, then run this once in Terminal:

```sh
sudo pkill -9 -f hazewick-connect
sudo codesign --force --deep --sign - "/Applications/Hazewick Connect.app"
sudo xattr -cr "/Applications/Hazewick Connect.app"
```

To check your download, compare its SHA-256 checksum with the one in `SHA256SUMS` on the release page:
`shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `Get-FileHash <file>` in PowerShell on Windows.

## Updates
From version 0.6.1 on, Hazewick Connect tells you when there is a new version and installs it for you. Every update
is checked against a signature first. Your connections, settings and saved passwords are kept.

## Coming from Camo Connect?
Hazewick Connect is the same app under a new name. Update from inside the app as always, or install it by hand:
on Windows and Linux the installer removes the old app, on macOS drag the old "Camo Connect" to the Trash.
macOS may ask to use "Camo Connect" in your keychain: that is where your passwords are, so choose **Always Allow**.

## Questions or problems?
Open an [issue](https://github.com/filteredmedia/hazewick-connect-releases/issues). It is public, so leave out server
names, addresses and passwords. If Hazewick Connect saves you time, you can
[buy me a coffee](https://buymeacoffee.com/hazewick).

Hazewick is a trade name of Filtered Media.
