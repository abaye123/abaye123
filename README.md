### Hi there 👋
I am abaye 😊,
I like schnitzel and pizza.

🌐 [abaye.co](https://abaye.co) · 📦 [All my software](https://abaye.co/software)

---

## 🎯 Current Focus

**[Andruna](https://github.com/abaye123/andruna)** - running Android apps on Windows 11 as ordinary Windows programs. No emulator, no virtual machine, no Android image to boot: each app gets its own process, window, Start menu entry and Windows notifications, with Android's own runtime (ART) inside and everything between it and Windows written in Rust. First public alpha in preparation.

**[Shani Shvilin](https://shanishvilin.abaye.co)** (שני שבילין) - a filtered Android home screen for the phone and the car's multimedia unit, with a curated app store and an internal filter. Signed app catalog, per-app network policies, and an installer that runs from the browser (WebUSB), from a PC app, or by QR.

**[Toldot Gedolei Yisrael](https://abaye123.github.io/toldot-gedolei-yisrael/)** (תולדות גדולי ישראל) - short, fixed-format biographical cards of Torah sages and authors, where every fact records the sources behind it, so a source can be replaced and the affected content regenerated.

Around them, the tools I keep reaching for:

- **Rust** - for the parts that have to be fast and correct: Andruna's runtime bridge, Tauri backends, MCP servers.
- **Kotlin Multiplatform & Compose** - one codebase for desktop, Android and the web (Mailtice, Music Radio).
- **WinUI 3 & .NET 8** - Mica, full RTL support, and Fluent Design that actually works in Hebrew.
- **Tauri, Astro & TypeScript** - small, fast desktop apps and static sites with no third-party requests, so they work behind filtered networks.

---

## 🚀 Featured Projects

### 🪟 [Andruna](https://github.com/abaye123/andruna)
> Android apps on Windows 11, as real Windows programs

Every app runs in its own AppContainer, with sound, microphone, WebView2-backed web pages and native code (64-bit ARM code translated on x64 PCs). Built for x64 and ARM64 from day one, with a pool of pre-warmed processes, Binder over shared memory and zero-copy graphics.

`Rust` · `AOSP / ART` · `C++` · `Windows App SDK`

### 🚙 [Shani Shvilin](https://shanishvilin.abaye.co)
> A filtered home screen for the phone and the car - simple, clean and quiet

Home screen with Hebrew date, zmanim and Tefilat HaDerech, navigation and media tiles; a store of vetted apps where every APK is checked against the catalog's signature; an internal filter with modes from "offline" to "open"; and protection against removal. The [catalog](https://github.com/abaye123/shani-shvilin-catalog) is signed and updates devices in the field without a new app release.

`Kotlin` · `Jetpack Compose` · `Hilt` · `Ktor` · `SQLDelight` · `Android Device Owner` · `Astro` · `Tauri`

### 📜 [Toldot Gedolei Yisrael](https://github.com/abaye123/toldot-gedolei-yisrael)
> Biographies of Torah sages, with a source for every detail

Cards built from Wikidata, Hebrew Wikipedia, Seder HaDorot and Toldot Tannaim VeAmoraim, each fact stored as a claim with its provenance. Published as GitHub releases (a JSON bundle and one file per entry) and browsable on [the site](https://abaye123.github.io/toldot-gedolei-yisrael/).

`Python` · `JSON Schema` · `GitHub Pages`

### 🚗 [Derech Kohanim](https://derech-kohanim.dinobycloud.com)
> Live navigation for Kohanim - a clean route, planned in advance

Turn-by-turn navigation with Hebrew voice guidance that plans around restricted areas, with three strictness levels, and tells you up front if no clean route exists. Works on the web and as an Android app, falls back to an OSM-based map on filtered networks, and keeps navigating with no signal.

### 📬 [Mailtice](https://github.com/abaye123/Mailtice)
> All your mailboxes in one place

A unified inbox with notifications for Gmail, Outlook, Yahoo and any IMAP server, on Windows, macOS, Linux and Android, in Hebrew, Yiddish and English.

`Kotlin` · `Compose Multiplatform`

### 📚 [otzar-mcp](https://github.com/abaye123/otzar-mcp)
> Search the Otzar HaHochma library from Claude

A local, read-only MCP server: catalog search, full-text search with the app's own rules, and opening a book at a page.

`Rust` · `MCP`

### 📅 [Itim - Hebrew Calendar](https://github.com/abaye123/ItimHebrewCalendar)
> A Hebrew calendar for Windows that does what Microsoft forgot to

Dynamic tray icon with the Hebrew date, halachic times of day, a date converter that understands gematria, and a P/Invoke bridge to Go (`hebcal-go`).

`C#` · `Go` · `WinUI 3`

### 🖥️ More for public computers
[Kolsites](https://github.com/abaye123/Kolsites) (kiosk browser) · [ZerachExplorer](https://github.com/abaye123/ZerachExplorer) (secure file explorer) · [TapLingo](https://github.com/abaye123/TapLingo) (Click to Do translation)

---

## 📊 GitHub Stats

![](https://img.shields.io/github/followers/abaye123?label=Followers&style=for-the-badge&color=blue)
![](https://img.shields.io/github/stars/abaye123?label=Stars&style=for-the-badge&color=yellow)

[![Top GitHub committers in Israel](https://user-badge.committers.top/israel/abaye123.svg)](https://user-badge.committers.top/israel/abaye123)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=abaye123&theme=tokyonight&hide_border=true">
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=abaye123&hide_border=true">
  <img alt="GitHub Streak" src="https://streak-stats.demolab.com?user=abaye123&hide_border=true">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=abaye123&custom_title=GitHub+Stats&theme=neon&title_color=2f80ed&text_color=cccccc&icon_color=4c71f2&ring_color=2f80ed&border_color=e4e2e2&hide_border=false&locale=en&border_radius=4.5&card_width=466&hide_title=false&hide_rank=false&rank_icon=default&show_icons=false&include_all_commits=false&line_height=25&text_bold=true&disable_animations=false&number_format=short">
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=abaye123&custom_title=GitHub+Stats&theme=default&title_color=2f80ed&text_color=434d58&icon_color=4c71f2&ring_color=2f80ed&border_color=e4e2e2&hide_border=false&locale=en&border_radius=4.5&card_width=466&hide_title=false&hide_rank=false&rank_icon=default&show_icons=false&include_all_commits=false&line_height=25&text_bold=true&disable_animations=false&number_format=short">
  <img alt="GitHub Stats" src="https://github-stats-extended.vercel.app/api?username=abaye123&custom_title=GitHub+Stats&theme=default&title_color=2f80ed&text_color=434d58&icon_color=4c71f2&ring_color=2f80ed&border_color=e4e2e2&hide_border=false&card_width=466&text_bold=true">
</picture>

---

## 🛠️ My Stack

**Languages:** `Rust` · `Kotlin` · `C#` · `TypeScript` · `JavaScript` · `Python` · `Go` · `C++`  
**Desktop:** `WinUI 3` · `.NET 8` · `Tauri` · `Compose Multiplatform` · `WebView2`  
**Mobile:** `Android` · `Kotlin Multiplatform` · `Jetpack Compose` · `Material 3` · `Hilt` · `Ktor` · `SQLDelight`  
**Web:** `Astro` · `Vue` · `React` · `Next.js` · `Angular` · `Tailwind CSS` · `shadcn/ui`  
**Backend:** `Node.js` · `Fastify` · `Go` · `MCP servers`  
**Data:** `PostgreSQL` · `MySQL` · `SQLite` · `Prisma`  
**Tooling:** `GitHub Actions` · `Docker` · `Inno Setup` · `PowerShell` · code signing
