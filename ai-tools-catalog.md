# AI 工具目錄
> 我的 AI 工具清單，依 Agent 分類管理，持續更新。

---

## 🖥️ Claude

### 🛠️ MCP 工具

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **github MCP** | ✅ 已安裝 | GitHub repo 操作 | 免費 | |
| **puppeteer MCP** | ✅ 已安裝 | 瀏覽器自動化 | 免費 | |
| **filesystem MCP** | ✅ 已安裝 | 本機檔案系統存取 | 免費 | |
| **context7 MCP** | ✅ 已安裝 | 即時文件查詢 | 免費 | |
| **chrome-devtools MCP** | ✅ 已安裝 | Chrome 瀏覽器控制 v0.21.0 | 免費 | |
| **Claude.ai /mcp-builder** | ⏳ 待處理 | 建立 MCP Server 的 Skill，Python/Node 皆支援 | 免費 | 需在 claude.ai Cowork 安裝 |
| **mcp-for-blender (Blender MCP)** | ✅ 已安裝 | 讓 Claude 透過 MCP 操作 Blender（建物件、材質、打光、截圖、執行 Python）；33k星、MIT | 免費 | 11/04 裝在 ~/projects/CAD轉3D（專案範圍 .mcp.json，釘 2.2.1、DISABLE_TELEMETRY=true）；Blender 5.2 外掛已啟用、開 Blender 自動在 9876 起服務；配 arjun988/blender-skills（94 技能，同專案 .claude/skills） |
| **CodeGraph** | 🔍 待評估 | colbymchenry/codegraph：預先建好專案的函式呼叫關係圖，Claude Code／Codex 透過 MCP 查圖，少搜尋少讀檔；官方實測 token 少約六成，Python（Django）只省 13% | 免費（MIT 開源，本機跑） | 11/04 James 問；評估：有幫助但不大，建議 EP05v4 交片後只接 Claude Code 試裝 scripts＋loop，排除 .loop/wt；遙測要關；先不接 Codex |
| **CodeGraph** | ✅ 已安裝 | 程式碼知識圖譜 CLI（callers/callees/impact/context）；npm @colbymchenry/codegraph 1.6.2，MIT | 免費 | 11/07 試裝：telemetry off；已 init ~/cowork/loop、~/cowork/scripts（.codegraph/ 進 .git/info/exclude）。callers/impact 結構查詢準；自然語言 context 2 次 1 半中 1 錯，不比 grep 省。只留 CLI，不裝 MCP、不接 Codex；改碼後 codegraph sync |
### 🧠 Skill Hub

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **ai-catalog** | ✅ 已安裝 | AI 工具目錄 HTML 查閱 | 免費 | ~/skill-hub/ai-catalog/ |
| **hermes_task.sh** | ✅ 已安裝 | Claude Code 呼叫 Hermes 輕量任務腳本 | 免費 | ~/cowork/scripts/ |
| **notebooklm-py** | ✅ 已安裝 | NotebookLM 非官方 Python API + Claude Code Skill，可程式化操作 notebook、生成 podcast/影片/測驗，支援批次下載等 Web UI 沒有的功能 | 免費/開源 | MIT，v0.3.4，~/.venv/notebooklm，skill 已安裝 |
| **Claude.ai 畫布設計** | ⏳ 待處理 | 生成 PNG/PDF 視覺設計，海報/UI草稿/縮圖 | 免費 | 需在 claude.ai Cowork 安裝 |
| **Claude.ai Brightdata插件** | ⏳ 待處理 | 40+網站爬蟲（YouTube/Amazon/TikTok），機器人繞過 | freemium | 大量爬蟲需付費 |
| **text-to-cad** | 🔍 待評估 | 用講的叫 agent 寫 build123d/OpenCASCADE 程式出 STEP/STL/3MF/GLB，含製造檢查、工程圖（GitHub earthtojake/text-to-cad，2.3萬星） | 免費（MIT） | 10/26 James 傳 FB；可接 CAD轉3D 專案（退路本來就是 OCCT）；裝了要 uvx cadgen telemetry off |
| **Graphify** | ✅ 已安裝 | 把程式碼庫建成知識圖譜，給 Claude 查程式結構 | 免費 | 10/26 上線每晚 03:30 graphify-nightly：~/cowork/scripts/graphify-out、~/projects/AI_Drama/tools/graphify-out |
| **claude-mem** | 🔍 待評估 | 自動記錄 session 工具使用與決策，AI 壓縮後存 SQLite+Chroma，下次注入；6 個 lifecycle hooks＋本機 worker＋MCP 搜尋 | 開源 Apache2；壓縮預設雲端 observer 30 天試用，之後吃 Anthropic 方案額度或自備 OpenRouter/Gemini key | 10/30 評估：暫不裝——與現有 memory/basic-memory/session_notes 重疊、每次工具呼叫多跑 hook、會吃週額度、預設送雲端需關 opt-in |
| **arjun988/blender-skills** | 🔍 待評估 | 94個Blender技能（總導演分派建模/UV/材質/打光/相機/匯出Unity·Unreal·Godot），需Blender MCP；MIT、1.7k星、v1.3.0、最後更新2026-07 | 免費 | 11/04評估：偏遊戲資產，內容是檢查表沒有腳本；客棧白模首幀已用自寫blockout.py（Blender CLI），暫不裝；camera-cinematography鏡頭焦段表可參考 |
| **youtube-agent-skill** | evaluating | 11 個 Claude skill：腳本鉤子、標題封面、SEO、章節、留言、Shorts 切點、留存分析、爆款對照；只寫不發布（github.com/Jakeschincariol/youtube-agent-skill，4.6k★，MIT） | 免費 | 11/05 James 從 FB 短片問；建議先審程式碼再小試 yt-package/yt-retention/yt-shorts |
| **teardown** | 🔍 待評估 | 白話描述機器→three.js 單頁 3D 模擬器，可拆解／剖視（玻璃/剖面/實心）、自動導覽、逐幀錄 60fps 影片 | 免費(MIT) | elvarofficial/teardown 2.6k★；需 Node20+、playwright、ffmpeg；適合風管小知識 3D 教學片，CAD 客戶版只借剖視/拆解手法 |
| **text-to-cad** | ⏳ 待處理 | 一句話生 3D 零件（build123d+OpenCASCADE），出 STEP/STL/GLB/DXF、工程圖 PDF、可製造性與應力檢查；Claude Code plugin＋MCP | 免費（MIT） | github earthtojake/text-to-cad 2.6萬星；裝法 --only claude --no-telemetry；外部安裝腳本被自動權限擋，待 James 用 ! 執行 |
| **text-to-cad** | ✅ 已安裝 | Claude Code 外掛：build123d 參數化 CAD、STEP/STL/DXF 匯出、工程圖、FEA、渲染 | 免費 | 2026-11-12 經 TG 按鈕安裝（plugin_approve） |
| **watch-video skill** | ✅ 已安裝 | 影片→自動畫格＋時間對齊逐字稿，讓 Claude 看懂 FB/IG/YouTube/TikTok/本機影片 | 免費 | github.com/Newuxtreme/watch-video-skill MIT；11/29 改本機 whisper，不需金鑰 |

