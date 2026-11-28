<div align="center">

<img src="assets/logo/fluxdown_logo.png" alt="FluxDown Logo" width="128" />

# FluxDown

### 下載，全面加速。

*極速多協定下載管理器 —— 免費開源的 IDM 替代方案。*

[![Latest Release](https://img.shields.io/github/v/release/zerx-lab/FluxDown?style=flat-square&color=06b6d4&label=release)](https://github.com/zerx-lab/FluxDown/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zerx-lab/FluxDown/total?style=flat-square&color=22c55e)](https://github.com/zerx-lab/FluxDown/releases)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20NAS%20%7C%20Android%20%7C%20iOS-8b5cf6?style=flat-square)](#安裝)
[![Rust](https://img.shields.io/badge/engine-Rust-f74c00?style=flat-square&logo=rust)](native/engine)
[![GPUI](https://img.shields.io/badge/desktop-GPUI-f74c00?style=flat-square&logo=rust)](crates/app)
[![Mobile](https://img.shields.io/badge/mobile-Kotlin%20%2B%20Swift-02569B?style=flat-square)](mobile)
[![MCP Server](https://glama.ai/mcp/servers/zerx-lab/FluxDown/badges/score.svg)](https://glama.ai/mcp/servers/zerx-lab/FluxDown)

[![Awesome Rust](https://img.shields.io/badge/Awesome-Rust-orange?logo=rust&style=flat-square)](https://github.com/rust-unofficial/awesome-rust#utilities)
[![Awesome Windows](https://img.shields.io/badge/Awesome-Windows-0078D4?style=flat-square)](https://github.com/thechampagne/awesome-windows#utilities)
[![Awesome Free Apps](https://img.shields.io/badge/Awesome-Free%20Apps-22c55e?style=flat-square)](https://github.com/Axorax/awesome-free-apps#download-managers)
[![Android FOSS](https://img.shields.io/badge/Android-FOSS-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/offa/android-foss#-downloader--manager)
[![Open Source Android](https://img.shields.io/badge/Open%20Source-Android%20Apps-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/pcqpcq/open-source-android-apps/blob/master/categories/tools.md)
[![Portainer](https://img.shields.io/badge/Portainer-Template-13BEF9?style=flat-square&logo=portainer&logoColor=white)](https://portainer-templates.as93.net/fluxdown)
[![Unraid CA](https://img.shields.io/badge/Unraid-CA-F15A2C?style=flat-square)](https://github.com/selfhosters/unRAID-CA-templates/blob/master/templates/fluxdown.xml)
[![Chinese Indie Dev](https://img.shields.io/badge/Chinese%20Indie-Dev-ef4444?style=flat-square)](https://github.com/1c7/chinese-independent-developer)

[**官網**](https://fluxdown.com) · [**下載**](https://fluxdown.com/#download) · [**更新日誌**](https://fluxdown.com/changelog) · [**常見問題**](https://fluxdown.com/faq) · [**意見回饋**](https://fluxdown.com/feedback)

**繁體中文** | [English](README.en.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

</div>

---

> [!IMPORTANT]
> **關於本 Fork（`ZLO-25/FluxDown`）**
> 本 repo 為上游 [zerx-lab/FluxDown](https://github.com/zerx-lab/FluxDown) 的安全與隱私加固分支，僅同步上游**穩定版 tag**（目前同步至 `v0.6.8`），不追開發中的預覽程式碼。
> - **安裝指南**：[**FORK-INSTALL.md**](FORK-INSTALL.md) —— 在新 Windows 電腦上從 GitHub Actions 編譯、下載、SHA-256／VirusTotal 驗證到設定與自編 Chrome 擴充功能的完整步驟
> - **差異與維護**：[**FORK.md**](FORK.md) —— 本 fork 的安全加固清單（匿名統計預設關閉、aria2 無 token 拒絕 `dir`、Windows 更新包 Authenticode 比對、可覆寫更新站點、`dash-mpd` 升級）、已知套件通報與上游同步方式
> - **附加工具**：[**`fork-tools/轉成MP3.bat`**](fork-tools/轉成MP3.bat) —— 將影片音軌另存為 MP3 的獨立批次腳本（支援拖放或資料夾批次轉換）
> - **使用注意**：**請勿在 App 內按「更新」**（並維持關閉「靜默自動更新」），否則會安裝官方版覆蓋本 fork；Chrome 擴充功能請載入本 repo 自編版，**勿同時安裝線上商店版**。

## 亮點

- **動態下載加速** —— Rust + Tokio 引擎，具備自適應分段與慢速分段接管機制
- **多協定支援** —— HTTP/HTTPS、FTP、BitTorrent、eD2K、HLS 與 DASH 串流媒體
- **一套引擎，多種用戶端** —— 原生 GPUI 桌面版、Kotlin Android 與 SwiftUI iOS 應用程式、React Web 管理介面與 CLI
- **瀏覽器整合** —— Chrome / Edge / Firefox 擴充功能，搭載三層下載攔截引擎，另提供使用者腳本
- **AI 代理就緒** —— 內建 MCP（Model Context Protocol）伺服器，讓 Claude、Cursor 等 AI 用戶端直接管理下載
- **自動化與遠端管理** —— RSS 訂閱、排程佇列、Webhook、外掛，以及選用的 FluxCloud 裝置協同
- **本機優先** —— 免費開源、無廣告，本機下載無需帳號，續傳狀態預設儲存在本機

## 功能特色

| 特色 | 說明 |
|---|---|
| **Rust 驅動引擎** | 桌面版、行動版、伺服器與獨立 CLI 宿主共用 Rust + Tokio 引擎，不依賴 UI 或 FFI |
| **智慧分段** | 執行期動態拆分分段，閒置 worker 自動接管慢速分段 |
| **多協定支援** | HTTP/HTTPS、FTP、BitTorrent（DHT/UPnP/磁力連結）、eD2K（伺服器 + Kad DHT 尋源、MD4 校驗）、HLS（AES 解密）、DASH 專屬引擎 |
| **佇列與速度控制** | 命名佇列、排程調度與 Token bucket 全域限速 |
| **持久化與續傳** | 預設使用 SQLite（WAL 模式），伺服器部署可使用 PostgreSQL；可從已持久化的狀態恢復下載 |
| **瀏覽器整合** | 下載攔截、串流媒體資源嗅探、Alt+Click 略過、右鍵傳送與連線診斷 |
| **桌面與 Web 介面** | GPUI 桌面版與 React Web 管理介面，支援深淺主題、自訂主題、任務詳情與分段視覺化；桌面系統匣圖示可在關閉視窗後持續提供服務 |
| **RSS 與自動化** | 訂閱篩選、無人值守下載、JavaScript 外掛、受管 FFmpeg/yt-dlp 元件與任務事件 Webhook |
| **遠端裝置** | 選用的 FluxCloud 帳號、設定同步與遠端任務管理，以及區域網路裝置配對與直連 |
| **API 與 CLI** | REST/OpenAPI、aria2 相容 JSON-RPC、內含 12 個工具的 MCP，以及適用於腳本或獨立下載的 CLI |

**隱私說明：** 本機下載不需要 FluxCloud 帳號，雲端功能皆為選用。在本 fork 中，匿名安裝與每日活躍統計（`analytics_enabled`）於全平台與資料庫皆**預設關閉（opt-in）**，未手動開啟前不會產生識別碼或對外上報（且本 repo 的 `Fork Windows build` 產物未內建統計金鑰，即使開啟亦不會送出）；該統計本身亦不含任何下載或任務資訊。BitTorrent 防吸血違規證據回報同樣**預設關閉**，須登入帳號並於介面明確同意才會啟用（私有種子永不上報，亦不含檔名、路徑或種子名稱）。

## FluxDown vs. IDM

| | FluxDown | IDM |
|---|:---:|:---:|
| 價格 | **免費開源** | $24.95 + 續約費用 |
| 開源 | 是（AGPL-3.0） | 否 |
| 平台 | Windows / macOS / Linux / NAS / Android / iOS | 僅限 Windows |
| BitTorrent 與磁力連結 | 支援 | 不支援 |
| eD2K / eMule 連結 | 支援 | 不支援 |
| HLS / DASH 串流媒體 | 支援 | 部分支援 |
| 動態分段 | 支援 | 支援 |
| 瀏覽器擴充功能 | Chrome / Edge / Firefox | 支援 |
| 廣告 | **無** | — |

## 安裝

> **本 Fork 安裝方式**：本 repo 不發布 GitHub Release。若要安裝包含安全加固的 Windows 免安裝版與自編 Chrome 擴充功能，請透過本 repo Actions 的 **Fork Windows build** 產出並下載 Artifact，完整驗證與設定步驟請見 [**FORK-INSTALL.md**](FORK-INSTALL.md)（安裝後請勿點選 App 內的「更新」，以免被官方版覆蓋）。

以下為上游官方版的發布管道（[**GitHub Releases**](https://github.com/zerx-lab/FluxDown/releases/latest) 或 [**fluxdown.com**](https://fluxdown.com/#download)）：

| 平台 | 安裝套件 |
|---|---|
| **Windows**（x64 / ARM64） | `setup.exe` 安裝程式 · 免安裝版 `.zip` |
| **macOS**（Intel / Apple Silicon） | `.dmg` · 免安裝版 `.tar.gz` |
| **Linux**（x64） | `.AppImage` · `.deb` · Arch `.pkg.tar.zst` · 免安裝版 `.tar.gz` |
| **Android**（arm64-v8a / armeabi-v7a / x86_64） | 分架構 `.apk` · 通用 `.apk` |
| **iOS**（arm64） | TestFlight 公測版（商店版，不含 BT/eD2K/外掛） · 側載完整版未簽章 `.ipa`（AltStore / SideStore / Sideloadly） |
| **NAS / 伺服器**（無頭模式，x64 / ARM64） | [Docker](https://ghcr.io/zerx-lab/fluxdown-server) · 群暉 DSM 6/7 `.spk` · QNAP `.qpkg` · 飛牛 fnOS `.fpk` · OpenWrt `.apk`（25.12 起）/ `.ipk` · Unraid CA 範本 · CasaOS / ZimaOS 應用商店 |

### 瀏覽器擴充功能

> **本 Fork 使用者注意**：請優先依 [**FORK-INSTALL.md**](FORK-INSTALL.md) 下載本 repo `Fork Windows build` 產出的 `FluxDown-fork-chrome-extension`，以開發人員模式載入未封裝項目（程式碼固定於本 repo 版本、不會自動更新），**請勿同時安裝下方線上商店版**（兩者 ID 相同，會互相覆蓋）。

安裝擴充功能後，FluxDown 會自動接管瀏覽器下載（以下為上游官方商店連結）：

[<img src="https://img.shields.io/badge/Chrome-Web%20Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store" />](https://chromewebstore.google.com/detail/fluxdown/meleenglfggcmcajknpeeeiobnpfmahc)
[<img src="https://img.shields.io/badge/Edge-Add--ons-0078D4?style=for-the-badge&logo=microsoftedge&logoColor=white" alt="Edge Add-ons" />](https://microsoftedge.microsoft.com/addons/detail/fluxdown/nglkkjbogjghekbhhcnccnpfedjbdhhd)
[<img src="https://img.shields.io/badge/Firefox-Add--ons-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox Add-ons" />](https://addons.mozilla.org/firefox/addon/fluxdown)

擴充功能透過 Native Messaging 連線至桌面端 agent。另有 [Tampermonkey 使用者腳本](userscript/) 可供使用。

### NAS / 伺服器

目前的無頭服務採用 **`fluxdown-agent --server` + `fluxdownd`**，並內嵌 Web 管理介面。Docker 映像檔維持 `ghcr.io/zerx-lab/fluxdown-server` 名稱。

複製本 repo 後，可使用內附的 [Compose 設定](docker/docker-compose.yml)：

```shell
docker compose -f docker/docker-compose.yml up -d
```

開啟 `http://<伺服器>:17800/`，在首次啟動精靈中設定存取金鑰。金鑰須為 8–128 個 ASCII 可見字元，且同時包含英文字母與數字。請先在可信網路完成初始化再對外開放服務；遠端存取應搭配 HTTPS 反向代理。

- server 模式預設監聽 `[::]:17800`（IPv4 + IPv6，無 IPv6 時回退至 `0.0.0.0`），可透過 `FLUXDOWN_BIND` 修改。
- 無人值守部署可透過部署環境變數或密鑰管理器提供 `FLUXDOWN_TOKEN`，請勿將真實金鑰寫入提交的檔案。此變數僅在尚未設定金鑰時於初始化階段生效。
- 請持久化 `/data`（資料庫、日誌、存取金鑰）與 `/root/Downloads`（下載檔案）。內附 Compose 設定使用命名資料卷，下載目錄對應至宿主機的 `docker/downloads/`。
- 若下載硬碟需要休眠，建議將 `/data` 放置於 SSD 或快取儲存池。
- 原生部署須將 `fluxdown-agent` 與 `fluxdownd` 置於同一目錄。

## CLI 與 HTTP API

`fluxdown` CLI 預設透過 HTTP API 連線至執行中的桌面端或伺服器。桌面端需先於「設定 → API 服務」啟用管理 API。透過 `FLUXDOWN_TOKEN` 提供存取金鑰，並透過 `FLUXDOWN_URL` 或 `--url` 指定遠端伺服器。

```shell
fluxdown ping
fluxdown add "https://example.com/file.zip"
fluxdown --json list

# 獨立模式：直接內嵌引擎，不連線至服務
fluxdown add --local "https://example.com/file.zip"
```

獨立模式無法與執行中的引擎共用資料目錄，請先停止使用該目錄的服務。

| 介面 | 端點 | 用途 |
|---|---|---|
| REST 管理 API | `/api/v1/*` | 任務、佇列、RSS 等管理操作 |
| OpenAPI | `/api/v1/openapi.json` | 機器可讀的 API 規格 |
| aria2 相容 JSON-RPC | `/jsonrpc`（HTTP / WebSocket） | 整合 aria2 相容用戶端 |
| MCP | `/mcp` | AI 代理工具 |
| 官方 UI 協定 | `/rpc`（WebSocket） | GPUI/Web 閘道，與 aria2 API 不同 |

桌面端預設監聽 `127.0.0.1:17800`，管理 API 與 MCP 需手動開啟；server 模式預設同時啟用兩者，並要求提供存取金鑰。**本 fork 安全加固**：未設定存取金鑰（token）時，`aria2.addUri` 與 `aria2.addTorrent` 會拒絕帶有 `dir` 的請求，防止本機未授權呼叫者將檔案寫入任意目錄。REST 契約詳見 [OpenAPI 規格](website-v2/public/openapi.json)。

## MCP 伺服器（Model Context Protocol）

FluxDown 內建 **MCP 伺服器**，讓 AI 代理（Claude Desktop、Cursor、Cline 等）能透過 [Model Context Protocol](https://modelcontextprotocol.io) 管理下載。此實作為無狀態 **Streamable HTTP** 子集（`POST /mcp` 上的 JSON-RPC 2.0），共用同一個 API 連接埠，無需額外的 MCP 程序。

- **端點**：桌面端預設組態為 `http://127.0.0.1:17800/mcp`；無頭部署請使用伺服器位址
- **驗證**：Bearer token（`Authorization: Bearer <token>` 或 `X-FluxDown-Token`），與管理 API 共用
- **啟用方式**：設定 → API 服務 → 開啟 *MCP 端點*（將自動產生 token）；無頭伺服器預設啟用

### 工具（12 個）

| 工具 | 說明 |
|---|---|
| `download_add` | 新增下載任務（HTTP/HTTPS、FTP、磁力連結、BitTorrent） |
| `download_list` | 列出任務（含進度/速度/狀態），可依狀態篩選 |
| `download_get` | 依 ID 查詢單一任務 |
| `download_pause` / `download_resume` | 暫停 / 恢復單一任務 |
| `download_pause_all` / `download_resume_all` | 暫停 / 恢復全部任務 |
| `download_remove` | 移除任務，可選擇一併刪除磁碟檔案 |
| `queue_list` | 列出命名佇列及其設定 |
| `rss_list` | 列出 RSS 訂閱及其設定與執行狀態 |
| `rss_add` | 新增 RSS 訂閱並開始定時輪詢 |
| `rss_remove` | 刪除 RSS 訂閱及其已收集項目 |

### 用戶端設定

```json
{
  "mcpServers": {
    "fluxdown": {
      "url": "http://127.0.0.1:17800/mcp",
      "headers": { "Authorization": "Bearer <your-token>" }
    }
  }
}
```

MCP 層實作於 [`native/api/src/mcp.rs`](native/api/src/mcp.rs)，與 REST 管理 API、aria2 相容 JSON-RPC 共用同一個 `ApiHost` trait。

## 架構

**一套 Rust 下載引擎，多個宿主與用戶端。** 桌面端鏈路為 `fluxdown-desktop → fluxdown-agent → fluxdownd`；無頭部署複用 agent 與 daemon，提供 React Web 管理介面。原生 Android / iOS 用戶端透過 UniFFI（`native/mobile`）接入，本機下載使用程序內嵌的 agent + daemon，遠端主機則走 `/rpc`。

```mermaid
flowchart TD
    UI["GPUI 桌面版"] -->|"WebSocket /rpc"| AGENT["fluxdown-agent — UI 閘道與桌面外殼"]
    WEB["React Web 介面"] -->|"WebSocket /rpc"| AGENT
    EXT["瀏覽器擴充功能 (WXT)"] -->|Native Messaging| NMH["fluxdown_nmh"]
    NMH --> AGENT
    CLI["fluxdown CLI"] -->|"HTTP API"| AGENT
    AGENT -->|"含驗證的 JSON-RPC"| DAEMON["fluxdownd — 下載核心"]
    DAEMON --> ENGINE["fluxdown_engine"]
    MOBILE["原生 Android / iOS"] -->|"UniFFI"| CORE["fluxdown_mobile"]
    CORE -->|"程序內或遠端"| AGENT
    LOCAL["fluxdown add --local"] --> ENGINE
    ENGINE --> PROTOCOLS["HTTP/HTTPS, FTP, BitTorrent, eD2K, HLS, DASH"]
    ENGINE --> DB[("SQLite / PostgreSQL")]
```

- **daemon 掌管下載事實：** 引擎、下載資料庫、佇列、RSS、外掛與 Webhook。
- **agent 負責外部整合：** UI 閘道、FluxCloud 帳號與同步、裝置協同、瀏覽器攔截、桌面系統匣與生命週期管理。
- **共用協定契約：** `native/protocol` 定義與傳輸無關的 DTO、方法與事件；`native/api` 透過 `ApiHost` 提供 REST、aria2 與 MCP，不依賴引擎。
- **引擎獨立性：** 透過 `EventSink` 與 `HostSelection` 對接宿主。同一資料目錄同時僅允許單一引擎寫入；架構圖呈現的是可選宿主，並非多個宿主同時寫入同一資料庫。

| 層級 | 技術棧 | 路徑 |
|---|---|---|
| 桌面 UI | Rust + GPUI；應用程式組裝與功能 crate | [`crates/`](crates)、[`crates/app/`](crates/app) |
| agent / daemon | UI 閘道與無頭宿主 / 下載核心 | [`native/agent/`](native/agent)、[`native/daemon/`](native/daemon) |
| 共用協定 / HTTP API | JSON-RPC DTO / REST、aria2、MCP 轉接層 | [`native/protocol/`](native/protocol)、[`native/api/`](native/api) |
| 下載引擎 | Rust + Tokio，無 UI 或 FFI 依賴 | [`native/engine/`](native/engine) |
| 行動端 UI / 橋接 | Kotlin + Jetpack Compose / SwiftUI + UniFFI | [`mobile/Android/`](mobile/Android)、[`mobile/FluxDown/`](mobile/FluxDown)、[`native/mobile/`](native/mobile) |
| Web 管理介面 | React + TypeScript + Vite | [`web/`](web) |
| CLI | HTTP 用戶端或內嵌引擎 | [`native/cli/`](native/cli) |
| 瀏覽器整合 | WXT + TypeScript、Native Messaging、使用者腳本 | [`fluxDown/`](fluxDown)、[`native/nmh/`](native/nmh)、[`userscript/`](userscript) |
| 官網 | Astro + React | [`website-v2/`](website-v2) |

## 從原始碼建置

請先安裝 [Rust 工具鏈](https://www.rust-lang.org/tools/install) 與各平台的原生建置工具（Windows 使用 MSVC，macOS 使用 Xcode 命令列工具）。Linux 桌面端建置另需圖形、音訊與系統匣開發函式庫，維護中的 Ubuntu 套件清單請見 [CI 設定](.github/workflows/ci.yml)。Web UI 需要 [Bun](https://bun.sh)；Android 使用 Android Studio 內建 JBR、Android SDK/NDK 與 `cargo-ndk`；iOS 使用 Xcode。

```shell
# 複製本 fork（main 追蹤上游穩定版 tag 並包含安全加固；不需本機開發工具的雲端建置方式見 FORK-INSTALL.md）
git clone -b main https://github.com/ZLO-25/FluxDown.git
cd FluxDown
```

### 桌面端（GPUI）

```shell
# 建置桌面 UI、agent、daemon 與瀏覽器中繼並啟動
cargo desktop-dev

# 僅建置（macOS 亦會組裝並簽署開發用 .app）
cargo desktop-dev --build-only
```

啟動器會複用已執行的桌面或服務執行個體，不會強制重新啟動。驗證執行中程式碼的修改前，請先退出 UI 並停止對應服務。

### 無頭伺服器與 Web UI

```shell
# 必須先建置 Web UI，再建置 agent
cd web
bun install --frozen-lockfile
bun run build
cd ..

cargo build -p fluxdown_daemon
cargo run -p fluxdown_agent --features web-ui -- --server
```

`web-ui` feature 會在編譯期將 `web/dist` 內嵌至 agent 執行檔。修改前端後須重新建置 Web UI，再重新編譯 agent；亦可透過 `FLUXDOWN_WEBROOT` 改為提供磁碟上的目錄。

前端開發時，請保持伺服器運作，於另一終端機執行 `cd web && bun run dev`：Vite 會監聽 5173 連接埠，並將後端請求代理至 17800。

### CLI

```shell
cargo build -p fluxdown_cli
cargo run -p fluxdown_cli -- ping
```

### 原生行動端

Android 專案位於 `mobile/Android`，iOS 專案位於 `mobile/FluxDown`；兩者共用 `native/mobile` 的 Rust 核心與 `assets/i18n` 共享翻譯。

```shell
# Android：將 JAVA_HOME 指向 Android Studio 內建 JBR
(cd mobile/Android && ./gradlew :core:testDebugUnitTest :bridge:testDebugUnitTest :app:assembleDebug)
# iOS：從本 repo 根目錄執行
mobile/FluxDown/scripts/build-core.sh
(cd mobile/FluxDown && xcodebuild build -project FluxDown.xcodeproj -scheme FluxDown -destination 'generic/platform=iOS Simulator')
```

Android 正式發布採用原生專案的 `ANDROID_NATIVE_*` 簽署憑證，**無法覆蓋安裝舊版 Flutter APK**；移除舊應用程式前請先備份必要資料。已退役的 Flutter SDK、Rinf 與 hub 不再是建置相依項目。共享 assets、PC/Web 既有舊資料與主題升級相容性，以及官網舊主題編輯器均持續保留。

<details>
<summary><b>執行測試</b></summary>

```shell
cargo test -p fluxdown_engine        # 引擎測試
cargo test -p fluxdown_api           # HTTP / aria2 / MCP 契約
cargo test -p fluxdown_agent         # 閘道 / 伺服器
cargo test -p fluxdown_cli           # CLI
cd web && bun test && cd ..          # Web UI
cargo test -p fluxdown_mobile        # 原生行動端共享核心
```

</details>

## 參與貢獻與社群

- **上游專案回饋** —— [GitHub Issues](https://github.com/zerx-lab/FluxDown/issues) 或[官網意見回饋頁](https://fluxdown.com/feedback)
- **上游 QQ 群** —— [832143651](https://fluxdown.com/qq-group)

**本 Fork 分支與維護說明**：本 repo（`ZLO-25/FluxDown`）僅維護 `main` 分支，並只從上游穩定版 tag（如 `v0.6.8`）同步更新，同步步驟請見 [FORK.md](FORK.md)（切勿推送 `v*` tag，以免觸發發版工作流）。若要向上游 `zerx-lab/FluxDown` 貢獻功能，請從上游 `main` 建立分支並將 PR 指向 `main`（上游的 `stable` 僅由維護者自 `main` 合併推進）。提交程式碼前請確保通過：

```shell
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

上游完整貢獻流程請參閱 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權條款

本專案採用 [GNU Affero General Public License v3.0](LICENSE) 授權發布。

<div align="center">

**如果 FluxDown 為你節省了時間，歡迎點顆 Star —— 讓更多人發現這個專案。**

Upstream by [zerx-lab](https://github.com/zerx-lab) · Fork maintained at [ZLO-25/FluxDown](https://github.com/ZLO-25/FluxDown)

</div>
