# Using TunManager As The Client For Your Tunnel App

This guide is for developers of web applications that people reach through an
SSH tunnel: a dashboard, an admin panel, an IDE in the browser, anything that
listens on the server and is opened on the person's computer through
`ssh -L`. TunManager can be the client for such an app. It opens and watches
the tunnel, shows the app in its own window, delivers the app's notifications,
and handles the SSH keys of the login, including logins that have no shell.

None of this is specific to one app. AgentW is the reference implementation
and uses every feature below, but any app can use them through the same plain
HTTP endpoints and the same page API.

Everything here is optional. An app that implements nothing still works as a
plain forwarded port: TunManager opens the tunnel and the app. Each feature you
add gives the person something more.

## Contents

- [How TunManager talks to your app](#how-tunmanager-talks-to-your-app)
- [Describing your tunnel (import file)](#describing-your-tunnel-import-file)
- [Health check](#health-check)
- [Capabilities: what your session supports](#capabilities-what-your-session-supports)
- [Events and notifications](#events-and-notifications)
- [The app window](#the-app-window)
- [App access token (window.TunManager)](#app-access-token-windowtunmanager)
- [Computer activity: locking your app when the person is away](#computer-activity-locking-your-app-when-the-person-is-away)
- [Keys for tunnel-only logins (key handoff)](#keys-for-tunnel-only-logins-key-handoff)
- [A new device's first key by a one-time code](#a-new-devices-first-key-by-a-one-time-code)
- [Replacing a key with the owner's approval (key swap)](#replacing-a-key-with-the-owners-approval-key-swap)
- [Local File Bridge: editing server files in local programs](#local-file-bridge-editing-server-files-in-local-programs)
- [Terminals and Open With](#terminals-and-open-with)
- [What TunManager does not do for your app](#what-tunmanager-does-not-do-for-your-app)
- [Checklist](#checklist)

## How TunManager Talks To Your App

- **Through the tunnel only.** Every request below goes from TunManager on the
  person's computer to the tunnel's local address
  (`http://127.0.0.1:LOCAL_PORT`), and through SSH to your app. Your app sees
  them as requests on its normal listener. TunManager opens no other
  connection to your server.
- **Paths on your app's origin.** The app-facing endpoints are fixed paths
  under `/api/tunnel-manager/` and `/api/health`, plus the URLs you give in
  the tunnel's settings (health, events, launch). The origin is the scheme,
  host and port of the tunnel's events URL, or of its browser launch URL when
  there is no events URL.
- **JSON.** Requests and answers are `application/json`. Answers are read up
  to 64 KiB (1 MiB for events and health).
- **Marked requests.** Requests that change something (keys) carry
  `X-Tunnel-Manager: 1`. A web page in a browser cannot send a custom header
  cross-site without a CORS preflight, so your app can refuse anything without
  it and must not allow it cross-site.
- **Errors.** Where an error answer is read, it has the form
  `{"error": {"code": "snake_case_code", "message": "Text for the person."}}`.
  TunManager shows your `message` to the person, so write it for them.
- **Placeholders.** URLs in the tunnel's settings may use `{local_host}` and
  `{local_port}`; the launch and events URLs may also use `{profile}` and
  `{tunnel}`. The health URL accepts only `{local_host}` and `{local_port}`.

## Describing Your Tunnel (Import File)

Instead of asking people to type the tunnel's settings, give them an import
file. It is TOML with `format = "tunnel-manager-tunnel"` (one tunnel) or
`format = "tunnel-manager-tunnels"` (several `[[tunnel]]` tables of the same
SSH login, imported all or none, at most 64, plus an optional `group` name).
TunManager previews and validates it before saving.

```toml
format = "tunnel-manager-tunnel"
version = 1
backend_id = "alice@example.com"   # must match the profile it is imported into
# host_keys = ["ssh-ed25519 AAAA..."]  # optional: pins the server's host keys
# tunnel_only_login = true             # optional: the login has no shell

[tunnel]
name = "my-app"
remote_host = "127.0.0.1"
remote_port = 8080
# remote_socket = "/run/user/1000/my-app.sock"  # instead of host and port

[tunnel.local]
bind_host = "127.0.0.1"
mode = "preferred"          # fixed, preferred or dynamic
preferred_port = 18080
port_min = 18080
port_max = 18180
on_conflict = "prompt"      # prompt, fail or auto_fallback
reuse_if_health_matches = true

[tunnel.health]
type = "http"               # none, tcp or http
url = "http://127.0.0.1:{local_port}/api/health"
expect_app_id = "my-app"
timeout = "10s"

[tunnel.launch]
type = "browser"
relaunch = "manual"

[tunnel.launch.browser]
url = "http://127.0.0.1:{local_port}/"
mode = "webview"            # TunManager's app window; or default, app

[tunnel.events]
enabled = true
url = "http://127.0.0.1:{local_port}/api/events"
poll_interval = "5s"

[tunnel.file_bridge]
enabled = false
helper_port = 0
```

An import file may not contain an `ssh_target`, `ssh_options`, passwords,
keys, a local executable to launch, a custom browser command or local
actions. The profile the person chose owns the SSH login; the file only
describes what runs behind it.

## Health Check

TunManager reports a tunnel as started only when your app answers through it,
and enables **Open App** only then.

**`type = "http"`:** `GET` the health URL. Healthy means:
- HTTP 2xx;
- a JSON body (any JSON object; up to 1 MiB);
- when `expect_app_id` is set: the body's `app_id` (or `app`) equals it;
- when `expect_profile_id` is set: the body's `profile_id` equals it.

```json
{"ok": true, "app_id": "my-app", "profile_id": "alice-main"}
```

A non-JSON body fails the check, even with HTTP 200. The timeout is the
tunnel's `timeout` (10 seconds by default). At start TunManager retries with a
growing pause (2 seconds by default, doubling up to 60) for at most 30 seconds;
an app that is not healthy by then fails the start.

**Identity.** `expect_app_id` and `expect_profile_id` also prove that a
listener already on the local port is your app for this person. Only then can
`reuse_if_health_matches` reuse that port instead of failing. Without them,
TunManager never adopts a listener it did not start.

**`type = "tcp"`** only checks that the port accepts a connection, and
**`none`** treats the established SSH forward as ready.

**`/api/health` is also used by name.** TunManager's app window and the
one-time code login request `GET /api/health` on your app's origin, whatever
the tunnel's health URL is (see [The app window](#the-app-window) and
[A new device's first key](#a-new-devices-first-key-by-a-one-time-code)).
Serve it, cheaply, without the app's own sign-in.

## Capabilities: What Your Session Supports

`GET /api/tunnel-manager/capabilities` tells TunManager what works for the
SSH login that carries the tunnel. Without it (HTTP 404) everything is allowed,
as for any server.

```json
{
  "version": 1,
  "app": {"name": "Example App"},
  "session": {"supervised": false},
  "features": {
    "events": true,
    "file_bridge": true,
    "remote_commands": false,
    "managed_key": false,
    "remote_service": false,
    "key_handoff": true,
    "key_swap": true
  },
  "reasons": {
    "remote_commands": "This login carries the app only: use your normal login for a terminal.",
    "managed_key": "Keys of this login are added by the app."
  }
}
```

`app.name` is optional (up to 40 characters). TunManager uses it in the key handoff and key swap messages, for
example "approve the new key in Example App"; without it they say "the app".

| Feature | When `false` | When `true` |
|---|---|---|
| `remote_commands` | No terminal and no supported Open With program for the profile; the login counts as tunnel-only. | Allowed (also when not mentioned). |
| `managed_key` | No key installed over SSH; the key handoff is used if offered, else key setup is refused with your reason. | Allowed (also when not mentioned). |
| `remote_service` | TunManager does not start, restart or stop the tunnel's remote service. | Allowed (also when not mentioned). |
| `key_handoff` | Not offered (also when not mentioned). | Your app installs public keys TunManager hands it. |
| `key_swap` | Not offered (also when not mentioned). | A key is replaced only after your app's owner approves it. |
| `events`, `file_bridge` | Read; nothing is turned off by them today. | |

Rules:
- **A feature you do not mention is available**, except `key_handoff` and
  `key_swap`, which are offered only when you say `true`.
- **`reasons`** holds the text shown when a feature is refused. Give one for
  every feature you set to `false`.
- **One profile is one SSH login.** If any app behind the profile's tunnels
  refuses a feature, the whole profile refuses it.
- **Tunnel-only logins.** TunManager marks the profile as a tunnel-only login
  when `remote_commands` is `false`, or when `managed_key` is `false` and
  `key_handoff` is `true`, and as a normal login when both
  `remote_commands` and `managed_key` are `true`. A tunnel-only login never
  gets a system SSH config entry, and all its key changes go through your app.
- **`key_handoff_logins`** (optional list of login names): other logins on the
  same server whose keys your app also installs. Profiles with those logins
  are marked tunnel-only too.
- Other fields are ignored, so you may add your own.

**When it is read:** with the events poll of each healthy tunnel, at most every
10 minutes, and before TunManager offers or runs key setup, removal or a key
change. A failed read keeps what was known. The request carries no token:
answer it without the app's own sign-in, and put nothing secret in it.

## Events And Notifications

TunManager can poll your app for events and show them as the computer's own
notifications, while the app is not open. Set the tunnel's events URL
(`[tunnel.events]`). It polls every `poll_interval` (5 seconds by default),
only while the tunnel is healthy and notifications are on for it, with a
5-second timeout per request.

### Per-consumer delivery (recommended)

Each TunManager installation has a stable consumer id (`tm_` followed by hex).
With it your app can deliver each event once per computer, and know which
computer has shown it.

**1. Consume:** `POST EVENTS_URL`

```json
{"action": "consume", "consumer_id": "tm_3f9c…", "limit": 100, "delivery_mode": "per-consumer-v1"}
```

Answer:

```json
{
  "delivery_mode": "per-consumer-v1",
  "consumer_id": "tm_3f9c…",
  "baseline": false,
  "events": [
    {
      "id": "evt_0192",
      "severity": "warning",
      "title": "Backup finished with warnings",
      "message": "3 files were skipped.",
      "created_at": "2026-12-08T10:15:02Z",
      "url": "/backups/0192"
    }
  ]
}
```

- `delivery_mode` and `consumer_id` must echo the request, or TunManager
  treats the endpoint as not supporting this mode.
- `baseline: true` means "first contact; these are history". TunManager
  shows none of them and acknowledges none, so do not send old events as
  new: answer the first consume of a consumer with `baseline: true` and only
  then start delivering what happens after.
- `acknowledged` (optional): if your app marks events delivered as it sends
  them, set it to the number of events in the answer. TunManager then sends
  no acknowledgement. Any other non-zero number is an error.

**2. Acknowledge:** `POST EVENTS_URL`

```json
{"action": "ack", "consumer_id": "tm_3f9c…", "event_ids": ["evt_0192"]}
```

Answer: `{"acknowledged": 1, "consumer_id": "tm_3f9c…"}`. The count must equal
the number of ids sent, and `consumer_id` must echo the request. TunManager
acknowledges every event it handled: shown, held back by the person's
notification settings, or too old to show, so none is offered again.

### Cursor polling (fallback)

If the consume request answers 404, 405 or 501, or its answer lacks the
matching `delivery_mode` and `consumer_id`, TunManager polls instead:
`GET EVENTS_URL?cursor=CURSOR` (no `cursor` on the first poll).

```json
{"events": [ … ], "next_cursor": "c_4711", "generation": "g_20261208"}
```

- The first poll (no cursor) only records the position: nothing is shown.
- `next_cursor` is sent back on the next poll.
- When `generation` changes (your event store was reset), TunManager starts
  over without a cursor and shows only events created after its previous poll.
- The last 256 event ids are remembered to skip duplicates.
- Nothing is acknowledged in this mode.

### Event fields

| Field | Use |
|---|---|
| `id` | **Required**, unique and stable. An event without one is an error. |
| `created_at` | **Required** for a notification: RFC 3339. Events older than 3 minutes, or without a valid time, are not shown. |
| `severity` | `error` (also `critical`, `fatal`), `warning` (`warn`), `debug` (`trace`), anything else is `info`. Compared with the tunnel's minimum severity. |
| `title`, `message` | The notification's text. |
| `url` | Optional relative URL in your app (for example `/jobs/42`); offered in TunManager's Events view. |
| `actions` | Optional `[{"id", "label", "kind": "url", "target": "/relative/url"}]`; only `kind: "url"` is used. |
| `type`, `resource_id`, `action`, `data` | Passed through; not shown. |

URLs must be relative to your app. An absolute URL, or one that would leave
the app's origin, is dropped.

### When notifications are not shown

The person decides: minimum severity, quiet hours, mute, sound. TunManager
also shows nothing while the computer is locked or nobody used it for 5
minutes, and drops a notification that waited more than 45 seconds. Events
are not lost by this: they remain in your app. Keep your own list or bell for
them; TunManager's popups are for what happens now.

### Protecting the events URL

An events URL that needs your app's sign-in answers TunManager with 401,
because TunManager's requests carry none of the app's cookies. Use an
[app access token](#app-access-token-windowtunmanager).

## The App Window

With `mode = "webview"` in `[tunnel.launch.browser]`, **Open App** shows your
app in TunManager's own window (WebView2 on Windows, WebKit on Linux and
macOS) instead of a browser tab. Only this window gives your pages
`window.TunManager`. What it does for your app:

- **Shows the launch URL's path first.** The first page of a new window is the
  launch URL's path and query; later reloads keep whatever the app shows.
- **New windows.** `window.open` and `target="_blank"` links to your own app
  open another TunManager app window; links to other sites open in the
  person's browser.
- **Downloads.** Links with a `download` attribute (clicked or `click()`ed by
  script, including `blob:` and `data:` URLs) and navigations answered with
  `Content-Disposition: attachment` are saved in the person's Downloads folder
  by TunManager, with its own notice. A `fetch` your script reads itself keeps
  its response.
- **Cookies.** On Linux and macOS TunManager keeps your app's cookies for the
  window (the web view itself would not). `HttpOnly` cookies stay hidden from
  scripts, as in a browser. Session cookies end with the window; cookies with
  an expiry are kept between windows in a file only the person can read.
- **WebSockets** to your own app work as usual.
- **Server-sent events.** On Windows the web view receives a response only
  when it ends, so TunManager delivers an event stream in complete chunks and
  lets `EventSource` reconnect at once. Send event `id:` lines and honour
  `Last-Event-ID`, so a reconnection continues where it stopped.
- **While the tunnel is down** a page load shows a waiting page that reloads
  every two seconds; other requests get HTTP 502.
- **Reconnect signal.** The window requests `GET /api/health` every 5 seconds
  while visible, and at once after the computer resumes or its network
  changes. When it answers 2xx again after a failure, the window dispatches a
  `tunnelm:tunnel-restored` event (detail `{reason, targetOrigin}`) and an
  `online` event on `window`, at most once per 3 seconds. Listen for them to
  reload your data or reconnect your streams. TunManager does not reload your
  page.

**Reserved paths.** Requests to `/__tunnelm/app-token`, `/__tunnelm/activity`,
`/__tunnelm/cookie` and `/__tunnelm/download` are answered by the window and
never reach your app. Do not use paths under `/__tunnelm/`.

**Origin.** In the window your page's origin is the web view's own
(`http://wails.localhost` on Windows, `wails://wails` on Linux and macOS), not
`http://127.0.0.1:PORT`. Requests reach your app with the tunnel's address
as the host. If your app checks `Origin` on requests from its pages, accept
these origins only when the request arrived through the tunnel.

## App Access Token (window.TunManager)

TunManager's background requests to your events URL carry no cookies. If your
events URL needs a sign-in, your page hands TunManager a token, and TunManager
sends it on those requests.

```js
const tm = window.TunManager;
if (tm && typeof tm.setAppToken === "function") {
  // after the person signed in or unlocked the app:
  const result = await tm.setAppToken(token);   // {ok: true} or {ok: false, error}
  const has = await tm.hasAppToken();           // true or false; never the token
  // when the person signs out:
  await tm.clearAppToken();                     // {ok: true} or {ok: false}
}
```

- The token is 1 to 512 printable ASCII characters (0x20 to 0x7E), without a
  space at either end. TunManager does not read it.
- It is stored in the computer's OS credential vault, one per profile and
  tunnel, and sent only to that tunnel's events URL (same scheme, host, port
  and path), on the consume, poll and acknowledgement requests, as:

  ```
  Authorization: Bearer TOKEN
  X-Tunnel-Manager: 1
  ```

  No redirect is followed. The capabilities, health and key requests get no
  token. TunManager never logs it, shows it or puts it in a URL.
- **On 401** from the events URL TunManager deletes the token, pauses that
  tunnel's notifications and tells the person to open the app once. Polling
  resumes when your page calls `setAppToken` again.
- Make the token able to read events only, and revocable.
- All calls return a Promise that never rejects. They work only in your
  top-level page in TunManager's app window: in a frame, or in a window
  TunManager did not open, they answer `{ok: false}`. The object is frozen
  and is present before your own scripts run.
- Normal browsers have no `window.TunManager`. Detect the function; do not
  rely on the user agent. `window.TunManager.version` is 2.

## Computer Activity: Locking Your App When The Person Is Away

Your page can ask TunManager how long nobody has used the computer and whether
its screen is locked, on every platform and without a permission prompt. Use
it to lock your app when the person walks away.

```js
const tm = window.TunManager;
if (tm && typeof tm.activity === "function") {
  const now = await tm.activity(300);
  // {state: "active" | "idle" | "locked" | "unknown",
  //  idle_seconds, screen_locked, source, since}
  const id = tm.onActivity(300, (a) => {
    if (a.state === "idle" || a.state === "locked") lockMyApp();
  });
  // later: tm.offActivity(id);
}
```

- `state` is `locked` while the screen is locked, else `idle` after the
  threshold without any input on the computer, else `active`; `unknown` when
  TunManager cannot tell or the person turned sharing off in TunManager's
  settings (then `source` is `disabled`).
- `idle_seconds` and `screen_locked` may be `null`; `since` is in
  milliseconds since the epoch, or `null`.
- Thresholds are in seconds: at least 60, at most one week.
- `onActivity` calls back on each change against its threshold (screen lock
  and unlock within about 2 seconds), not for the state at the time of the
  call: use `activity()` for that, and again on `visibilitychange`.
- When `state` is `unknown`, fall back to your own idea of activity (input in
  your page, visibility).

Only the state is shared: never which program is used, keys or pointer
positions. A program running as the person can fake input, so treat this as a
privacy screen, not as protection against malware. TunManager's own lock
locks TunManager's window, not your app: your app must lock itself.

## Keys For Tunnel-Only Logins (Key Handoff)

Some logins exist only to carry your app's tunnel: they have no shell
(`ForceCommand`, `nologin`, a restricted key). TunManager cannot install its
key on such a login over SSH. If your app can, it offers the **key handoff**:
set `managed_key: false` and `key_handoff: true` in the capabilities.

**What happens:**
1. TunManager makes a dedicated Ed25519 key on the person's computer (or
   reuses the profile's).
2. It posts only the public key to your app, through the running tunnel.
3. Your app installs it for the login that carries the tunnel, limited to
   what that login may do.
4. TunManager checks a key-only login. A login without a shell cannot run a
   command, so any ssh exit status except ssh's own 255 counts as success;
   255 (key refused, host unreachable) fails setup.
5. Only then does the profile switch to the key. The private key never leaves
   the computer.

### Install: `POST /api/tunnel-manager/ssh-key`

Headers: `Content-Type: application/json`, `X-Tunnel-Manager: 1`.

```json
{
  "version": 1,
  "public_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA… tunnel-manager:DEVICE:PROFILE",
  "fingerprint": "SHA256:…",
  "comment": "tunnel-manager PROFILE on DEVICE",
  "profile": "PROFILE",
  "device": "DEVICE"
}
```

`profile` and `device` are labels for display (the profile's name, or its
`login@host`; the computer's host name). Never install a key for a login
named in the body.

| Answer (any 2xx) | TunManager |
|---|---|
| `{"status": "installed", "fingerprint", "login", "message"}` | Checks a key-only login and switches the profile. |
| `{"status": "already-installed", …}` | The same. Answer this for a key you already have, so a second run checks instead of failing. |
| `{"status": "pending", "message"}` | Keeps the profile's current sign-in and tells the person the key waits for approval; running setup again reuses the same key. |
| 4xx/5xx `{"error": {"code", "message"}}` | Setup fails with your message. |

### Remove: `POST /api/tunnel-manager/ssh-key/remove`

Same headers and body (`public_key`, `fingerprint`). Used when the person
removes the dedicated key in TunManager, and for the old key after a key
change when your app does not offer `key_swap`. On 2xx with a JSON object (for
example `{"status": "removed", "fingerprint": "SHA256:…"}`) TunManager deletes
its local key; on an error it keeps it and shows your message. You may refuse
removal (for example when any device's key could otherwise remove the others')
and offer the key swap instead.

### What your app must do

- **Install the key for the session's own login**, the SSH login whose tunnel
  carries the request.
- **Validate the key:** exactly one OpenSSH public key line, no options, a
  known type.
- **Limit it** to what the login allows; for a tunnel-only login,
  forwarding only (for example `restrict,port-forwarding` or a `permitopen`
  to your app).
- **Refuse requests without `X-Tunnel-Manager: 1`** or with another content
  type, and send no CORS headers that would allow them cross-site.
- **Decide who may add keys.** A request through the tunnel proves only that
  its sender can already log in. If a key must not be added by any holder of a
  working login, answer `pending` and let your app's owner approve it, or use
  the key swap.

## A New Device's First Key By A One-Time Code

A new computer has no key for a tunnel-only login, so its first Start fails.
If your server lets that login sign in with a one-time code
(`keyboard-interactive`), TunManager offers it:

1. When ssh's failure shows `keyboard-interactive`, and the profile has no
   key and no password, TunManager asks the person for the code.
2. It opens a temporary forward of the profile's first tunnel on a free
   loopback port, signing in with the code only (one attempt).
3. It waits up to 30 seconds for `GET /api/health` to answer below 500.
4. It posts the profile's new public key to
   `/api/tunnel-manager/ssh-key` on that port, as above (without reading the
   capabilities first, with `profile` set to `login@host`), checks a key-only
   login, saves the key and closes the temporary forward. The next Start uses
   the key.

Your server issues the codes and decides what a code login may do. Accept a
key after a code login only for a short time and only once per code, so a
device's own key cannot add more keys later.

## Replacing A Key With The Owner's Approval (Key Swap)

When the person changes how a tunnel-only profile's key is protected (a new
key in the OS vault, a USB security key, an SSH agent app), the profile gets a
new key. With `key_swap: true` the new key replaces the old one only after
your app's owner approves it in your app. The old key keeps working until the
new one is proven.

**Before the request** TunManager restarts the tunnel (or starts it, and stops
it again at the end), so the swap is asked for over a login made with the old
key moments before. Your app may require that, if it can tell which SSH
session carried the request.

**1. Ask:** `POST /api/tunnel-manager/ssh-key`, the install request above with
one more field:

```json
{"version": 1, "public_key": "ssh-ed25519 AAAA… tunnel-manager:DEVICE:PROFILE", "fingerprint": "SHA256:NEW…",
 "comment": "tunnel-manager PROFILE on DEVICE", "profile": "PROFILE", "device": "DEVICE",
 "replaces": "SHA256:OLD…"}
```

Answer:

```json
{
  "status": "pending",
  "swap_id": "swap_0123456789abcdef",
  "fingerprint": "SHA256:NEW…",
  "replaces": "SHA256:OLD…",
  "login": "alice-tunnel",
  "expires_at": "2026-12-08T10:25:00Z",
  "finish_by": "2026-12-08T10:40:00Z",
  "message": "Approve the key swap in the app window (until 10:25 UTC)."
}
```

`pending` without a `swap_id` fails the change. `installed` or
`already-installed` is taken as done without a swap.

**2. The owner approves in your app.** TunManager shows a notification and
brings the profile's app window forward (or opens one), so your approval
prompt is in front of the person. Show the swap only in an authenticated,
unlocked session of your app's owner, with both fingerprints and the device.

**3. TunManager follows the swap:** `POST /api/tunnel-manager/ssh-key/swap`,
same headers, every 3 seconds:

```json
{"version": 1, "swap_id": "swap_0123456789abcdef", "action": "status"}
```

Answer with the same shape as above. TunManager reads `status`:

| `status` | TunManager |
|---|---|
| `pending` | Asks again in 3 seconds. |
| `approved` | Goes on. Your app has added the new key and kept the old one. |
| `denied` | Stops: nothing changed. |
| `expired` | Stops: not approved in time. |
| anything else | Stops and shows the status. |
| HTTP 4xx | Stops with your message. |
| HTTP 5xx or no answer | Asks again (the tunnel or the app blinked). |

TunManager waits at most 11 minutes, or until 30 seconds after your
`expires_at` if that is earlier; then it sends `cancel` and stops. Keep a
swap pending for about 10 minutes.

**4. TunManager checks a login with the new key.**

**5. Finish or cancel,** same endpoint:
- the check passed: `{"version": 1, "swap_id": "…", "action": "finish"}`, up
  to 3 tries. Remove the old key. If finishing fails, TunManager tells the
  person to remove the old key in your app;
- the check failed: `{"version": 1, "swap_id": "…", "action": "cancel"}`.
  Remove the new key; the profile keeps the old one.

**Your app's duties for a swap:**
- approving happens only in your app's own authenticated session, never by a
  request through the tunnel;
- on approval, add the new key with the same limits as the old one and keep
  the old one;
- on `finish` remove the old key, on `cancel` the new one;
- if `finish` does not come within a set time after approval (`finish_by`),
  remove the new key yourself, so an unchecked key does not stay;
- refuse a second swap of the same key while one is open, with 409 and
  `{"error": {"code": "swap_in_progress", "message": "…"}}`;
- answer later states as you like (`finished`, `cancelled`, `rolled-back`):
  TunManager only acts on those in the table.

## Local File Bridge: Editing Server Files In Local Programs

The Local File Bridge lets your app open a server file in a program on the
person's computer (an editor, an office suite) and save it back, without your
app learning anything about the computer's files or programs.

**Setup:** the tunnel's `[tunnel.file_bridge]` has `enabled = true` and a
`helper_port`. TunManager then listens on `http://127.0.0.1:HELPER_PORT`
(loopback only). Your app's page calls it directly from the browser or app
window; it allows CORS only from loopback, `localhost` and the app window's
origins. Request bodies are JSON and unknown fields are refused.

**Identifiers** in every request: `profile_id` (the profile's name, id or
`login@host`), `tunnel_id` (the tunnel's name) and `server_id` (your label for
the server, shown to the person).

**1. Pair once:** `POST /pair`
`{"profile_id", "tunnel_id", "server_id", "origin", "display_name", "nonce"}`.
TunManager asks the person whether to allow your app. Answer:
`{"ok", "pairing_id", "status", "expires_at", "app_token"}` with `status`
`pending_user_approval`, `approved` (then `app_token` is set), `denied` or
`revoked`. Send the same request again to learn the decision; a pending
request expires after 10 minutes, an approved token after 30 days. Send
`Authorization: Bearer APP_TOKEN` on every other request.

**2. Ask for a folder or file:** `POST /roots/request-approval`
`{"profile_id", "tunnel_id", "server_id", "remote_root", "requested_file_path", "label", "scope": "project" | "file", "provider"}`.
TunManager asks the person to allow the project folder, this file only, or
nothing. Answer `{"ok": true, "manager_id", "permission_id", "root"}` or
`{"ok": false, "cancelled": true}`.

**3. Open:** `POST /edit/open` with `remote_project_root`,
`remote_file_path`, `display_name`, `provider`, `open_mode` (from
`POST /edit/open-modes`), `client_session_id`, `auto_upload`, and either
`inline_bytes` or the URLs below. Answer
`{"job_id", "local_path", "status", "reused"}`. In the same
`client_session_id` the same working copy is reopened; a new session gets a
fresh copy.

**Your file endpoints** (called by TunManager, not by your page):
- `download_url`, `GET` → `{"metadata": {"mtime", "hash", "size"}, "content_base64"}`;
- `metadata_url`, `GET` → `{"metadata": {…}}`;
- `upload_url`, `POST`
  `{"path", "content_base64", "original_hash", "overwrite"}` →
  `{"ok", "conflict", "message", "metadata"}`. Answer 409 or
  `"conflict": true` when the file changed since it was opened. A conflict
  copy is `POST`ed to the same URL with `"operation": "conflict_copy"`,
  `"destination_path"` and `"create_only": true`.

TunManager sends no credentials to these URLs. Put a short-lived,
single-file token in each URL and check it. URLs on the app window's own
origin are sent to the tunnel's local address.

**Other calls** (all with the bearer token): `GET /edit/jobs`,
`GET /edit/status/JOB_ID`, `POST /edit/upload` (`overwrite: true` is refused:
overwriting a changed file needs the person's confirmation in TunManager),
`/edit/set-policy`, `/edit/stop-watching`, `/edit/discard`,
`/edit/delete-local`, `/edit/reveal-local`, `/edit/open-local`, `GET /roots`,
`POST /permissions/resume` (a new token for a file permission granted
earlier), and `GET /health`
(`{"ok", "service": "tunnelm-file-bridge", "manager_id", "file_bridge"}`).

## Terminals And Open With

TunManager's **Terminal** button and **Open with** menu (WinSCP, rclone, VS
Code, the file manager, linked programs) use the profile's SSH login directly,
not your app. Your app influences them only through its capabilities: with
`remote_commands: false` TunManager does not open a terminal and refuses the
supported programs with your reason; a linked program still opens, because it
receives only the server's address. Tell people to use a normal login for
those.

## What TunManager Does Not Do For Your App

TunManager is a client on the person's computer. It does not replace your
app's security, and it cannot see your server. Your app keeps these duties:

- **Your own sign-in and second factor.** The SSH login gets a person to your
  app; it does not tell your app who is in front of the screen. Use your own
  PIN, password or two-factor login, and lock the app on idle.
- **Authenticating approvals.** Pairings, pending keys and key swaps must be
  approved in your app by an authenticated owner. A request that arrives
  through the tunnel proves only that its sender can log in with some key the
  login accepts.
- **Keeping `authorized_keys`.** Your app installs, limits and removes keys
  for its logins, keeps the list correct, removes keys when a swap is
  cancelled or not finished, and decides how many keys a login may have.
- **Server-side access control.** Which login may reach which app, forced
  commands, `restrict`, `permitopen`, the SSH server's own settings and
  logs.
- **Event delivery and history.** TunManager shows only recent events and
  drops what the person missed; your app keeps the full list.
- **Token handling.** Your app issues, scopes, expires and revokes app access
  tokens and file bridge URL tokens.
- **The local port.** While a tunnel runs, other programs of the same person
  on that computer can connect to its local port. Your app must not treat
  every request on the tunnel as trusted beyond what its own sign-in allows.
- **Other computers.** TunManager acts only on the computer it runs on and
  knows nothing about the person's other devices.

## Checklist

To support TunManager, your app must:

1. Serve `GET /api/health` with HTTP 200 and a small JSON object, including
   `app_id`, without your sign-in.
2. Provide an import file (`tunnel-manager-tunnel`) with health, launch and
   events settings, so nobody types them.
3. Serve `GET /api/tunnel-manager/capabilities` if anything does not work for
   some logins (no shell, no remote service), with a reason for each `false`.
4. For notifications: implement the per-consumer `consume` and `ack` actions
   on your events URL, with a stable `id` and an RFC 3339 `created_at` on
   every event, and `baseline: true` on a consumer's first contact.
5. If your events URL needs a sign-in: hand TunManager a read-only token with
   `window.TunManager.setAppToken` after sign-in, clear it at sign-out, and
   answer 401 when it is no longer valid.
6. In the app window: listen for `tunnelm:tunnel-restored`, do not use paths
   under `/__tunnelm/`, and use `download` links or attachment responses for
   files.
7. Lock yourself when `window.TunManager.activity` says `idle` or `locked`,
   with your own fallback when it says `unknown`.
8. For tunnel-only logins: offer `key_handoff`, install keys only for the
   session's own login with forwarding-only limits, check
   `X-Tunnel-Manager: 1`, answer `already-installed` for known keys.
9. To protect key changes: offer `key_swap`, approve only in your
   authenticated owner session, keep the old key until `finish`, roll back an
   unfinished swap.
10. For local editing: implement the file endpoints with per-file tokens and
    conflict answers.

AgentW implements all of the above and is the reference for this contract.