## 🌐 通用工具
| **Claude.ai Postiz** | ⏳ 待處理 | 28+平台社群排程（YouTube/TikTok/Instagram等） | freemium | 需各平台 API Key |
| **Claude.ai Searchfit SEO** | ⏳ 待處理 | 免費SEO工具組：審核、關鍵字、AI效果追蹤 | 免費 | 適合 YouTube SEO 使用 |

### 💻 本地推理

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **Ollama** | ✅ 已安裝 | 本地 LLM 推理，支援 gemma4:26b / qwen3:8b | 免費 | localhost:11434，OpenAI-compatible |
| **Rapid-MLX** | ✅ 已安裝 | Apple Silicon 本地 LLM 推理，基於 MLX 框架，OpenAI-compatible API，比 Ollama 快 2-4x | 免費/開源 | v0.6.11，brew 安裝，qwen3.5-4b 已下載（168 tok/s），port 11435 |
| **skilless.ai** | ✅ 已安裝 | 給 Claude Code 加上網頁搜尋、yt-dlp 字幕提取、RSS 解析能力 | 免費 | 一行安裝，已連結 ~/.claude/skills/ |
| **notebooklm-py** | ✅ 已安裝 | 程式化操作 NotebookLM（list/ask/source add），讓 Claude 直接讀 James 的 YouTube 分析筆記本 | 免費 | 非官方 API；2026-10-02 登入過期需重登；帳號待 James 確認（chenyuchi09 需明確授權） |
| **gpu-unlock (Zagitta)** | 🔍 待評估 | 解開 RTX 30 系家用卡 Tensor 核心 FP16/BF16 累加限速（3060 回報矩陣運算約 +80%）；只支援 Linux，Windows 為第三方 UEFI 分支 impacifist/Windows-GPU-UNLOCK | 免費 | 10/26 評估暫緩：桌機要關 Secure Boot、改開機鏈，遠端開不了機無人救；H3 是 INT8 可能不受惠；10/28 看 H3 加速節點結果再評（fu-175424d310e2） |
| **IndexTTS2** | ✅ 已安裝 | Mac 本地聲音複製 TTS | 免費（本地） | 11/12 股票 A 版試用；James 偏好 H3 生成時原音 |
| **BitNet (bitnet.cpp)** | evaluated | 微軟1.58-bit三值LLM，CPU推論；官方模型僅 b1.58 2B4T（2B） | 免費開源 | 11/20 James FB 看到；只適用原生BitNet訓練的模型，不能壓縮現有模型；只有文字LLM，不含影片/圖片；對桌機H3無幫助 |

