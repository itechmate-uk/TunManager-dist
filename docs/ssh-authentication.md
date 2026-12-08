# SSH Authentication And Managed Keys

## Authentication Order

TunManager first uses the current user's normal system OpenSSH setup:

- `~/.ssh/config` or the Windows OpenSSH equivalent;
- private keys and certificates;
- `ssh-agent`;
- `known_hosts`;
- `ProxyJump` and enterprise policy.

If OpenSSH reports that authentication is required, the desktop manager asks
for a password and retries. Connection refusal, DNS failure, or a stopped SSH
server does not trigger a misleading password prompt.

## Password Retention

- **One attempt:** use the password once, then discard it.
- **Current session:** retain only in TunManager process memory. This is
  the default.
- **OS credential vault:** persist only after successful authentication using
  Windows Credential Manager, macOS Keychain, or Linux Secret Service.

There is no plaintext-file fallback. Passwords never belong in `config.toml`,
command arguments, logs, or support bundles.

## Managed Key

After a successful password login, TunManager can offer to create a
dedicated Ed25519 key for the profile. It installs only the public key on the
remote account and verifies key-only login before changing the profile.

The key belongs to the current local OS user and profile. TunManager does
not overwrite default SSH keys, disable password login, or edit `sshd_config`.
It changes your OpenSSH config only if you choose **Auth... > Add managed key to
system SSH config** for the profile.

To use the managed key outside TunManager:
- **Terminal button:** opens the profile in a terminal, already signed in.
- **Auth... > Add managed key to system SSH config:** lets `ssh`, `scp` and VS
  Code use the key.
- **By hand:** the Authentication panel shows a profile-specific OpenSSH stanza.
  If a matching `Host` block already exists, add or update only `IdentityFile` and
  `IdentitiesOnly`; do not create a conflicting duplicate block.

See [Opening A Terminal And Using Managed Keys Everywhere](terminal-and-ssh-config.md).

## Key Protection

From version 0.1.65 a managed key is kept in the OS credential vault, not in
a key file, and reaches `ssh`, terminals and Open with programs through
TunManager's own SSH agent. Each profile has a **Security** button whose
colour says how its key is protected:

- **Red:** Standard, no passphrase. Anything that runs as you can read the
  vault and use the key.
- **Yellow:** Standard with a passphrase, asked once or at every connection.
- **Amber:** the key is in an SSH agent app (KeePassXC, Bitwarden, 1Password,
  Secretive on macOS, or any agent) that unlocks with a PIN or master
  password.
- **Green:** an agent app that unlocks with fingerprint, face, Windows Hello
  or Touch ID, or a key made on a FIDO2 USB security key (a touch at each
  connection; it can never be copied).

Moving a key into an agent app: TunManager checks each setup step, moves the
key (the server keeps the same key) or uses a new key made in the app, checks
a login through the app, and only then deletes its own copy. **Set the app to
lock after 2 minutes idle**: while it is unlocked, a program that runs as you
can ask it to use the key. On Windows, KeePassXC cannot ask before each use
(Windows' agent refuses such keys), so its lock and "Remove key from agent
when database is closed/locked" are what protect the key. A Start while the
app is closed or locked opens it and waits; TunManager never tries a login
without the key, so a locked app costs no failed login.

No method protects tunnels that are already open, and none replaces the
two-factor login of the apps you reach through a tunnel: turn that on in
each app.

## Tunnel-Only Accounts (Key Handoff)

Some accounts may only open tunnels and have no shell over SSH, for example a
supervised AgentW account. TunManager cannot install a key on such an
account by itself. The application behind the tunnel tells TunManager
what its session supports:

- If the application **offers a key handoff**, managed-key setup works as
  usual. TunManager creates the key on this computer and hands only the
  public key to the application through the tunnel. The application installs
  it, limited to tunnels, and TunManager verifies key-only login before
  switching the profile. The private key never leaves this computer. If the
  application says the key waits for approval, the profile keeps its password
  until you run key setup again after approval.
- If it does **not**, TunManager does not offer a dedicated key for that
  profile, and the Authentication panel shows the application's reason.

Removing the dedicated key from the Authentication panel asks the application
to remove it too.

Application developers: the endpoints and steps are in
[Using TunManager As The Client For Your Tunnel App](tunnel-app-integration.md).

## Shared Configurations

A shared/mounted tunnel TOML contains only portable tunnel definitions. Every
computer keeps authentication choices and managed private-key paths in its own
application-data directory. OS-vault secrets remain local to that computer.
