# 🚀 Emby & Jellyfin Home Swiper UI

<div align="center">

[![Latest Release](https://img.shields.io/github/v/release/sohag1192/Emby-Home-Swiper-UI?color=06b6d4&label=Latest%20Release&logo=github&style=flat-square)](https://github.com/sohag1192/Emby-Home-Swiper-UI/releases/latest)
[![Download Latest ZIP](https://img.shields.io/badge/Download-Release%20ZIP-10b981?style=flat-square&logo=archivebox&logoColor=white)](https://github.com/sohag1192/Emby-Home-Swiper-UI/releases/latest/download/Emby-Home-Swiper-UI.zip)
![GitHub stars](https://img.shields.io/github/stars/sohag1192/Emby-Home-Swiper-UI?style=flat-square&color=gold)
![Emby Version](https://img.shields.io/badge/Emby%20Web-4.9.1.80%20--%204.10.3.0+-52B54B?style=flat-square&logo=emby&logoColor=white)
![Tested Status](https://img.shields.io/badge/Tested%20on%20Emby-4.10.3.0%20Working-10b981?style=flat-square&logo=emby&logoColor=white)
![Jellyfin Version](https://img.shields.io/badge/Jellyfin%20Web-10.8.x%20--%2010.11.x+-AA5CC3?style=flat-square&logo=jellyfin&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Cinematic Cyber-Glass home banner carousel, live ratings & release year pills, direct zero-transcode external player HUD, and announcement cards for Emby & Jellyfin Web.**

[📥 Download](#-download--latest-release) • [🆕 Changelog](#-changelog--recent-fixes) • [📊 Matrix](#-version-matrix) • [📸 Preview](#-visual-preview) • [🛠️ Install](#%EF%B8%8F-installation) • [⚙️ Config](#%EF%B8%8F-configuration) • [🇧🇩 বাংলা গাইড](#-বাংলা-নির্দেশিকা-bangla-guide) • [💖 Support](#-support)

</div>

---

## 📖 Overview

**Emby Home Swiper UI** upgrades the default home grid (`#!/home`) into an interactive, full-width **Swiper Hero Carousel** powered by your server's native `ApiClient` with **zero external runtime dependencies**.

- 💎 **Cyber-Glass HUD:** Frosted dark acrylic pills, triple-gradient backdrop masking, pulsing status beacon, keyboard/TV focus rings, and responsive scaling across 4K TVs, desktops, and mobile.
- ⭐ **Live Metadata Badges:** Community Rating (`⭐ 8.5`), Release Year (`📅 2024`), Runtime, Content Rating (`PG-13`, `TV-MA`), and Genre tags with automatic logo-to-title fallback.
- 🎬 **External Player Launcher (`emby-player/v2`):** Direct-stream launch for PotPlayer, MPV, VLC, IINA, MX Player, nPlayer, and Infuse with **offline vector SVG icons** and toast error feedback.
- 📢 **Notice Card Suite (`text_sider`):** 6 responsive announcement/BDIX notice templates for item detail pages (`#!/item?id=...`).
- ✅ **Verified Compatibility:** Tested and confirmed working on **Emby Web `4.10.3.0`** (`4.9.1.80` – `4.10.3.0+`) and **Jellyfin Web `10.8.x` – `10.11.x+`**.

---

## 📥 Download & Latest Release

<div align="center">

[![Download Latest ZIP](https://img.shields.io/badge/📥%20Download-Latest%20Release%20(.ZIP)-10b981?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sohag1192/Emby-Home-Swiper-UI/releases/latest/download/Emby-Home-Swiper-UI.zip)
[![View All Releases](https://img.shields.io/badge/🏷️%20Releases-Tags%20&%20Archives-6366f1?style=for-the-badge&logo=git&logoColor=white)](https://github.com/sohag1192/Emby-Home-Swiper-UI/releases)
[![Direct Source ZIP](https://img.shields.io/badge/⚡%20Source-(main.zip)-0ea5e9?style=for-the-badge&logo=archivebox&logoColor=white)](https://github.com/sohag1192/Emby-Home-Swiper-UI/archive/refs/heads/main.zip)

</div>

---

## 🆕 Changelog & Recent Fixes

### 🚀 Latest Updates (UI/UX, Live `crx` Sync & Reliability)
- **Tested on Emby `4.10.3.0`:** Verified live on Emby Web `4.10.3.0` with zero console/network errors across the Home Banner Carousel and External Player HUD.
- **Home Swiper V3 Synced from Live `crx` (`v13`):**
  - Added unified **"Latest Added"** hero deck (`isLatestDeck`) across all permitted libraries using parallel API loading and `DateLastContentAdded,DateCreated` sorting (up to 30 latest items, 3s rotation, 30s smart cache TTL).
  - Upgraded UI to `9999px` frosted pills, dynamic vertical pagination bullets (`dynamicBullets: true`), sleeker synopsis typography clamping (`3` lines desktop / `2` lines mobile), and auto-hiding fallback if `hitcounter` is offline.
  - Fixed left `<` navigation arrow overlapping titles/logos on 1280×720 viewports by tightening arrow size (`44px`) and adding horizontal gutter clearance (`70px`).
- **UX & Accessibility Polish (`v3` & `v2`):**
  - Enabled keyboard arrow navigation (`keyboard: { enabled: true }`) and fixed initial slide `tabindex` so `PLAY` / `MORE` buttons work immediately with Tab or TV D-pad remotes.
  - Added Cyber-Glass `:focus-visible` glow rings, `:active` tactile press animations, ARIA labels, and `@media (prefers-reduced-motion: reduce)` support.
- **External Player HUD (`emby-player/v2`):**
  - Synced live `crx` SPA lifecycle observer (`getMainDetailButtons`, `scheduleMount`, `initObserver`, `getCurrentItemId`) so player buttons reliably re-mount across Season/Episode transitions.
  - Added `sn-toast-error` alerts, unified `try...catch` click error handling, `:focus-visible` rings, null-safe `ApiClient` guards, and wider grid cells (`156px` min) so player names never clip.
- **Text Sider Suite Complete Upgrade (`text_sider/` — All 7 Templates + `demo.html`):**
  - Added top-of-file `SN_*_CONFIG` blocks across all 7 HTML modules (`VIP Notice & Login UI`, `Aurora Glass`, `Cyber Neon`, `Multi-Slide Carousel`, `No Slider`, `Slider Ticker`, `Warning Box`) for 1-line link/text customization.
  - Updated all templates with Emby `4.10.3.0+` `.itemView` active-page selectors, Google Font `'Hind Siliguri'` `@import`, `:focus-visible` focus rings, `@media (prefers-reduced-motion: reduce)`, `Telegram Group` + `Telegram Channel` + `SN File Server` CTAs, and `rel="noopener noreferrer"` security.
  - Fixed `Multi-Slide Carousel` hover-pause timer sync and upgraded [`text_sider/demo.html`](text_sider/demo.html) into a 7-template interactive studio with 1-click full production code export.
- **Core Fixes & Cleanup:**
  - Fixed RequireJS `playbackManager` crash in `playlistener` and restored `morelistener` across V1, V2, and V3 scripts; fixed `ApiClient.serverId()` safety check in `Jellyfin/jellyfin/main.js`.
  - Upgraded `home-swiper-v2/home_rating with year.js` to Cyber-Glass UI, updated Bengali copy in `text_sider/`, updated `screenshots/screenshot1.png`, and removed obsolete files.

---

## 📊 Version Matrix

| Feature | Home Slider V1 | Home Swiper V2 | Home Swiper V3 (Cyber-Glass) |
| :--- | :---: | :---: | :---: |
| **Fanart Backdrops & Logos** | ✅ Basic | ✅ Enhanced | ✅ Triple-Gradient Mask + Fallback |
| **Ratings, Year & Cert Pills** | ❌ None | ✅ Classic / Glow | ✅ Frosted Cyber-Glass Pills |
| **Pulsing Live Beacon** | ❌ None | ⚠️ Optional | ✅ Emerald Glow Beacon |
| **Keyboard & Focus UX** | ⚠️ Basic | ✅ Improved | ✅ Full D-Pad / Focus Rings |
| **Multi-Event Auto Mount** | ⚠️ Single | ✅ Fail-Safe Loop | ✅ Fail-Safe Loop |

---

## 📸 Visual Preview

<div align="center">

![Emby Home Swiper UI & Cinematic Carousel](screenshots/screenshot1.png)

<br/>

![VIP Notice Card & Direct Stream External Player HUD](screenshots/vip-notice-player-preview.png)

</div>

---

## 📂 Repository Structure

```text
Emby-Home-Swiper-UI/
├── home-swiper-v3/
│   └── home.js                  # 🚀 Latest Cyber-Glass Swiper V3 (Recommended)
├── home-swiper-v2/
│   ├── home-swiper.js           # 🌟 Enhanced Swiper V2 (Frosted glass & metadata)
│   └── home_rating with year.js # ⭐ Ratings & Year Edition (Cyber-Glass V2)
├── home-sider-v1/
│   └── home.js                  # 📦 Lightweight classic V1 slider
├── emby-player/v2/
│   └── emby_launch_player.js    # 🎬 Cyber-Glass External Player HUD (Offline SVGs)
├── Jellyfin/                    # 🍇 Jellyfin Web theme, main.js & script.sh
├── text_sider/                  # 📢 All 7 Announcement/Login HTML Templates + demo.html
│   ├── VIP Notice & Login UI.html
│   ├── Text Aurora Glass Box.html
│   ├── Text Cyber Neon Slider.html
│   ├── Text Multi-Slide Carousel.html
│   ├── Text No Slider Box.html
│   ├── Text Slider Box.html
│   ├── Text Warning Box.html
│   └── demo.html                # 🎨 7-Template Interactive Preview & Code Studio
├── screenshots/
│   ├── screenshot1.png                # 📸 Home Hero Swiper Preview
│   └── vip-notice-player-preview.png  # 📸 VIP Notice & External Player HUD Preview
├── download-homejs.bat          # 🪟 Windows 1-Click Installer
└── setup-swiper.sh              # 🐧 Linux / Docker 1-Click Installer
```

---

## 🛠️ Installation

### 1. ⚡ Automated 1-Click Install (Recommended)
- **Windows:** Place [`download-homejs.bat`](download-homejs.bat) inside your Emby `dashboard-ui` folder and double-click to run.
- **Linux / Docker:**
  ```bash
  cd /path/to/emby/system/dashboard-ui/
  curl -sSL https://raw.githubusercontent.com/sohag1192/Emby-Home-Swiper-UI/main/setup-swiper.sh | bash
  ```

### 2. 📦 Manual Setup (Emby Web)
1. Locate your `dashboard-ui` directory:
   - **Windows:** `C:\Users\<User>\AppData\Roaming\Emby-Server\system\dashboard-ui\`
   - **Linux:** `/opt/emby-server/system/dashboard-ui/`
   - **Docker:** `/system/dashboard-ui/`
2. Copy your chosen script (recommended: [`home-swiper-v3/home.js`](home-swiper-v3/home.js)) to `dashboard-ui/home.js`.
3. *(Optional)* Copy [`emby-player/v2/emby_launch_player.js`](emby-player/v2/emby_launch_player.js) to `dashboard-ui/emby-player/emby_launch_player.js`.
4. Add before `</body>` in `dashboard-ui/index.html`:
   ```html
   <script src="home.js" defer></script>
   <script src="emby-player/emby_launch_player.js" defer></script>
   ```
5. Hard refresh your browser (`Ctrl + F5`) and open `#!/home`.

<details>
<summary><b>📢 VIP Notice, Login UI Edit Guide, Jellyfin Web & Tampermonkey</b></summary>

- **🌌 VIP Notice + Cyber-Aurora Login UI (`text_sider/VIP Notice & Login UI.html`):**
  1. **How to Add:** Open [`text_sider/VIP Notice & Login UI.html`](text_sider/VIP%20Notice%20%26%20Login%20UI.html), copy all its contents (`SN_UI_CONFIG` + `<style>` + `<script>`), and paste right before `</body>` in `dashboard-ui/index.html`.
  2. **How to Edit Login & VIP Notice:** Modify `window.SN_UI_CONFIG` at the **very top** of the pasted code:
     - `loginUi`: Change `showTopStrip` (top notice bar above user cards), `brandLogoUrl`, `brandTitle`, `statusBadge`, `welcomeText`, `ispAlertBn`, `ispAlertEnShort`, `ispAlertEn`, `chips`, `telegramGroupUrl`, `telegramChannelUrl`, `fileServerUrl`, `developerName`, `facebookUrl`, `githubUrl`.
     - `vipNotice`: Change `titleBn`, `titleEn`, `statusBadge`, `messageBn`, `messageEn`, `fileServerUrl`, `telegramGroupUrl`, `telegramChannelUrl`.
     - `detailEnhancements`: Set `enableDownloadButton` / `enableHitCounter` to `true` or `false`.
     - To change login background/button colors, edit `body.sn-login-active` and `.sn-login-hero-card` inside `<style>`.
- **All 7 `text_sider/` Templates + Interactive Studio ([`text_sider/demo.html`](text_sider/demo.html)):**
  - Open [`text_sider/demo.html`](text_sider/demo.html) in any browser to preview all 7 cards across Desktop/Tablet/Mobile and click **Copy Production Code**, or open any individual `.html` file in [`text_sider/`](text_sider/) to customize its top `SN_*_CONFIG` block and paste before `</body>` in `dashboard-ui/index.html`.
- **Jellyfin Web (`10.8.x – 10.11.x+`):** Copy [`Jellyfin/jellyfin/`](Jellyfin/jellyfin/) to your Jellyfin web root (`jellyfin-crx/`) or run [`Jellyfin/script.sh`](Jellyfin/script.sh).
- **Tampermonkey / Violentmonkey:**
  ```javascript
  // ==UserScript==
  // @name         Emby Home Swiper UI (V3 Cyber-Glass)
  // @match        *://*/web/index.html*
  // @require      https://raw.githubusercontent.com/sohag1192/Emby-Home-Swiper-UI/main/home-swiper-v3/home.js
  // @grant        none
  // ==/UserScript==
  ```

</details>

---

## ⚙️ Configuration

Edit `HomeSwiper.start()` at the top of `home.js` to customize sorting, library filters, and slide timing:

```javascript
this.itemQuery = {
    IncludeItemTypes: "Movie,Series",          // "Movie", "Series", "BoxSet"
    SortBy: "DateLastContentAdded,DateCreated", // Shows new episodes & movies first
    SortOrder: "Descending",
    Limit: 30
};
this.slideDelay = 3000; // Rotation interval in ms (3000 = 3s)
this.showItemNum = 30;  // Slides per category
```

---

## 🇧🇩 বাংলা নির্দেশিকা (Bangla Guide)

<details>
<summary><b>📌 বাংলায় দ্রুত সেটআপ ও বৈশিষ্ট্য দেখতে এখানে ক্লিক করুন</b></summary>

1. [**`Emby-Home-Swiper-UI.zip`**](https://github.com/sohag1192/Emby-Home-Swiper-UI/releases/latest/download/Emby-Home-Swiper-UI.zip) ডাউনলোড করুন অথবা [`home-swiper-v3/home.js`](home-swiper-v3/home.js) ফাইলটি আপনার Emby সার্ভারের `dashboard-ui/` ফোল্ডারে রাখুন।
2. `dashboard-ui/index.html` ফাইলের `</body>` ট্যাগের ঠিক আগে যুক্ত করুন:
   ```html
   <script src="home.js" defer></script>
   ```
3. ব্রাউজারে **Ctrl + F5** চেপে হার্ড রিফ্রেশ দিন এবং `#!/home` পেজে যান।
4. এক্সটার্নাল প্লেয়ার (PotPlayer / VLC / MPV) চালু করতে চাইলে `emby-player/v2/emby_launch_player.js` একইভাবে যুক্ত করুন।
5. **ভিআইপি নোটিশ ও লগইন পেজ যোগ/এডিট করবেন যেভাবে:**
   - [`text_sider/VIP Notice & Login UI.html`](text_sider/VIP%20Notice%20%26%20Login%20UI.html) ফাইলের সম্পূর্ণ কোড কপি করে `dashboard-ui/index.html`-এর `</body>` ট্যাগের ঠিক আগে পেস্ট করুন।
   - লগইন পেজের টেক্সট, লোগো (`brandLogoUrl`), আইএসপি সতর্কবার্তা (`ispAlertBn` / `ispAlertEn`), টেলিগ্রাম ও ফাইল সার্ভার লিংক পরিবর্তন করতে কোডের একদম উপরের `window.SN_UI_CONFIG` অংশটি এডিট করুন এবং **Ctrl + F5** দিয়ে রিফ্রেশ করুন।

</details>

---

## 🧪 Troubleshooting

<details>
<summary><b>Common Issues & Quick Fixes</b></summary>

- **Banner not showing:** Confirm you are on `#!/home`, `home.js` has `defer`, and `ApiClient` is defined in browser console (`F12`).
- **Missing logos/backdrops:** Ensure items are identified with Backdrop and Logo images in Emby metadata (missing logos auto-fallback to text titles).
- **Reset after Emby server update:** Server updates overwrite `index.html`; re-add the `<script>` line or re-run the installer script.

</details>

---

## 💖 Support

If this project helps your media server, consider giving it a ⭐ on GitHub!

<div align="center">

| Method | Details | Link |
| :--- | :--- | :---: |
| 💎 **Crypto (SOL / USDT)** | `9YEThZFaqmqPbPJt8f4jLxPKELMzUmgncsrqvCv44BjE` | <a href="#crypto-wallet"><img src="https://img.shields.io/badge/Crypto-Wallet-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Crypto" /></a> |
| 📱 **bKash / Nagad** | Bangladesh (Contact on Telegram) | <a href="https://t.me/Md_Sohag_Rana" target="_blank"><img src="https://img.shields.io/badge/Telegram-@Md__Sohag__Rana-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a> |
| ☕ **Buy Me A Coffee** | Global Developer Support | <a href="https://rootbd.xyz" target="_blank"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black" alt="Coffee" /></a> |
| 📬 **Email** | [sohag1192@gmail.com](mailto:sohag1192@gmail.com) | [GitHub Issues](https://github.com/sohag1192/Emby-Home-Swiper-UI/issues) |

</div>

<a id="crypto-wallet" name="crypto-wallet"></a>
```bash
9YEThZFaqmqPbPJt8f4jLxPKELMzUmgncsrqvCv44BjE
```

### 🔗 Related Tools & Credits
- **Related Projects:** [Emby to Telegram Bot](https://github.com/sohag1192/emby-to-telegram) • [Emby Duplicate Finder](https://github.com/sohag1192/emby-duplicate-finder)
- **Credits:** [Nolovenodie/emby-crx](https://github.com/Nolovenodie/emby-crx) • [frostyleave/emby-crx-for-jellyfin](https://github.com/frostyleave/emby-crx-for-jellyfin) • [bpking1/embyExternalUrl](https://github.com/bpking1/embyExternalUrl)
- **License:** [MIT License](LICENSE)

<div align="center">

<a href="https://star-history.com/#sohag1192/Emby-Home-Swiper-UI&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=sohag1192/Emby-Home-Swiper-UI&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=sohag1192/Emby-Home-Swiper-UI&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=sohag1192/Emby-Home-Swiper-UI&type=Date" />
 </picture>
</a>

<br/><br/>

Made with ❤️ for the global Emby Community • যদি রিপোজিটরিটি আপনার কাজে লাগে তবে একটি স্টার (⭐) দিতে ভুলবেন না!

<sub>Copyright © 2026 <b><a href="https://github.com/sohag1192">Md Sohag Rana</a></b>. All rights reserved.</sub>

</div>