### 🎬 影片生成

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **CapCut 剪映 Pro** | 🔍 待評估 | 一站式 AI 影片:AI配音、數位人avatar、字幕、剪輯、去背、縮圖;中文原生字節跳動;Web版可免費試做 | NT290月 或 NT2490年;Web免費可試 | 風管YouTube主力候選;先免費試做驗證中文專有名詞發音 |
| **HeyGen** | 🔍 待評估 | 高擬真AI主播Avatar IV;175語言對嘴;有API可全自動化;約30分鐘月 | US29月 年繳US24 | 風管YouTube升級選項;有API我可串接自動產片 |
| **Kling 3.0** | 🔍 待評估 | 圖或文字生角色;Subject Binding 跨鏡角色一致性最強5分;單段最長15秒;無中文配音需配HeyGen | 免費66credits日;Standard US6.99月年繳 | AI短劇方案A核心影片生成;台灣信用卡可付 |
| **ComfyUI-MiniMaxH3Mod（H3 RefMod）** | ⏳ 待處理 | H3 免訓練角色參考：8 張多角度圖→約1MB refmod 檔，像 LoRA 一樣載入，可同時掛多角色，解雙女主混臉 | 免費（MIT） | github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod；EP01 v3 拍完後裝桌機測 |
| **MiniMax H3 Singularity ref2va v1.3** | 🔍 待評估 | 社群微調版 H3 參考生成模型；影片作者用 euler＋beta 取樣、Sage＋稀疏注意力加速 | 免費 | 10/26 解析 YT；與官方 ref2va 對照測試排在 EP01 v3 後 |
| **TopView 3D Builder（3D 導演台／白模預演）** | 🔍 研究中 | 白模假人＋攝影機先擺站位與機位（Previz／blockout），拍成截圖或白模影片再交 AI 生成，鎖住人物位置 | TopView 畫布內建（開源 topview-3d-builder） | 10/27 研究：H3 線走『白模截圖→Qwen-Image-Edit 換成角色→H3 首尾幀』；TopView 線白模片當 Seedance reference_video 未驗證；見 wiki 2026-10-27_3D預演白模控制站位_research |
| **Wan 2.2 Animate（ComfyUI 人物替換）** | 🔍 待評估 | 給一張人物照＋一支舊影片，把片中人換成新角色，動作、表情、嘴型照原片，光線自動配合 | 免費（本地） | 10/29 客棧 EP01 換新林小滿備案；桌機 12GB 跑縮小版，估每 5 秒 10～20 分鐘；模型裝 E 槽 |

