# Your Manager: Project Plan

> তারিখ: 2026-12-21 · অবস্থা: Draft (design phase, এখনো code শুরু হয়নি)

এই ডকুমেন্টে এতক্ষণের সব আলোচনা এক জায়গায় রাখা হলো: PC/phone monitoring, Feature Store, mobile companion, PDF reader, Money management আর Alarm management।

---

## ১. লক্ষ্য ও মূল নীতি

**Your Manager**: একটা **local-first personal ecosystem**। PC version Rust-এ, mobile version Flutter-এ (ভেতরে Kotlin)।

- শুরুতে core app-এ শুধু **Monitoring** থাকবে (PC + phone)।
- বাকি feature (Money, Alarm, PDF …) ইউজার **Feature Store** page থেকে নিজে যোগ করবে (§৩.১)।
- নতুন version এলে ইউজার notification পাবে।

| নীতি | মানে |
|---|---|
| Local-first | সব ডেটা নিজের device-এ, SQLite-এ। কোনো cloud DB নেই। বাইরে যায় শুধু update manifest পড়ার request, ইউজারের কোনো data না |
| হালকা | PC service: CPU < 1%, RAM < 100MB। Core install ছোট, ভারী জিনিস শুধু যে module লাগে তার সাথে আসে |
| Modular | প্রতিটা feature আলাদা module, আলাদা DB। Feature Store থেকে যোগ/চালু/বন্ধ করা যায় |
| নিরাপদ automation | যেটা undo করা যায় না, সেটা কখনো নিজে থেকে করবে না |
| Privacy | Keystroke, screenshot, লুকানো tracking কখনো না |
| সহজ ভাষা | "SMART attr 05 high" না, "হার্ডডিস্ক নষ্ট হওয়ার লক্ষণ, এখনই backup নিন" |

---

## ২. Technology Stack

### PC (Rust)

| কাজ | Crate / Tool |
|---|---|
| Async runtime | `tokio` |
| CPU, RAM, Disk, Network, Process | `sysinfo` |
| Windows-এর গভীর তথ্য (Event Log, Services, Defender, Firewall) | `windows`, `wmi` |
| Windows Service | `windows-service` |
| SQLite | `rusqlite` (`bundled` feature) |
| DB encryption (Money) | SQLCipher (`rusqlite`-এর `bundled-sqlcipher` feature) |
| Service ↔ UI IPC | `interprocess` (Named Pipe / Unix socket) |
| Mobile API | `axum` (REST + WebSocket) অথবা `tonic` (gRPC) |
| TLS | `rustls` |
| Pairing crypto | `x25519-dalek` + `chacha20poly1305` (অথবা `ring`) |
| টাকার হিসাব | `i64` (পয়সায়) অথবা `rust_decimal` |
| Logging / Config | `tracing`, `serde` + `toml` |
| Desktop UI | **Tauri** (React/Svelte + ECharts/uPlot) |
| PDF (PC) | Tauri-র ভেতরে `pdf.js` (সহজ পথ), অথবা `pdfium-render` |
| Temperature / Fan | LibreHardwareMonitor sidecar (.NET helper exe) |
| S.M.A.R.T. | `smartctl` (smartmontools) sidecar |

### Mobile (Flutter + Kotlin)

| কাজ | Package |
|---|---|
| PC-র সাথে যোগাযোগ | `web_socket_channel` / `grpc` + `protobuf` |
| QR scan | `mobile_scanner` |
| Fingerprint / PIN | `local_auth` |
| Secret key | `flutter_secure_storage` |
| Graph | `fl_chart` |
| Local DB | `drift` (encryption লাগলে `sqlcipher_flutter_libs`) |
| PDF | `pdfrx` |
| Notification | `flutter_local_notifications` |
| Shared Rust code (crypto, sync) | `flutter_rust_bridge` |
| ফোনের নিজের monitoring, exact alarm | Kotlin platform channel (`UsageStatsManager`, `NetworkStatsManager`, `AlarmManager`, Foreground Service) |

