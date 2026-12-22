# Your Manager: Project Plan

> Date: 2026-12-21 · Status: Draft (design phase, no code written yet)

This document collects everything discussed so far in one place: PC/phone monitoring, the Feature Store, the mobile companion, the PDF reader, Money management and Alarm management.

---

## 1. Goal and core principles

**Your Manager** is a **local-first personal ecosystem**. The PC version is written in Rust, the mobile version in Flutter (with Kotlin inside).

- At first the core app contains only **Monitoring** (PC + phone).
- Users add the other features (Money, Alarm, PDF …) themselves from the **Feature Store** page (§3.1).
- Users get a notification when a new version is released.

| Principle | Meaning |
|---|---|
| Local-first | All data stays on the user's own device, in SQLite. There is no cloud DB. The only outbound traffic is reading the update manifest and running a speed test; no user data ever leaves the device |
| Lightweight | PC service: CPU < 1%, RAM < 100MB. The core install is small; heavy parts ship only with the module that needs them |
| Modular | Every feature is a separate module with its own DB. It can be added, enabled or disabled from the Feature Store |
| Safe automation | Never do anything irreversible on its own |
| Privacy | Never record keystrokes, take screenshots or do hidden tracking |
| Plain language | Not "SMART attr 05 high" but "Your hard disk shows signs of failing, back up now" |

---

## 2. Technology stack

### PC (Rust)