### 🖼️ 圖像生成

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **Domo AI** | 🔍 待評估 | 上傳角色圖轉動畫Character-to-Video;動漫風格最佳;無中文配音無腳本流;真人感較弱 | Basic US6.99月年繳500credits | James指定納入;動漫短劇適用真人較弱 |
| **Vidu** | 🔍 待評估 | 多參考圖最多7張角色一致;Reference-to-Video;每段5-8秒;有API | 免費800credits月離峰無限;Standard US10月 | AI短劇方案B角色一致補充;Stripe付款 |
| **LTX Studio** | 🔍 待評估 | 最完整腳本到分鏡到影片流程;Elements角色場景庫跨鏡一致;個人無API | 免費800credits一次;Standard US28月年繳 | AI短劇方案B一站式腳本流 |
| **Qwen-Image-Edit-2511 多角度 LoRA** | ✅ 已安裝（限構圖參考） | ComfyUI 相機控制（水平角／俯仰角／距離），一張乾淨場景圖轉出其他機位 | 免費（桌機跑） | 10/27 實測：一張約 55 秒、VRAM 11.4GB、輸出 1328x800；同一間房的感覺在但細節會變（櫃台長度、酒罈架、窗門），只當機位草圖，見 wiki 2026-10-27_SeedVR2與多角度LoRA桌機實測 |
| **SeedVR2 放大工作流** | ✅ 已安裝 | ComfyUI 參考圖精細放大（補髮絲睫毛細節），參考圖越清楚影片越好 | 免費（桌機跑） | 10/27 裝好實測：3B Q8 GGUF＋blocks_to_swap 32，2× 放大 40 秒、VRAM 6.3GB，木紋罈面明顯變銳利；原圖瑕疵會一起保留 |
| **秋葉ComfyUI破限版** | ❌ 無法使用 | 號稱1000工作流＋模型的中文 ComfyUI 可攜整合包（夸克網盤分發、破限 NSFW） | 免費 | 不安裝：來源不明轉包有安全風險；桌機已有官方範本 613 個 |
| **MiniMax H3 Image** | 🔍 待評估 | MiniMax 11/11 開源圖像模型：33B DiT、6 步、最多 16 張參考圖編輯、約 16MP；評估用來做 H3 影片首幀、道具圖、角色多視圖（桌機 12GB 需量化＋RAM offload） | 免費（社群授權，超出條款商用需另申請） | HF MiniMaxAI/MiniMax-H3-Image；11/12 James 核准夜間本地測試 3 案，結果 fu-7e902227c6ac |
| **MiniMax H3 Image** | ✅ 已安裝 | MiniMax 開源生圖（BF16 4MP），桌機 ComfyUI 當 H3 首幀 | 免費（本地） | 授權含不得在美歐展示條款，只用於首幀；11/12 接進 h3_queue |

### 🎮 遊戲生成

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **Manus 2.0 製作遊戲** | 🔍 待評估 | Manus 2.0 Max 製作遊戲模式：一句描述生成瀏覽器 WebGL 遊戲（業配 Shorts 示範第一人稱射擊） | 付費點數制 | 11/29 James 問；同類可用 Claude Code＋three.js 自做 |
| **Manus 2.0 製作遊戲** | 🔍 待評估 | test |  |  |

### 📓 知識整理

| 工具 | 狀態 | 特色 | 費用 | 備註 |
|------|------|------|------|------|
| **markitdown** | ✅ 已安裝 | 微軟開源，把PDF/Office/影像/音訊/YouTube/網址等轉成Markdown供LLM讀取 | 免費開源MIT；選用Azure/LLM圖片描述功能才計費 | venv裝於~/cowork/tools/markitdown-venv，alias mid；YouTube抓現成字幕不跑whisper |
| **Claude Duet** | 🔍 待評估 | Anthropic 職場型 AI 代理人預覽版（官方產品，非 skill）：每日摘要、追蹤已連結 App、建儀表板、排會議、財務預測；主動提醒、離線續跑、行動前先確認 | Pro/Max 訂閱內（候補名單） | 2026-10-21 發布，獨立 App＋網站；競品 Meta Muse、OpenAI Dots；來源鉅亨 6635482 |
| **NVIDIA USD BRep（SMLib）** | 🔍 待評估 | NVIDIA 開源的工業級 CAD 實體幾何核心（B-Rep/NURBS、布林運算、掃掠、質量計算，C++/Python，可匯出 STEP/OpenUSD），讓 AI 用程式碼直接建精確實體 | 免費（Apache 2.0） | CAD轉3D 參考；10/22 James 傳 FB 彭致華影片（鋼構 3 張圖→74 構件→穿梁孔檢核→35.4 噸） |

---

## 狀態說明
- ✅ 已安裝/可用
- ⏳ 規劃中/待申請/待設定
- 🔍 待評估
- ❌ 無法使用

---
*最後更新：2026-10-26*