### দুই দিকের contract

```
proto/  (অথবা JSON schema)  ← একটাই source of truth
   ├──► Rust   (tonic-build / prost)
   └──► Dart   (protoc-gen-dart)
```

---

## ৩. Architecture

### PC

```
┌──────────────────────────┐      Named Pipe       ┌───────────────────────────────┐
│ Tauri UI (normal user)    │ ◄───────────────────► │ Core Service (SYSTEM/admin)    │
│ Dashboard + Tray + Widget │                       │  settings, scheduler,          │
│ + Feature Store page      │                       │  notification, event bus,      │
└──────────────────────────┘                       │  module manager, updater       │
                                                    └───┬─────────┬─────────┬───────┘
┌──────────────────────────┐      Named Pipe           │ Named Pipe (প্রতি module)
│ Remote Gateway (low priv) │ ◄──── Core ────►     ┌────▼─────┐ ┌─▼───────┐ ┌▼────────┐
│ TLS, device token,        │                       │mod-monitor│ │mod-money│ │mod-alarm│ …
│ command whitelist         │                       │ .exe      │ │ .exe    │ │ .exe    │
└────────────▲─────────────┘                       └────┬─────┘ └─┬───────┘ └┬────────┘
             │ LAN / Tailscale / (পরে) Relay              │         │          │
     ┌───────┴────────┐                             monitor.db  money.db(enc) alarm.db
     │ Mobile (Flutter)│
     └────────────────┘      Sidecars (শুধু mod-monitor-এর সাথে): LHM (temp/fan), smartctl
```

কেন আলাদা process:

- **Service** admin হিসেবে চলে (temperature, S.M.A.R.T.-এর জন্য), UI বন্ধ থাকলেও চলে। নিজে কোনো feature রাখে না, শুধু module চালায় আর দেখাশোনা করে।
- **প্রতিটা module আলাদা `.exe`**: দরকার হলে download হয়। একটা module crash করলে core বা অন্য module বন্ধ হয় না। Rust `.dll` plugin নেওয়া হয়নি, কারণ তার ABI স্থির না।
- **UI** normal user হিসেবে চলে। Crash করলেও ডেটা সংগ্রহ থামে না। প্রতিটা module-এর UI bundle module-এর সাথে আসে, UI সেটা sidebar-এ যোগ করে।
- **Gateway** network-এ খোলা একমাত্র অংশ, কম ক্ষমতার। Hack হলেও শুধু whitelist command পাঠাতে পারে।

### Mobile

**শুধু Android।** iOS করা হবে না।

একটাই Flutter app। Base app-এ শুধু core + Monitoring থাকে। বাকি module **Play Feature Delivery** দিয়ে Store page থেকে চাইলে তবেই download হয়, তখনই app-এর size বাড়ে।

```
Base app (Play Store থেকে install)
 ├─ "This Phone"     ← নিজের monitoring (Kotlin plugin)
 ├─ "My PCs"         ← companion: pairing, live dashboard, alert, control
 └─ Feature Store    ← module download/সরানো, নতুন version-এর খবর

On-demand feature module (চাইলে download)
 ├─ Money            ← নিজের local DB (SQLCipher) + PC-র সাথে sync
 ├─ Alarm            ← local DB + sync, AlarmManager
 └─ PDF              ← PDFium (pdfrx), শুধু bookmark/শেষ পাতা sync
```

কীভাবে:

- Dart code আর asset: Flutter **deferred components** (`loadLibrary()`)।
- Native অংশ (PDFium, SQLCipher, Kotlin code): Kotlin-এ Android **dynamic feature module**, `SplitInstallManager` দিয়ে install, তারপর `SplitCompat` + `System.loadLibrary`।
- Flutter plugin deferred component-এ রাখা যায় না। তাই module-এর native কাজ নিজের Kotlin platform channel দিয়ে হবে, তৃতীয় পক্ষের plugin base-এ গেলে size বাড়বে। কোন plugin base-এ যাবে, সেটা প্রতিটা module-এর spec-এ ঠিক হবে।
- শর্ত: শুধু Play Store থেকে install করা app-এ কাজ করে। সরাসরি APK দিলে চলবে না। Local test-এ `bundletool` (`--local-testing`) লাগবে।

