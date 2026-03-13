---
description: Mercle Anti Cheat
icon: gamepad-modern
---

# CS2 Community Servers

Cheaters with throw-away Steam accounts put a constant tax on volunteer server admins. Valve’s VAC and SteamID bans help, but new accounts cost almost nothing and arrive within minutes. By requiring every player to present a **human-verified token** at connect time, a server can turn account bans into **person bans.**

What we feel can be done here is to tie the user's community server account with a human ID.

**What changes for the player**

* **One-time verification -** From the in-game menu the player scans a QR code with mVault, completes a six-second face check, and approves the request.
* **Silent reuse -** On subsequent joins the desktop helper signs the server nonce locally—no camera, no phone unlock—until the token reaches its short expiry _T_.
* **Privacy intact -** Neither the server nor any plugin sees a face image. The payload is an opaque credential hash plus a block number; the only personally identifying field remains the player’s SteamID.

***

**Server-side integration**

A lightweight plugin (Lua or C++) intercepts `client_connect`:

```lua
local claims = VerifyJWT(token, JWKs_url)
if not claims or claims.expired then kick() end

local status = ChainAPI.status(claims.pubKey)
if status ~= "Active" then kick() end

if BanList.has(claims.cred_hash) then kick() end
```

* **JWT verification** uses the Auth Provider’s public JWK endpoint.
* **Chain status** is cached for a rolling window _Δ_; re-orgs shorter than that window are auto-patched.
* **Ban list** is a simple key–value store (SQLite or Redis) that maps `cred_hash` to reason and timestamp.

***

**Banning a player**

1. An admin types `/ban playername` or clicks the ban button in SourceTV.
2. The plugin extracts the player’s `cred_hash` and adds it to the shared ban list.
3. Propagation is instant: any other server in the same cluster reads the list on the next connection attempt.

> _Optionally_ the plugin can publish the ban list as an IPFS file or on-chain blob so third-party servers can subscribe without a central host.

***

**Operational impact**

Expected effects after Proof-of-Personhood is enforced:

| KPI                              | Before   | After                       |
| -------------------------------- | -------- | --------------------------- |
| **Repeat-ban incidents**         | frequent | rare to none                |
| **Average new-account lifetime** | hours    | minutes (until nonce check) |
| **Moderator hours / week**       | high     | significantly reduced       |

Admins measure success by watching the slope of “unique SteamIDs banned” flatten once the same person can’t re-enter under a fresh account.

***

**Privacy & UX considerations**

* **No biometrics on server -** The only value stored is an irreversible, cancelable template hash; even if leaked it cannot be linked back to a face without the phone-held salt and pepper.
* **Short-lived tokens -** Default TTL is _T_ seconds. If the user’s credential enters _Quarantine_ or _Revoked_ on chain, the next token refresh fails within that window.
* **Recovery path -** A locked-out user can recover by passing a fresh face scan on a new device and collecting guardian signatures—no human support ticket required.

***

A single JSON call, a short-lived token, and a plugin of fewer than 200 lines—those are the only additions a CS2 community cluster needs to make every ban stick to the human behind the keyboard, not just to the disposable Steam account on the screen.
