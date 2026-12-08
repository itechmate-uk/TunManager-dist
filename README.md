# TunManager

TunManager is a free desktop utility for running secure OpenSSH local
port forwards without repeatedly typing long SSH commands. It groups tunnels
by SSH backend, monitors connection and application health, can manage an
optional remote service, and keeps frequently used browser apps and private
development services available from one tray application.

[Download the latest release](https://github.com/itechmate-uk/TunManager-dist/releases)

> **Withdrawn release:** TunManager `v0.1.9` was removed after Microsoft
> Defender reported `Trojan:Win32/Wacatac.B!ml` for its Windows executable.
> Do not restore, share, or run that version. Use the current release only.

> **Unsigned preview builds:** current downloadable binaries are not yet
> signed by Microsoft, Apple, or a Linux package repository. Windows
> SmartScreen and equivalent platform protections may therefore warn before
> first launch. Verify the release checksum and repository URL before using a
> platform-specific **Run anyway** or **Open** action. Never bypass a warning
> for an unverified download. See [Unsigned Build Safety](docs/unsigned-builds.md).

## What It Does

- Starts, stops, restarts, and reconnects system OpenSSH `-L` tunnels.
- Groups multiple tunneled services under one `user@host` SSH profile.
- Supports existing OpenSSH keys, `ssh-agent`, `ssh_config`, `ProxyJump`, and
  password authentication without storing plaintext credentials.
- Optionally keeps a password for the current session or in the operating
  system credential vault.
- Can create and install a dedicated per-profile SSH key after explicit user
  approval.
- Monitors TCP or HTTP health and reports SSH, remote-service, tunnel, and app
  status separately.
- Can observe or control a configured remote user service before opening its
  local app.
- Opens healthy tunneled browser applications and keeps manager-owned windows
  synchronized across reconnect and computer resume.
- Delivers application notifications and supports a permission-based Local
  File Bridge for editing approved remote files locally.
- Imports safe text-only TOML tunnel bundles supplied by compatible apps.
- Stores configuration and machine-specific state in the current user's
  application-data directory, so the program folder can move safely.
- Verifies the platform archive and replaces only changed installed files when
  applying an update from the manager or tray.

## Quick Start

1. Check [What To Install](docs/requirements.md) for your system (usually
   nothing: OpenSSH is built in on current Windows, macOS and Linux desktops).
2. Download the archive for your operating system from
   [GitHub Releases](https://github.com/itechmate-uk/TunManager-dist/releases).
3. Verify it against the release `SHA256SUMS.txt`.
4. Extract it to a per-user application folder.
5. On Windows, run `tunnelm.exe`. Use `tunnelm-cli.exe` for console diagnostics.
6. Add an SSH profile, then add or import a tunnel for that profile.
7. Start the tunnel. TunManager uses normal OpenSSH keys first and asks for
   a password only when the SSH client reports that authentication is needed.

Windows provides the complete manager, tray, WebView, notifications,
authentication, remote-service, and Local File Bridge experience. Since
v0.1.56 Linux (amd64) and macOS 12 or later (Apple silicon and Intel) have the
manager window too, as the separate release "TunManager desktop VERSION"
(`tunnelm-desktop_VERSION_linux_amd64.tar.gz`,
`tunnelm-desktop_VERSION_macos_universal.zip`); see
[Platform Support](docs/platform-support.md). The `tunnelm_*` Linux and macOS
archives remain the command interface.

## Documentation

- [What To Install](docs/requirements.md)
- [Installation And Updates](docs/installation.md)
- [Getting Started](docs/getting-started.md)
- [SSH Authentication And Managed Keys](docs/ssh-authentication.md)
- [Opening A Terminal And Using Managed Keys Everywhere](docs/terminal-and-ssh-config.md)
- [Opening A Server In Your Programs (Open With: WinSCP, rclone, VS Code)](docs/open-with.md)
- [Tunnel Imports And Remote Services](docs/remote-services.md)
- [Notifications And Local File Bridge](docs/notifications-and-file-bridge.md)
- [Using TunManager As The Client For Your Tunnel App (for app developers)](docs/tunnel-app-integration.md)
- [Platform Support](docs/platform-support.md)
- [Unsigned Build Safety](docs/unsigned-builds.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Security Policy](SECURITY.md)

## Downloads And Verification

Each current GitHub Release uploads exactly five portable archives,
`SHA256SUMS.txt`, and a source-bound `manifest.json`.
The checked-in [`packages/v0.1.1`](packages/v0.1.1) directory is an older
reproducibility mirror; use GitHub Releases for current downloads.

Linux/macOS:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Windows PowerShell:

```powershell
Get-FileHash .\tunnelm_*.zip -Algorithm SHA256
```

Compare the printed hash with the matching line in `SHA256SUMS.txt`.

## Privacy Boundary

Published archives contain program files, licensing/security information, and
inert generic examples. They contain no credentials, private keys, server
addresses, usernames, local development paths, runtime configuration, logs,
bridge files, or notification state.

TunManager stores normal configuration and machine-specific state in the
current operating-system user's application-data directories. Updating or
moving a portable binary does not replace that data.

GitHub automatically adds “Source code” ZIP and tar links for every release
tag. They cannot be hidden and contain this public distribution repository,
not TunManager's private application source.

## License

TunManager preview binaries are currently free to use under the bundled
license. Application source code is not published in this distribution
repository.
