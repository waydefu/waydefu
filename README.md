# wayde.fu

做系統效能、AI 代理工程、Android App 與瀏覽器遊戲。習慣把量到的數字和還沒做到的事一起寫出來。

## 代表作

### [去看海](https://waydefu.github.io/webgpu-anime-game/)：點開就能玩的動畫風小遊戲
- **內容**：搭電車到海邊的無人車站，照著老照片幫外婆再拍一張，約 5 分鐘。
- **做法**：純 WebGPU，不用遊戲引擎；畫面與聲音全部由程式生成，打包成單一 HTML 檔。
- **證據**：[線上試玩](https://waydefu.github.io/webgpu-anime-game/)、[原始碼](https://github.com/waydefu/webgpu-anime-game)。
- **限制**：目前只有第一站，需要支援 WebGPU 的瀏覽器。

### [GPU](https://github.com/waydefu/GPU)：把 Android 手機變成 Linux 工作站
- **問題**：手機不 Root 也能跑 Linux 桌面，但系統呼叫要多繞一層，很慢。
- **做法**：修改 PRoot，並讓指令改走較快的執行路徑。
- **證據**：Bash 指令延遲中位數 382.9 → 112.2 ms；30 分鐘壓測 514/514 批通過。
- **限制**：數字只對應特定裝置與版本。日常 2D 的 GPU 加速實測與 CPU 打平，已結案。

### [Agent Skills](https://github.com/waydefu/agent-skills)：AI 代理的技能管理
- **問題**：AI 代理的技能越裝越多，容易重複載入或選錯。
- **做法**：用一個入口依任務挑選技能，並鎖定來源版本。
- **證據**：公開的路由規則、評測案例與 CI。
- **限制**：外掛仍是開發候選，尚未在所有環境驗證。

### [Agent-Tool](https://github.com/waydefu/Agent-Tool)：AI 桌面工具的用量面板
- **問題**：用 AI 工具時，看不清額度、快取和上下文花在哪。
- **做法**：為 Antigravity、ChatGPT／Codex 與 Hermes 加上用量面板，並提供 Antigravity 繁中介面。
- **證據**：CI、中英文說明，以及列出殘餘風險的[安全審查](https://github.com/waydefu/Agent-Tool/blob/main/docs/SECURITY_AUDIT.md)。
- **限制**：非官方工具，需要 Node.js 與 Python；macOS、Linux 為實驗性支援。繁中翻譯引擎與字典源自社群專案 antigravity-zh（[MIT 授權聲明](https://github.com/waydefu/Agent-Tool/blob/main/antigravity-zh-tw/LICENSE)）。

### [AdShield](https://github.com/waydefu/adshield-vpn)：Android 擋廣告 App
- **問題**：想擋廣告，又不想讓所有流量經過 VPN。
- **做法**：只在手機本機處理 DNS 查詢，其他流量直連；沒有第三方執行期依賴，也不回傳資料。
- **證據**：[可下載的 APK](https://github.com/waydefu/adshield-vpn/releases) 與 CI。
- **限制**：目前是 2.0.0-rc11，正式版待實機驗收；無法擋與正片同網域的廣告。

### [替身 StuntLoc](https://github.com/waydefu/stuntloc)：Android 模擬定位測試工具
- **問題**：開發定位功能時，需要重現固定地點、移動路線與地理圍欄邊界。
- **做法**：使用 Android 正規測試介面，支援地圖選點、GPX 路線播放與圍欄情境，不需 Root。
- **證據**：[可下載的 APK](https://github.com/waydefu/stuntloc/releases)、單元測試、CI 與 CodeQL 安全掃描。
- **限制**：目前是 v0.1.0 預先發行版；刻意保留系統的模擬標記，不提供反偵測。

### [Appointment Platform](https://github.com/waydefu/appointment-platform-public)：預約交易核心
- **問題**：預約不能因為重送請求而重複成立。
- **做法**：以 TypeScript 實作狀態轉換、防重複處理與稽核事件。
- **證據**：單元測試與 CodeQL 安全掃描。
- **限制**：去識別化的參考版，API 只開放健康檢查，不含資料庫與登入。

## 開發方式
大量使用 AI 代理開發；方向、取捨與驗收由我負責。
