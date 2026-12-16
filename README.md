<div align="center">

<img src="logo.png" alt="ProjectBrowser Logo" width="112" height="112" />

# ProjectBrowser

**Modern, villámgyors Windows webböngésző Rust alapokon — Microsoft Edge WebView2 főmotorral és egyedi Servo/wgpu motorral.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-09090b?style=for-the-badge&logo=windows&logoColor=f97316)](https://github.com/ollmannpc/ProjectBrowser-Releases/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-2021-f97316?style=for-the-badge&logo=rust&logoColor=ffffff)](https://www.rust-lang.org/)
[![Engine](https://img.shields.io/badge/Engine-Edge%20WebView2%20%2B%20wgpu-18181b?style=for-the-badge&logo=microsoftedge&logoColor=f97316)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
[![Release](https://img.shields.io/github/v/release/ollmannpc/ProjectBrowser-Releases?style=for-the-badge&label=Kiad%C3%A1s&color=22c55e)](https://github.com/ollmannpc/ProjectBrowser-Releases/releases/latest)

[📥 **Telepítő letöltése (`ProjectBrowserSetup.exe`)**](https://github.com/ollmannpc/ProjectBrowser-Releases/releases/latest/download/ProjectBrowserSetup.exe) •
[📦 **Összes kiadás**](https://github.com/ollmannpc/ProjectBrowser-Releases/releases) •
[🛠 **Architektúra**](#-architektúra) •
[⌨ **Gyorsbillentyűk**](#-gyorsbillentyűk)

</div>

---

## ✨ Miért a ProjectBrowser?

A **ProjectBrowser** egy teljesen egyedi, keret nélküli (*borderless*), fekete–szürke–narancs (`#f97316`) megjelenésű Rust webböngésző. A weboldalak megjelenítését a **Microsoft Edge WebView2 (`wry`)** végzi teljes HTML5/JS/4K-videó kompatibilitással, míg a böngészőkeret, a belső motorstack, a felhő-szinkron, az AdGuard szűrés és a fejlesztői eszközök natív Rust kódban futnak.

---

## 🚀 Főbb funkciók

| Funkció | Leírás |
| :--- | :--- |
| 🛡 **Beépített AdGuard AdBlocker** | Hálózati reklám- és nyomkövető-blokkolás (`WebResourceRequested`), `document-start` popunder/`window.open` védelem, láthatatlan reklám-overlay eltávolítás, **YouTube Auto-Skip**, automatikus `filters.adtidy.org` szűrőfrissítés és kicsomagolt Chrome/Edge bővítmény-betöltés. |
| ☁ **Google Drive Felhő Szinkron** | 1 kattintásos Google OAuth 2.0 bejelentkezés: a könyvjelzők, mentett jelszavak és UserScript/CSS szabályok automatikusan mentődnek és visszatöltődnek a saját Google Drive `appDataFolder`-edből. |
| 🔐 **Jelszószéf & Automatikus kitöltés** | Mentett jelszavak tárolása, keresése, **1 kattintásos oldal-kitöltés**, Google Jelszókezelő CSV importálás és beépített WebView2 jelszó-autofill támogatás. |
| 📥 **Letöltéskezelő (`Ctrl+J`)** | Valós idejű folyamatjelző, `Letöltve` státusz, közvetlen fájl/mappa megnyitás, URL-letöltő és alapértelmezett **„Mindig kérdezze meg, hova töltse le”** (*Mentés másként*) ablak. |
| 🪟 **Split View & PiP 2.0** | **Osztott képernyő** két weboldal egymás melletti böngészéséhez (húzható elválasztóval), valamint **Lebegő Mini-ablak (Picture-in-Picture 2.0)** csak a videóhoz. |
| 🧩 **UserScript & Custom CSS Injektor** | Saját CSS és JavaScript szabályok URL-minta (`*`) alapján, azonnali vagy oldalbetöltéskori befecskendezéssel. |
| 🗄 **Cookie & Storage Editor** | Az aktuális weboldal sütijeinek (`Cookies`), `localStorage` és `sessionStorage` kulcsainak élő megtekintése, szerkesztése és törlése. |
| 🔄 **Update Center & Telepítő** | Beépített frissítési központ SHA-256 ellenőrzéssel és automatikus önfrissítéssel, valamint saját grafikus **`ProjectBrowserSetup.exe`** telepítő/eltávolító. |

---

## 📥 Telepítés (Felhasználóknak)

1. Töltsd le a legfrissebb grafikus telepítőt:
   👉 **[ProjectBrowserSetup.exe letöltése](https://github.com/ollmannpc/ProjectBrowser-Releases/releases/latest/download/ProjectBrowserSetup.exe)**
2. Indítsd el — nincs szükség rendszergazdai jogosultságra, a telepítő automatikusan ellenőrzi a **Microsoft Edge WebView2 Runtime**-ot, létrehozza az Asztali és Start menü parancsikonokat, és bejegyzi a Windows *Alkalmazások* listájába (`Uninstall.exe`).
3. A jövőbeli új verziók a böngésző jobb felső sarkában található **Update Center** segítségével egy kattintással telepíthetők.

---

## 🏗 Architektúra

```mermaid
flowchart LR
    UI["eframe / egui (wgpu)<br/>Fekete–Narancs Böngészőkeret"] --> WV["Edge WebView2 (wry)<br/>Weboldalak, Video, PiP 2.0"]
    UI --> MOD["Rust Core (src/browser)<br/>Fülek, Letöltések, Könyvjelzők"]
    WV --> AG["AdGuard Engine<br/>WebResourceRequested + document-start"]
    MOD --> GSYNC["Google Drive OAuth 2.0<br/>appDataFolder Felhő Szinkron"]
    MOD --> UPD["Update Center<br/>GitHub Releases + SHA-256"]
    UI --> SERVO["Rust Motor Stack<br/>html5ever · cssparser · taffy · cosmic-text"]
```

### Használt Rust technológiák (`Cargo.toml`)

| Réteg | Csomagok |
| :--- | :--- |
| **Fő webböngésző motor** | `wry 0.58` (`devtools`), `webview2-com 0.39`, `windows 0.62` |
| **Ablakozás & GPU UI** | `eframe 0.38`, `wgpu 30.0`, `bytemuck 1.25` |
| **HTML5 & CSS** | `html5ever 0.40`, `markup5ever_rcdom 0.40.1`, `cssparser 0.38`, `selectors 0.44` |
| **Layout & Tipográfia** | `taffy 0.16` (Flexbox / Grid), `cosmic-text 0.19` |
| **Hálózat, Adatok, Képek** | `reqwest 0.13` (`blocking`, `gzip`, `brotli`), `serde` / `serde_json`, `url 2.5`, `image 0.25` |

### Projekt felépítése

```text
ProjectBrowser/
├── assets/logo.ico             # Beágyazott többméretű Windows alkalmazásikon
├── build.rs                    # MSVC rc.exe ikon/verzió erőforrás + Setup payload beágyazás
├── src/
│   ├── main.rs                 # ProjectBrowser.exe belépési pont
│   ├── lib.rs                  # Könyvtári modulok
│   ├── bin/installer.rs        # ProjectBrowserSetup.exe (grafikus telepítő & Uninstall.exe)
│   ├── browser/                # Állapot, AdGuard, Google Drive szinkron, Chrome import, Updater
│   ├── webview/                # Edge WebView2 kezelő, letöltés dialógus, WebResourceRequested, PiP 2.0
│   ├── ui/                     # Böngészőkeret, címsor, ikonok, oldalsáv panelek (Sync, Downloads, AdGuard, Updates...)
│   ├── dom/, css/, layout/     # Saját Rust HTML5/CSS/Taffy/cosmic-text motor
│   ├── engine/, net/           # wgpu renderer & HTTP/URL segédek
├── tests/                      # Integrációs tesztek (engine_integration.rs)
├── publish_release.cmd         # 1 kattintásos teszt, build, SHA-256, version.json és kiadás
└── .github/workflows/          # GitHub Actions automata release build (release.yml)
```

---

## ⌨ Gyorsbillentyűk

| Billentyűkombináció | Művelet |
| :--- | :--- |
| **`Ctrl + T`** | Új lap megnyitása |
| **`Ctrl + W`** | Aktuális lap bezárása |
| **`Ctrl + L`** | Címsor kijelölése |
| **`Ctrl + J`** | Letöltések panel megnyitása / bezárása |
| **`F5`** / **`Ctrl + R`** | Oldal újratöltése |
| **`F11`** | Teljes képernyős mód váltása |
| **`F12`** | Edge WebView2 DevTools megnyitása |
| **`Alt + Balra / Jobbra`** | Vissza / Előre lépés |

---

## 🛠 Fordítás forrásból & Új kiadás készítése

### Helyi tesztelés és fordítás (Windows + MSVC Build Tools)

```powershell
cargo test --offline
cargo build --release --offline --bin ProjectBrowser
```

### Teljes kiadás készítése (`ProjectBrowser.exe` + `ProjectBrowserSetup.exe` + `version.json`)

Indítsd el a **`publish_release.cmd`** fájlt (vagy futtasd PowerShellből):

```powershell
.\publish_release.ps1 -Version "0.2.0" -Notes "Új funkciók és hibajavítások."
```

A szkript automatikusan lefuttatja a teszteket, lefordítja a `ProjectBrowser.exe`-t, beágyazza a grafikus `ProjectBrowserSetup.exe` telepítőbe, legenerálja a SHA-256 ellenőrző összeget (`dist/version.json`), és ha elérhető a `git` / `gh`, azonnal közzéteszi a [`ollmannpc/ProjectBrowser-Releases`](https://github.com/ollmannpc/ProjectBrowser-Releases/releases) oldalon.