### ৩.১ Feature Store ও Update

**কী করে:** কোন feature আছে দেখায়, যোগ/চালু/বন্ধ করতে দেয়, আর নতুন version এলে notification দেয়।

**Manifest:** একটা static `manifest.json` (GitHub Releases-এ, পরে নিজের server-এ)। App শুধু এটা পড়ে, ইউজারের কোনো data পাঠায় না।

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
      "notes": "Budget যোগ হলো"
    }
  ]
}
```

| | PC | Android |
|---|---|---|
| Feature যোগ | Store থেকে module zip download → sha256 + signature যাচাই → `modules/` ফোল্ডারে রাখা → core চালু করে | Store page থেকে `SplitInstallManager` দিয়ে feature module download (Play Store থেকে), তারপর চালু |
| Feature সরানো | Module বন্ধ → ফাইল মোছা (DB থাকে) | `deferredUninstall` (Play পরে মুছে দেয়, DB থাকে) |
| Update খোঁজা | দিনে একবার manifest পড়ে | Play Store in-app update API + manifest (notes দেখাতে) |
| Notification | Tray toast: "Money v1.2 এসেছে" | Local notification |
| Update বসানো | ইউজার "Update" চাপলে, module বন্ধ → নতুন বসানো → চালু। ব্যর্থ হলে আগেরটায় ফেরত | Play Store দিয়ে পুরো app update; install করা feature module-ও সাথে update হয় |

**নিয়ম:**
- কোনো update নিজে থেকে বসবে না। শুধু খবর দেবে, ইউজার চাপলে বসবে।
- Module zip signed থাকবে। Signature না মিললে বসবে না।
- Module-এর `min_core` core-এর version-এর চেয়ে বেশি হলে আগে core update চাইবে।
- Module সরালে তার DB মুছবে না। আলাদা করে "data-ও মুছুন" বললে তবেই মুছবে (confirm সহ)।
- Internet না থাকলে Store শুধু install করা module দেখাবে। বাকি সব আগের মতো চলবে।

---

## ৪. Repo গঠন (প্রস্তাবিত monorepo)

```
your-manager/
├── docs/                  ← এই plan, specs, decisions
├── proto/                 ← API contract
├── pc/                    ← Cargo workspace
│   ├── crates/
│   │   ├── core/          ← settings, scheduler, notification, event bus, sync engine
│   │   ├── storage/       ← SQLite helpers, migration, retention
│   │   ├── crypto/        ← pairing, encryption, module signature (mobile-এও flutter_rust_bridge দিয়ে)
│   │   ├── module-sdk/    ← module ↔ core IPC contract, প্রতিটা module এটা ব্যবহার করে
│   │   ├── mod-monitor/   ← আলাদা binary
│   │   ├── mod-alarm/     ← আলাদা binary
│   │   ├── mod-money/     ← আলাদা binary
│   │   ├── mod-pdf/       ← আলাদা binary
│   │   ├── service/       ← মূল binary (Windows Service): module manager, updater
│   │   └── gateway/       ← mobile API binary
│   ├── sidecars/          ← LHM helper, smartctl wrapper (mod-monitor-এর সাথে যায়)
│   └── ui/                ← Tauri app (shell + Feature Store; module UI আলাদা bundle)
├── release/               ← manifest.json বানানো আর module zip sign করার script
└── mobile/                ← একটাই Flutter app, শুধু Android (base + প্রতি module একটা dynamic feature module)
```

- **PC:** প্রতিটা module আলাদা zip হিসেবে release হয় (`.exe` + UI bundle + দরকারি sidecar)। Core installer-এ শুধু service, UI shell আর gateway থাকে।
- **Mobile:** AAB হিসেবে Play Store-এ release। Base-এ core + Monitoring, প্রতিটা module আলাদা on-demand feature module।

---

## ৫. Module: PC Monitor

### ৫.১ কী মনিটর করবে

🟢 = MVP · 🟡 = ২য় ধাপ · 🔵 = পরে

**Live (Dashboard)**
- 🟢 CPU usage (মোট + core), clock, temperature
- 🟢 RAM (used/free/cached)
- 🟢 Disk space (প্রতি drive), read/write speed
- 🟢 Network upload/download
- 🟡 GPU usage, VRAM, temperature · Fan RPM · Battery health/cycle · Ping
- 🔵 Power (watt), motherboard voltage

**Process ও System**
- 🟢 Process তালিকা (sort), confirm করে kill
- 🟡 Not responding ধরা · app-ভিত্তিক network খরচ · Startup manager · Services start/stop
- 🟡 Crash/BSOD log সহজ ভাষায় · Event Log error · Restart reminder (uptime > ৭ দিন)
- 🔵 Memory leak সন্দেহ · Health Score (০–১০০) · "পিসি কেন স্লো?" এক ক্লিক diagnosis

**Disk**
- 🟡 S.M.A.R.T. দিনে একবার · Temp/junk cleanup · বড় ফাইল খোঁজা (শুধু দেখাবে)
- 🔵 Duplicate file · SSD wear/আয়ু

**Security**
- 🟡 Defender/Firewall status · Pending update · USB log · Failed login alert
- 🔵 নতুন startup/service alert · Open port · অস্বাভাবিক upload

**Inventory**
- 🟡 Installed software + version
- 🔵 Outdated software · Driver · Hardware inventory

### ৫.২ Alert ও automation

| নিজে থেকে করবে | জিজ্ঞেস করে করবে | কখনো না |
|---|---|---|
| Threshold alert, toast, tray রং | Process kill | ইউজারের ফাইল delete |
| Temp cleanup (schedule) | Startup app disable | Registry বদল |
| S.M.A.R.T. check | Driver/software update | |
| Daily/weekly report | বড় ফাইল delete | |
| Scheduled backup | | |
| জরুরি service restart | | |
| Log rotation, DB retention | | |

Default threshold: CPU temp > 90°C, RAM > 85%, disk free < 10%, fan 0 RPM + temp বেশি।
Rule engine-এ থাকবে: metric, operator, value, **কতক্ষণ ধরে** (spike-এ alert না দিতে), cooldown, quiet hours।

### ৫.৩ DB: `monitor.db`

| টেবিল | কী রাখবে | কতদিন |
|---|---|---|
| `metrics_raw` | ts, metric, value (৫ সেকেন্ড পরপর) | ২৪ ঘণ্টা |
| `metrics_minute` | avg/min/max | ৩০ দিন |
| `metrics_hour` | avg/min/max | ১ বছর |
| `events` | crash, alert, USB, login fail | ৯০ দিন |
| `disk_health` | S.M.A.R.T. snapshot (দিনে ১) | ১ বছর |
| `process_snapshot` | top process (মিনিটে ১) | ৭ দিন |
| `alert_rules` | ইউজারের rule | স্থায়ী |

- `PRAGMA journal_mode=WAL`, কয়েক সেকেন্ডের ডেটা এক transaction-এ batch insert।
- রাতের job: raw → minute → hour rollup, পুরনো ডেটা মোছা, মাঝে মাঝে `VACUUM`। লক্ষ্য: DB ১০০–২০০MB-এর মধ্যে।
- `metric` কলামে string না রেখে ছোট `metric_id` (lookup টেবিল) রাখলে DB অনেক ছোট হবে।

---

## ৬. Module: Alarm

**Feature:** একবারের alarm, repeat (প্রতিদিন/নির্দিষ্ট বার), snooze, note সহ reminder, নামাজের সময়ের reminder (অবস্থান ধরে হিসাব, offline-এ চলে), Money-র সাথে link ("ভাড়া দেওয়ার দিন"), Monitor থেকে trigger ("disk ভরে যাচ্ছে, কাল পরিষ্কারের reminder দিই?")।

| | PC | Android |
|---|---|---|
| কীভাবে | Service scheduler → toast + শব্দ | `AlarmManager.setAlarmClock()` (Kotlin) |
| সমস্যা | PC sleep থাকলে বাজবে না (wake timer অনির্ভরযোগ্য) | Android 12+ এ exact alarm permission; Xiaomi/Oppo battery saver alarm মেরে দেয় |

**নিয়ম:** একই alarm PC আর ফোন দুই জায়গায় বাজবে কিনা, সেটা alarm-প্রতি সেটিং (`ring_on: pc | phone | both`)। Default: phone।

**DB `alarm.db`:** `alarms` (uuid, title, time, repeat_rule, ring_on, enabled, + sync কলাম), `alarm_history`।

---

## ৭. Module: Money

**Feature:**
- 🟢 আয়-ব্যয় entry, category, একাধিক account (Cash, bKash, Nagad, Bank)
- 🟢 মাসিক report আর graph
- 🟡 Budget, ধার দেওয়া/নেওয়ার হিসাব, recurring খরচ (ভাড়া, বিল), CSV export
- 🔵 SMS থেকে bKash/Nagad লেনদেন পড়া (Android, ইউজারের অনুমতিতে)

**বাধ্যতামূলক:**
- টাকা `i64` পয়সায় (১২৫.৫০ → `12550`)। কখনো `f64` না।
- `money.db` SQLCipher দিয়ে encrypted। App/module খুলতে PIN বা fingerprint।
- Account transfer দুইটা entry হিসেবে রাখবে (এক account থেকে বের, অন্যটায় ঢোকা), যাতে balance সবসময় মেলে।

**DB `money.db`:** `accounts`, `categories`, `transactions`, `budgets`, `debts`, `recurring_rules`, সবগুলোতে sync কলাম।

---

## ৮. Module: PDF Reader

**Feature:** পড়া, zoom, search, bookmark, শেষ পড়ার পাতা মনে রাখা, highlight/annotation, dark mode, recent files।

- PC: Tauri-র ভেতরে `pdf.js` (সবচেয়ে সহজ)। Mobile: `pdfrx`।
- ⚠️ `mupdf` AGPL: app বিক্রি করলে source খুলতে হবে। PDFium (BSD) / pdf.js (Apache-2.0) নিরাপদ।
- Annotation মূল PDF-এ না লিখে `pdf.db`-তে রাখবে, ফাইল অক্ষত থাকবে। ফাইল চেনা যাবে content hash দিয়ে (path বদলালেও)।
- Sync: শুধু bookmark, annotation আর শেষ পাতা। পুরো ফাইল না।

---

## ৯. Mobile ↔ PC: Connection, Pairing, Sync

### ৯.১ Connection (ক্রম অনুযায়ী)

| ধাপ | পদ্ধতি | কেন |
|---|---|---|
| ১ | একই WiFi (LAN), mDNS দিয়ে PC খোঁজা | সহজ, কোনো server লাগে না |
| ২ | Tailscale / WireGuard | CGNAT থাকলেও বাইরে থেকে চলে, DB local থাকে |
| ৩ (product হলে) | নিজের relay server, end-to-end encrypted | ইউজারের setup লাগে না, push সহজ |
| ❌ | Router port forwarding | CGNAT-এ চলে না, আর পুরো internet থেকে attack আসে |

### ৯.২ Security

- **QR pairing:** PC QR দেখায় (gateway address + একবারের code + PC public key) → ফোন scan করে → X25519 key exchange → দুই পাশে device key।
- সব যোগাযোগ TLS, LAN-এর ভেতরেও। PC-র certificate pairing-এর সময় pin করা হবে।
- প্রতি device আলাদা token, PC থেকে revoke করা যায়।
- Command whitelist। Shell command চালানোর কোনো পথ থাকবে না।
- Permission level: **দেখা** (stats, alert) → **হালকা কাজ** (cleanup, process kill) → **বিপজ্জনক** (shutdown, restart, service stop: ফোনে PIN/fingerprint লাগবে)।
- Rate limit, আর `audit_log` টেবিলে কোন device কখন কী করল।

### ৯.৩ Sync (Money, Alarm, PDF metadata)

প্রতিটা sync হওয়া টেবিলে থাকবে:

```sql
id          TEXT PRIMARY KEY,   -- UUIDv7 (auto-increment না)
updated_at  INTEGER NOT NULL,   -- ms
device_id   TEXT NOT NULL,
deleted     INTEGER NOT NULL DEFAULT 0,  -- soft delete
version     INTEGER NOT NULL DEFAULT 1
```

- প্রতিটা device একটা `change_log` রাখবে। Sync-এ শুধু "শেষ sync-এর পরের পরিবর্তন" যাবে।
- Conflict: শুরুতে **last-write-wins** (row-level)। Money-তে পরে field-level merge ভাবা যায়।
- দুই device-এর ঘড়ি আলাদা হতে পারে, তাই sync-এর সময় clock offset মেপে নেবে (অথবা hybrid logical clock)।
- Sync engine Rust-এ একবার লিখে `flutter_rust_bridge` দিয়ে ফোনেও চালাবে।

### ৯.৪ Push notification

App বন্ধ থাকলে alert: শুরুতে **Telegram bot বা ntfy** (PC থেকে সরাসরি)। Relay বানালে FCM।

---

## ১০. Mobile: "This Phone" monitoring

| বিষয় | Android |
|---|---|
| Battery level/temperature | ✅ |
| RAM, storage | ✅ |
| পুরো সিস্টেমের CPU usage | ❌ (Android 8+ এ বন্ধ) |
| অন্য app-এর usage time | ✅ Usage Access দিলে |
| App-ভিত্তিক network | ✅ permission দিলে |
| Process kill | ❌ |
| সবসময় background-এ চলা | ⚠️ Foreground service |

তাই এটা PC-র মতো শক্তিশালী হবে না। ফোনের ডেটা ফোনের নিজের SQLite-এ।

---

## ১১. Roadmap

প্রতিটা ধাপ শেষে release, তারপর পরেরটা।

| ধাপ | কী হবে | শেষ হলে যা পাবেন |
|---|---|---|
| **0. Foundation** | Monorepo, Cargo workspace, `core` + `storage` + `module-sdk`, module manager (module চালানো/বন্ধ), manifest format + signing script, CI, logging | খালি কিন্তু চলার মতো skeleton, যেটা module চালাতে পারে |
| **1. Monitor MVP (PC) + Feature Store (PC)** | Collector (CPU/RAM/Disk/Net/Temp) → SQLite, Windows Service, Tauri dashboard, tray, threshold alert, history graph, retention job। Store page, manifest পড়া, update notification | ব্যবহারযোগ্য PC monitor, আর update-এর খবর |
| **2. This Phone (Android) + mobile Store** | Flutter app (AAB), Kotlin plugin দিয়ে ফোনের monitoring, Feature Store page + Play Feature Delivery-র কাঠামো (deferred component + dynamic feature module), update notification | ফোনের নিজের monitoring |
| **3. Mobile companion** | Gateway (LAN, read-only), QR pairing, ফোনে PC dashboard, Telegram/ntfy alert | ফোন থেকে PC দেখা |
| **4. Monitor v2** | S.M.A.R.T., cleanup, startup manager, crash log, report, CSV | পূর্ণ PC monitor |
| **5. Alarm** | প্রথম Store থেকে যোগ করা module। PC module download + Android-এ on-demand feature module, নামাজের সময় | Store দিয়ে প্রথম নতুন feature |
| **6. Sync + Money** | Sync engine, Money (PC + mobile, encrypted), Alarm sync | দুই device-এ টাকার হিসাব |
| **7. PDF** | PC + mobile reader, bookmark/annotation sync | আরেকটা module |
| **8. Remote control** | PIN সহ command, audit log, Tailscale, Wake-on-LAN | বাইরে থেকে নিয়ন্ত্রণ |
| **9. Product** (ঐচ্ছিক) | Relay, FCM, Windows code signing, installer polish | বিক্রির উপযোগী |

---

## ১২. বড় ঝুঁকি ও challenge

| ঝুঁকি | কেন | সমাধান |
|---|---|---|
| Windows-এ CPU temperature | Kernel driver লাগে, Rust-এ ভালো library নেই | LibreHardwareMonitor sidecar (MPL-2.0)। ⚠️ পুরনো WinRing0 driver-কে Defender "vulnerable driver" হিসেবে ধরে, তাই নতুন driver-ওয়ালা LHM version ব্যবহার করবেন। Temp না পেলে UI-তে "পাওয়া যাচ্ছে না" দেখাবে, crash করবে না |
| Scope অনেক বড় | চার module + দুই platform | ধাপ ধরে release, একসাথে একটার বেশি module না |
| Sync conflict | দুই জায়গায় লেখা | UUID + soft delete + LWW, শুরু থেকেই schema-তে |
| Android OEM battery saver | Alarm আর background কাজ মেরে দেয় | `setAlarmClock()`, ইউজারকে battery optimization বন্ধ করার guide |
| App নিজেই hack হলে | Admin service + network | Gateway আলাদা, whitelist, TLS, code signing |
| License | mupdf AGPL, LHM MPL | PDFium/pdf.js, LHM-এর শর্ত মানা |
| Admin permission | Service install-এ UAC | Installer একবার admin চায়, তারপর UI normal user |
| ভুয়া/বদলানো module | Admin service download করা `.exe` চালায় | Module zip নিজের key দিয়ে sign, public key core-এ বসানো; sha256 + signature না মিললে বসবে না; শুধু HTTPS |
| Android on-demand module জটিল | Flutter plugin deferred component-এ যায় না; শুধু Play Store install-এ চলে | Module-এর native কাজ নিজের Kotlin channel-এ; `bundletool --local-testing` দিয়ে test; Play internal testing track |
| Core ↔ module version না মেলা | আলাদা আলাদা release | `module-sdk`-এ IPC version, manifest-এ `min_core`; না মিললে module চালু হবে না, Store-এ কারণ দেখাবে |

---

## ১৩. সিদ্ধান্ত

### ঠিক হয়েছে (2026-12-21)

- Ecosystem: core app-এ শুরুতে শুধু Monitoring, বাকি feature Feature Store থেকে যোগ হবে।
- PC: প্রতিটা module আলাদা binary, Store থেকে download হয়।
- Mobile: শুধু Android, iOS না। একটাই app; module Play Feature Delivery দিয়ে চাইলে তবেই download হয়, তখনই size বাড়ে।
- Data সম্পূর্ণ local। বাইরে শুধু update manifest পড়া হয়।
- Update নিজে থেকে বসবে না, শুধু notification দেবে।

### এখনো বাকি

1. **PC target:** শুধু Windows, নাকি Linux/Mac-ও? (এতে sidecar আর service অংশ বদলায়)
2. **Desktop UI framework:** Tauri-র ভেতরে React নাকি Svelte?
3. **Mobile API:** REST + WebSocket (`axum`, debug সহজ) নাকি gRPC (`tonic`, typed)? প্রস্তাব: `axum` + JSON দিয়ে শুরু।
4. **লক্ষ্য:** নিজের ব্যবহার, নাকি পরে product হিসেবে বিক্রি? (relay, license, code signing এর ওপর নির্ভর করে)
5. **ভাষা:** UI-তে বাংলা + English দুটোই প্রথম থেকে?