| Job | Crate / tool |
|---|---|
| Async runtime | `tokio` |
| CPU, RAM, disk, network, processes | `sysinfo` |
| Deeper Windows info (Event Log, Services, Defender, Firewall) | `windows`, `wmi` |
| Windows Service | `windows-service` |
| SQLite | `rusqlite` (`bundled` feature) |
| DB encryption (Money) | SQLCipher (`rusqlite`'s `bundled-sqlcipher` feature) |
| Service ↔ UI IPC | `interprocess` (Named Pipe / Unix socket) |
| Mobile API | `axum` (REST + WebSocket) or `tonic` (gRPC) |
| TLS | `rustls` |
| Pairing crypto | `x25519-dalek` + `chacha20poly1305` (or `ring`) |
| Money arithmetic | `i64` (in paisa) or `rust_decimal` |
| Logging / config | `tracing`, `serde` + `toml` |
| Desktop UI | **Tauri 2** + **Svelte 5** + TypeScript + Vite |
| Charts (PC) | `uPlot` for live graphs, ECharts for history charts |
| PDF (PC) | `pdf.js` inside Tauri (easy path), or `pdfium-render` |
| Temperature / fans | LibreHardwareMonitor sidecar (.NET helper exe) |
| S.M.A.R.T. | `smartctl` (smartmontools) sidecar |

### Mobile (Flutter + Kotlin)

| Job | Package |
|---|---|
| Talking to the PC | `web_socket_channel` / `grpc` + `protobuf` |
| QR scan | `mobile_scanner` |
| Fingerprint / PIN | `local_auth` |
| Secret keys | `flutter_secure_storage` |
| Charts | `fl_chart` |
| Local DB | `drift` (`sqlcipher_flutter_libs` when encryption is needed) |
| PDF | `pdfrx` |
| Notifications | `flutter_local_notifications` |
| Shared Rust code (crypto, sync) | `flutter_rust_bridge` |
| Phone's own monitoring, exact alarms | Kotlin platform channel (`UsageStatsManager`, `NetworkStatsManager`, `AlarmManager`, Foreground Service) |

### Contract between the two sides

```
proto/  (or JSON schema)  ← single source of truth
   ├──► Rust   (tonic-build / prost)
   └──► Dart   (protoc-gen-dart)
```

---

## 3. Architecture

### PC

```
┌──────────────────────────┐      Named Pipe       ┌───────────────────────────────┐
│ Tauri UI (normal user)    │ ◄───────────────────► │ Core Service (SYSTEM/admin)    │
│ Dashboard + Tray + Widget │                       │  settings, scheduler,          │
│ + Feature Store page      │                       │  notification, event bus,      │
└──────────────────────────┘                       │  module manager, updater       │
                                                    └───┬─────────┬─────────┬───────┘
┌──────────────────────────┐      Named Pipe           │ Named Pipe (one per module)
│ Remote Gateway (low priv) │ ◄──── Core ────►     ┌────▼─────┐ ┌─▼───────┐ ┌▼────────┐
│ TLS, device token,        │                       │mod-monitor│ │mod-money│ │mod-alarm│ …
│ command whitelist         │                       │ .exe      │ │ .exe    │ │ .exe    │
└────────────▲─────────────┘                       └────┬─────┘ └─┬───────┘ └┬────────┘
             │ LAN / Tailscale / (later) Relay            │         │          │
     ┌───────┴────────┐                             monitor.db  money.db(enc) alarm.db
     │ Mobile (Flutter)│
     └────────────────┘      Sidecars (only with mod-monitor): LHM (temp/fan), smartctl
```

Why separate processes:

- **Service** runs as admin (needed for temperature and S.M.A.R.T.) and keeps running when the UI is closed. It holds no features itself; it only runs and supervises modules.
- **Each module is its own `.exe`**, downloaded when needed. If one module crashes, the core and the other modules keep running. Rust `.dll` plugins were rejected because Rust has no stable ABI.
- **UI** runs as a normal user. If it crashes, data collection does not stop. Each module ships its own UI bundle, which the UI adds to the sidebar.
- **Gateway** is the only part exposed to the network, and it has low privileges. Even if it is hacked, it can only send whitelisted commands.

### Mobile

**Android only.** There will be no iOS version.

One Flutter app. The base app contains only the core + Monitoring. Other modules are downloaded through **Play Feature Delivery** only when the user asks for them from the Store page; the app size grows only then.

```
Base app (installed from Play Store)
 ├─ "This Phone"     ← the phone's own monitoring (Kotlin plugin)
 ├─ "My PCs"         ← companion: pairing, live dashboard, alerts, control
 └─ Feature Store    ← download/remove modules, new-version news

On-demand feature modules (downloaded when requested)
 ├─ Money            ← own local DB (SQLCipher) + sync with PC
 ├─ Alarm            ← local DB + sync, AlarmManager
 └─ PDF              ← PDFium (pdfrx), only bookmarks/last page synced
```

How:

- Dart code and assets: Flutter **deferred components** (`loadLibrary()`).
- Native parts (PDFium, SQLCipher, Kotlin code): an Android **dynamic feature module** in Kotlin, installed with `SplitInstallManager`, then `SplitCompat` + `System.loadLibrary`.
- Flutter plugins cannot live inside a deferred component. So a module's native work goes through its own Kotlin platform channel; any third-party plugin ends up in the base app and adds to its size. Each module's spec decides which plugins go into the base.
- Constraint: this only works for apps installed from the Play Store, not a sideloaded APK. Local testing needs `bundletool` (`--local-testing`).

### 3.1 Feature Store and updates

**What it does:** shows which features exist, lets the user add/enable/disable them, and sends a notification when a new version is out.

**Manifest:** a static `manifest.json` (on GitHub Releases, later on our own server). The app only reads it and sends no user data.

```json
{
  "core": { "version": "1.3.0", "min_os": "win10", "notes": "..." },
  "modules": [
    {
      "id": "money",
      "name": "Money",
      "version": "1.2.0",
      "min_core": "1.2.0",
      "pc": { "url": "https://.../mod-money-1.2.0.zip", "sha256": "...", "size": 4200000 },
      "notes": "Added budgets"
    }
  ]
}
```

| | PC | Android |
|---|---|---|
| Add a feature | Download the module zip from the Store → verify sha256 + signature → place it in `modules/` → core starts it | Download the feature module from the Store page via `SplitInstallManager` (from Play Store), then enable it |
| Remove a feature | Stop the module → delete its files (DB is kept) | `deferredUninstall` (Play removes it later, DB is kept) |
| Check for updates | Reads the manifest once a day | Play Store in-app update API + manifest (to show notes) |
| Notification | Tray toast: "Money v1.2 is available" | Local notification |
| Install an update | When the user presses "Update": stop module → install new version → start. Roll back to the previous version on failure | Whole-app update through Play Store; installed feature modules update with it |

**Rules:**

- No update ever installs by itself. It only notifies; it installs when the user presses the button.
- Module zips are signed. If the signature does not match, it is not installed.
- If a module's `min_core` is higher than the core's version, the core must be updated first.
- Removing a module does not delete its DB. The data is deleted only if the user separately chooses "also delete data" (with confirmation).
- Without internet, the Store shows only installed modules. Everything else keeps working as before.

---

## 4. Repo layout (proposed monorepo)

```
your-manager/
├── docs/                  ← this plan, specs, decisions
├── proto/                 ← API contract
├── pc/                    ← Cargo workspace
│   ├── crates/
│   │   ├── core/          ← settings, scheduler, notification, event bus, sync engine
│   │   ├── storage/       ← SQLite helpers, migration, retention
│   │   ├── crypto/        ← pairing, encryption, module signatures (also on mobile via flutter_rust_bridge)
│   │   ├── module-sdk/    ← module ↔ core IPC contract, used by every module
│   │   ├── mod-monitor/   ← separate binary
│   │   ├── mod-alarm/     ← separate binary
│   │   ├── mod-money/     ← separate binary
│   │   ├── mod-pdf/       ← separate binary
│   │   ├── service/       ← main binary (Windows Service): module manager, updater
│   │   └── gateway/       ← mobile API binary
│   ├── sidecars/          ← LHM helper, smartctl wrapper (ship with mod-monitor)
│   └── ui/                ← Tauri app (shell + Feature Store; module UIs are separate bundles)
├── release/               ← scripts to build manifest.json and sign module zips
└── mobile/                ← one Flutter app, Android only (base + one dynamic feature module per module)
```

- **PC:** each module is released as its own zip (`.exe` + UI bundle + any sidecars it needs). The core installer contains only the service, the UI shell and the gateway.
- **Mobile:** released to the Play Store as an AAB. The base holds the core + Monitoring; every other module is a separate on-demand feature module.

---

## 5. Module: PC Monitor

### 5.1 What it monitors

🟢 = MVP · 🟡 = second stage · 🔵 = later

**Live (dashboard)**

- 🟢 CPU usage (total + per core), clock speed, temperature
- 🟢 RAM (used/free/cached)
- 🟢 Disk space (per drive), read/write speed
- 🟢 Network upload/download
- 🟡 GPU usage, VRAM, temperature · Fan RPM · Battery health/cycles · Ping
- 🔵 Power (watts), motherboard voltages

**Network and router**

- 🟡 Internet speed test (download, upload, ping, jitter): on demand or on a schedule (e.g. once a day). Uses Cloudflare speed test or M-Lab NDT7 servers. Results go to `speed_tests`, with a history graph. Never runs automatically on a metered connection
- 🟡 Router info: default gateway IP, the router's MAC address and maker (from the MAC's OUI, using an offline list), model name if UPnP/SSDP is enabled; on WiFi also SSID, signal strength, band (2.4/5/6 GHz) and link speed (Windows WLAN API)
- 🟡 Number of devices on the network: ARP/ping scan of the local subnet, listing each device (IP, MAC, maker, hostname when available) with when it was first and last seen. This counts devices, not people (one person's phone + laptop = 2). The user can name each device
- 🔵 Alert when a new, unknown device joins the network
- Limit: without the router's admin login there is no way to read the router's own client list or other devices' data usage. The app will never ask for the router password or log in to the router

**Processes and system**

- 🟢 Process list (sortable), kill a process after confirmation
- 🟡 Detect "Not responding" apps · Network usage per app · Startup manager · Start/stop services
- 🟡 Crash/BSOD logs in plain language · Event Log errors · Restart reminder (uptime > 7 days)
- 🔵 Suspected memory leaks · Health Score (0–100) · One-click "Why is my PC slow?" diagnosis

**Disk**

- 🟡 Daily S.M.A.R.T. check · Temp/junk cleanup · Find large files (shown only)
- 🔵 Duplicate files · SSD wear/remaining life

**Security**

- 🟡 Defender/Firewall status · Pending updates · USB log · Failed login alerts
- 🔵 Alert on new startup apps/services · Open ports · Unusual upload activity

**Inventory**

- 🟡 Installed software + versions
- 🔵 Outdated software · Drivers · Hardware inventory

### 5.2 Alerts and automation

| Does on its own | Asks first | Never |
|---|---|---|
| Threshold alerts, toasts, tray colour | Kill a process | Delete user files |
| Temp cleanup (scheduled) | Disable a startup app | Edit the registry |
| S.M.A.R.T. check | Driver/software updates | |
| Daily/weekly report | Delete large files | |
| Scheduled backup | | |
| Restart a critical service | | |
| Log rotation, DB retention | | |

Default thresholds: CPU temp > 90°C, RAM > 85%, disk free < 10%, fan at 0 RPM while temperature is high.
The rule engine holds: metric, operator, value, **for how long** (so spikes don't trigger alerts), cooldown, quiet hours.

### 5.3 DB: `monitor.db`

| Table | Contents | Kept for |
|---|---|---|
| `metrics_raw` | ts, metric, value (every 5 seconds) | 24 hours |
| `metrics_minute` | avg/min/max | 30 days |
| `metrics_hour` | avg/min/max | 1 year |
| `events` | crashes, alerts, USB, failed logins | 90 days |
| `disk_health` | S.M.A.R.T. snapshot (once a day) | 1 year |
| `process_snapshot` | top processes (once a minute) | 7 days |
| `speed_tests` | ts, download, upload, ping, jitter, server | 1 year |
| `network_devices` | mac, ip, vendor, hostname, user-given name, first_seen, last_seen | Permanent (user can delete) |
| `alert_rules` | user's rules | Permanent |

- `PRAGMA journal_mode=WAL`; batch-insert a few seconds of data in one transaction.
- Nightly job: raw → minute → hour rollup, delete old data, occasional `VACUUM`. Target: DB stays within 100–200MB.
- Storing a small `metric_id` (lookup table) instead of a string in the `metric` column makes the DB much smaller.

---

## 6. Module: Alarm

**Features:** one-time alarms, repeats (daily/specific days), snooze, reminders with notes, prayer-time reminders (calculated from location, works offline), links to Money ("rent due day"), triggers from Monitor ("disk is filling up, remind you to clean it tomorrow?").

| | PC | Android |
|---|---|---|
| How | Service scheduler → toast + sound | `AlarmManager.setAlarmClock()` (Kotlin) |
| Problems | Won't ring while the PC sleeps (wake timers are unreliable) | Android 12+ needs the exact-alarm permission; Xiaomi/Oppo battery savers kill alarms |

**Rule:** whether an alarm rings on the PC, the phone or both is a per-alarm setting (`ring_on: pc | phone | both`). Default: phone.

**DB `alarm.db`:** `alarms` (uuid, title, time, repeat_rule, ring_on, enabled, + sync columns), `alarm_history`.

---

## 7. Module: Money

**Features:**

- 🟢 Income/expense entries, categories, multiple accounts (Cash, bKash, Nagad, Bank)
- 🟢 Monthly reports and charts
- 🟡 Budgets, lending/borrowing records, recurring expenses (rent, bills), CSV export
- 🔵 Read bKash/Nagad transactions from SMS (Android, with the user's permission)

**Mandatory:**

- Money is stored as `i64` in paisa (125.50 → `12550`). Never `f64`.
- `money.db` is encrypted with SQLCipher. Opening the app/module needs a PIN or fingerprint.
- An account transfer is stored as two entries (out of one account, into the other) so balances always match.

**DB `money.db`:** `accounts`, `categories`, `transactions`, `budgets`, `debts`, `recurring_rules`, all with sync columns.

---

## 8. Module: PDF Reader

**Features:** reading, zoom, search, bookmarks, remembering the last page read, highlights/annotations, dark mode, recent files.

- PC: `pdf.js` inside Tauri (simplest). Mobile: `pdfrx`.
- ⚠️ `mupdf` is AGPL: selling the app would mean opening the source. PDFium (BSD) / pdf.js (Apache-2.0) are safe.
- Annotations are stored in `pdf.db`, not written into the PDF, so the file stays untouched. Files are identified by content hash (works even if the path changes).
- Sync: only bookmarks, annotations and the last page. Never the whole file.

---

## 9. Mobile ↔ PC: connection, pairing, sync

### 9.1 Connection (in order)

| Step | Method | Why |
|---|---|---|
| 1 | Same WiFi (LAN), find the PC with mDNS | Simple, no server needed |
| 2 | Tailscale / WireGuard | Works from outside even behind CGNAT; DB stays local |
| 3 (if it becomes a product) | Own relay server, end-to-end encrypted | No setup for the user, push is easy |
| ❌ | Router port forwarding | Doesn't work behind CGNAT, and opens the PC to attacks from the whole internet |

### 9.2 Security

- **QR pairing:** the PC shows a QR code (gateway address + one-time code + PC public key) → the phone scans it → X25519 key exchange → device keys on both sides.
- All traffic uses TLS, even inside the LAN. The PC's certificate is pinned during pairing.
- Each device gets its own token, revocable from the PC.
- Command whitelist. There is no way to run shell commands.
- Permission levels: **view** (stats, alerts) → **light actions** (cleanup, process kill) → **dangerous** (shutdown, restart, service stop: needs PIN/fingerprint on the phone).
- Rate limiting, and an `audit_log` table recording which device did what and when.

### 9.3 Sync (Money, Alarm, PDF metadata)

Every synced table has:

```sql
id          TEXT PRIMARY KEY,   -- UUIDv7 (not auto-increment)
updated_at  INTEGER NOT NULL,   -- ms
device_id   TEXT NOT NULL,
deleted     INTEGER NOT NULL DEFAULT 0,  -- soft delete
version     INTEGER NOT NULL DEFAULT 1
```

- Each device keeps a `change_log`. A sync sends only the changes since the last sync.
- Conflicts: **last-write-wins** (row level) to start with. Field-level merge for Money can be considered later.
- The two devices' clocks may differ, so the clock offset is measured during sync (or a hybrid logical clock is used).
- The sync engine is written once in Rust and runs on the phone via `flutter_rust_bridge`.

### 9.4 Push notifications

Alerts when the app is closed: start with a **Telegram bot or ntfy** (sent directly from the PC). FCM if a relay is built.

---

## 10. Mobile: "This Phone" monitoring

| Item | Android |
|---|---|
| Battery level/temperature | ✅ |
| RAM, storage | ✅ |
| System-wide CPU usage | ❌ (blocked since Android 8) |
| Other apps' usage time | ✅ with Usage Access |
| Network usage per app | ✅ with permission |
| Process kill | ❌ |
| Always running in the background | ⚠️ Foreground service |

So it will not be as powerful as the PC version. The phone's data stays in the phone's own SQLite.

---

## 11. Roadmap

Each phase ends with a release before the next one starts.

| Phase | What happens | What you get |
|---|---|---|
| **0. Foundation** | Monorepo, Cargo workspace, `core` + `storage` + `module-sdk`, module manager (start/stop modules), manifest format + signing script, CI, logging | An empty but working skeleton that can run modules |
| **1. Monitor MVP (PC) + Feature Store (PC)** | Collectors (CPU/RAM/Disk/Net/Temp) → SQLite, Windows Service, Tauri dashboard, tray, threshold alerts, history graphs, retention job. Store page, manifest reading, update notifications | A usable PC monitor, plus update news |
| **2. This Phone (Android) + mobile Store** | Flutter app (AAB), phone monitoring via Kotlin plugin, Feature Store page + Play Feature Delivery scaffolding (deferred components + dynamic feature modules), update notifications | The phone's own monitoring |
| **3. Mobile companion** | Gateway (LAN, read-only), QR pairing, PC dashboard on the phone, Telegram/ntfy alerts | View the PC from the phone |
| **4. Monitor v2** | S.M.A.R.T., cleanup, startup manager, crash logs, reports, CSV | A complete PC monitor |
| **5. Alarm** | First module added through the Store. PC module download + Android on-demand feature module, prayer times | First new feature via the Store |
| **6. Sync + Money** | Sync engine, Money (PC + mobile, encrypted), Alarm sync | Money tracking across two devices |
| **7. PDF** | PC + mobile reader, bookmark/annotation sync | Another module |
| **8. Remote control** | Commands with PIN, audit log, Tailscale, Wake-on-LAN | Control from outside |
| **9. Product** (optional) | Relay, FCM, Windows code signing, installer polish | Ready to sell |

---

## 12. Major risks and challenges

| Risk | Why | Mitigation |
|---|---|---|
| CPU temperature on Windows | Needs a kernel driver; no good Rust library | LibreHardwareMonitor sidecar (MPL-2.0). ⚠️ Defender flags the old WinRing0 driver as a "vulnerable driver", so use an LHM version with the newer driver. If temperature is unavailable, the UI shows "not available" instead of crashing |
| Scope is very large | Four modules + two platforms | Release phase by phase; never more than one module at a time |
| Sync conflicts | Writes on two devices | UUID + soft delete + LWW, in the schema from day one |
| Android OEM battery savers | Kill alarms and background work | `setAlarmClock()`, plus a guide for the user to turn off battery optimization |
| The app itself gets hacked | Admin service + network | Separate gateway, whitelist, TLS, code signing |
| Licensing | mupdf is AGPL, LHM is MPL | Use PDFium/pdf.js, follow LHM's terms |
| Admin permission | Service install triggers UAC | Installer asks for admin once; the UI then runs as a normal user |
| Fake/tampered modules | The admin service runs downloaded `.exe` files | Sign module zips with our own key, embed the public key in the core; don't install if sha256 + signature don't match; HTTPS only |
| Android on-demand modules are complex | Flutter plugins can't go into deferred components; only works with Play Store installs | Module native work via its own Kotlin channel; test with `bundletool --local-testing`; Play internal testing track |
| Core ↔ module version mismatch | Separate releases | IPC version in `module-sdk`, `min_core` in the manifest; on mismatch the module won't start and the Store shows why |

---

## 13. Decisions

### Decided (2026-12-21)

- Ecosystem: the core app starts with Monitoring only; other features are added from the Feature Store.
- PC: each module is a separate binary, downloaded from the Store.
- Mobile: Android only, no iOS. One app; modules are downloaded through Play Feature Delivery only when requested, and only then does the size grow.
- Data is fully local. The only outbound traffic is reading the update manifest and running speed tests.
- Updates never install by themselves; they only send a notification.
- All plans and specs are written in English (2026-12-22).
- Desktop UI framework: Svelte 5 inside Tauri, chosen over React because it is lighter in RAM and can compile module UIs to web components (2026-12-22).

### Still open

1. **PC target:** Windows only, or Linux/Mac too? (This changes the sidecar and service parts.)
2. **Mobile API:** REST + WebSocket (`axum`, easy to debug) or gRPC (`tonic`, typed)? Suggestion: start with `axum` + JSON.
3. **Goal:** personal use, or sell it as a product later? (Affects the relay, licensing and code signing.)
4. **Language:** Bengali + English in the UI from the start?
