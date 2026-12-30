# AI Prompt Bridge v1.96.10

AI Prompt Bridge 是 Tampermonkey 使用者腳本，支援在 ChatGPT、Gemini、Claude、DeepSeek 等網站擷取回答或已載入的對話，並複製到 OneNote／Word。

> **先完成「1. Opera 必要設定」再安裝或使用腳本。** 若 Tampermonkey 上方顯示藍色橫幅「請啟用『允許使用者腳本』擴充功能設定」，表示瀏覽器權限尚未開啟；僅在編輯器中看到腳本程式碼，不代表已注入網頁。
>
> **目前版本：v1.96.10。** 本 README 的操作指引以此版本為準；**後續版號與更新紀錄全部放在文件最後的「版本更新紀錄與歷史資料」**，優先保留安裝與使用入口。此版尚未完成 Opera → OneNote 的實際貼上驗收。

## 1. Opera 必要設定（先做這一步）

### 1.1 開啟「允許使用者腳本」

1. 在 Opera 網址列輸入 `opera://extensions` 並按 Enter。
2. 找到 **Tampermonkey** 擴充功能，選擇 **詳細資料**／**管理擴充功能**。
3. 在該擴充功能的**詳細資料頁面**，將 **「允許使用者腳本」(Allow user scripts)** 設為**開啟**。
4. 確認 **Tampermonkey 本身已啟用**；在網站存取權設定中，允許它存取 `https://chatgpt.com/*` 等你實際使用的 AI 網站。依需求授權即可，不必為了單一網站強制授權所有網站。
5. 返回 ChatGPT 分頁，使用 **Ctrl+R** 重新整理後再測試 Alt+W。

> **關鍵差別：** Opera 擴充功能頁面的「開發人員模式」（Developer Mode）與 Tampermonkey **詳細資料**內的「允許使用者腳本」是不同設定。若已開發人員模式，但仍看到藍色警告，請重點檢查後者。
>
> 官方指引：[Tampermonkey FAQ — Allow User Scripts](https://www.tampermonkey.net/faq.php?locale=en&q=Q209)。

### 1.2 安裝／更新 AI Prompt Bridge

1. 在 Tampermonkey 先備份舊版，並確認**僅啟用一份** AI Prompt Bridge，避免快捷鍵重複觸發。
2. 打開原有 AI Prompt Bridge 腳本，完整覆蓋 `ai-prompt-bridge.user.js` 原始碼後儲存；`ai-prompt-bridge.user.txt` 是相同內容的文字備份。
3. 檢查 `@version` 和 `AI_PROMPT_BRIDGE_VERSION` 均為 `1.96.10`。
4. 重新整理 ChatGPT 網頁；先以一則只有一般文字的最新 AI 回答測試 `Alt+W`，再測試表格、架構圖、配速雙色卡片及 `Alt+N`。

### 1.3 腳本沒有反應時怎麼排查

| 現象 | 檢查／處理 |
| --- | --- |
| Tampermonkey 頂部出現「允許使用者腳本」藍色橫幅 | 到 **`opera://extensions` → Tampermonkey 詳細資料 → 允許使用者腳本：開啟**。 |
| 腳本儲存成功，但 ChatGPT 上沒有功能 | 確認 Tampermonkey 與 AI Prompt Bridge 均啟用、網站存取權允許 ChatGPT、`@match` 涵蓋目前網址；重新整理分頁。 |
| 顯示腳本，但快捷鍵沒有反應 | 確認沒有兩份同時執行、輸入游標不在快捷鍵衝突的工具；透過 Tampermonkey 選單試用對應功能。 |
| Alt+W 只複製部分內容，或圖形缺失 | 開啟 F12 → Console，搜尋 `[AI Prompt Bridge]`，保留錯誤資訊；檢查來源回答及 OneNote 貼上，不把部分成功當成完全成功。 |
| Alt+N 缺少舊對話 | 先捲動到舊訊息讓網頁載入；腳本只能擷取目前網頁可辨識的 User／AI 回合。 |
| OneNote 的流程圖／Checklist 樣式不一致 | 部分複雜圖形以 PNG 靜態圖片保留；OneNote 貼上不一定保留所有 CSS、SVG 或勾選互動。 |

**注入診斷：** 在 ChatGPT 頁面按 F12 → Console，搜尋 `[AI Prompt Bridge] injected`。如果完全沒有，優先檢查瀏覽器擴充功能權限，而不是直接修改 JS。

## 2. 快捷鍵一覽

| 快捷鍵 | 目前用途 | 備註 |
| --- | --- | --- |
| `Alt+W` | 複製**最新一則 AI 完整回答**，以文字／HTML 匯出並嘗試原位保留圖形 PNG | 不應擷取整段 Session；若部分圖形失敗，仍複製可用內容並提示缺漏 |
| `Alt+Shift+W` | 最新回答的視覺快照模式 | 與 `Alt+W` 的可編輯圖文混合匯出不同 |
| `Alt+N` | 複製目前頁面**已載入的完整 User／AI 對話**，供 OneNote 使用 | 未載入的歷史回合不在匯出範圍內 |
| `Alt+S` | 對話 Session 純文字匯出 | 不等同 Alt+W |
| `Alt+J` | 依編號預覽並複製指定的一輪問答 | ChatGPT 同一分頁可重用清單，內容有變動時按「重新掃描」 |
| `Alt+C` / `Alt+V` | 暫存選取文字或回答／建立其他 AI 的修正提示詞 | 沿用既有實作 |
| `Alt+B` / `Alt+R` | 面板顯示與位置控制 | 依安裝版本的選單為準 |

歷史 README 曾描述不同版本的快捷鍵和字體設定，**若有衝突，請優先採用上表與實際 v1.96.10 程式**。網頁 DOM 變更可能使擷取失敗，此時應查看 Console 診斷，不應假定匯出成功。

## 3. 實際使用與輸出原則

在 ChatGPT 按一次 Alt+W，看到「已複製」後再貼上。首次複製長回答時，畫面可能自動捲動以載入圖形，結束後會嘗試回到原位。巡覽時使用滑鼠滾輪、觸控或點擊會中止本次複製。若提示 0 張，請對照原文，純文字回答可以是 0 張。

- **Alt+W**：最新一則完整 AI 回答；一般段落、表格以可編輯富文本複製，複雜架構圖／配速卡片等嘗試以原位 PNG 保留。
- **Alt+N**：頁面目前已載入的完整 User／AI 對話；不是 Alt+W 的同義快捷鍵。
- **Alt+Shift+W**：最新回答的視覺快照模式；不同於以編輯性優先的 Alt+W。
- **一般 HTML 表格**（例如「階段／課表／器材」）：優先保留真正的表格欄列，方便 OneNote／Word 編輯。
- **互動式 Checklist**：可能以 PNG 保存清單外觀與目前勾選狀態，但貼到 OneNote 不會變成原生可操作的核取方塊。
- **PNG／剪貼簿限制**：Browser/Canvas 模擬測試不能等同 Opera → OneNote 實機驗收；若出現缺圖提示，請確認貼上結果。

### Alt+J 選錯回合時

再次按 Alt+J，清單會回到上次捲動位置，並標出上次複製的回合。可先展開「預覽」再選取，或輸入編號按 Enter。Esc 關閉清單。

- 清單顯示掃描時間。新增、重生、編輯或刪除問答後，請等回答完成再按「重新掃描」。在此之前，複製的是上次掃描時的內容。
- 掃描途中切到其他瀏覽器分頁，回來後會繼續。若已開啟清單，切回來可繼續選。
- 同一分頁切換對話會取消未完成的掃描並關閉清單。先前完成的清單依完整網址分開保存，返回原對話可再次按 Alt+J。
- 僅在 ChatGPT 路徑含 /c/ 和對話識別碼時重用。每個分頁最多保存最近四份清單，內容較大時會提早移除較舊的清單。新分頁、重新整理、整頁跳轉或關閉後需重新掃描。
- 清單只存在分頁記憶體。共用裝置切換帳號前請重新整理或關閉分頁以清除快取。

### 複製橫向流程圖

更新後重新整理對話，等流程圖顯示，再用 Alt+J 選擇回合。若上次掃描時圖形尚未載入，請按「重新掃描」。使用 Alt+N 可複製已載入的對話，Alt+W 可複製最新回答。

在 OneNote 使用 Ctrl+V 並保留來源格式。成功提示的張數代表剪貼簿 HTML 內嵌的 PNG 數量。純文字貼上只會列出分隔的標籤，標籤順序取決於 SVG 結構，無法表示所有連線方向。若選取的圖形無法轉換，可取消複製以保留原剪貼簿。

## 4. 檔案與本機開發檢查

| 檔案 | 用途 |
| --- | --- |
| `ai-prompt-bridge.user.js` | Tampermonkey 完整程式 |
| `ai-prompt-bridge.user.txt` | 與 JS 一致的文字備份 |
| `README.md` | 目前操作指南（本文件）；後段保留全部歷史 |
| `TEST_REPORT.md` | 若發布套件含此檔，記載實際測試與限制 |
| `test-*.py` | 若發布套件含此檔，供 Chromium／Playwright 測試 |

在專案根目錄可用以下指令檢查程式，不會自動 Commit／Push：

```powershell
node --check .\ai-prompt-bridge.user.js
(Get-FileHash .\ai-prompt-bridge.user.js -Algorithm SHA256).Hash -eq (Get-FileHash .\ai-prompt-bridge.user.txt -Algorithm SHA256).Hash
git diff --check
```

## 5. 版本與測試狀態

目前腳本為 **v1.96.10**（下述為既有功能與歷史修正，實機驗收狀態見下方），包含 Alt+W 多行程式碼、段落間距、流程圖、雙色配速卡片辨識、一般表格保留 HTML、Checklist 原位 PNG 等改善。這些功能在既有人工 DOM 測試中有通過紀錄，但**實際 Opera → OneNote 的完整貼上尚未驗收**。詳細差異、歷次修改與測試界限列於下方歷史區域，不會遮蔽首頁的操作步驟。

---

# 版本更新紀錄與完整歷史資料

> **文件編排規則**：以後每次發版，更新文件開頭的目前版本及必要操作差異；每一版 `Changelog` 只新增到本區域開頭。完整舊版 README 及歷史內容保存在本區域後方，不再插到「Opera 必要設定」前面。

## v1.96.10（2026-12-30）

- Alt+J 與 Alt+N 在清理按鈕前保存可辨識的 SVG 方塊圖樣式，複製時依原位置轉成 PNG，正文與表格保留 HTML。
- Alt+W 支援高度低於 75 像素且有多個標籤、線段或方塊的橫向 SVG。
- Chromium 模擬兩張 PCIe 圖，驗證首次與快取選取、整段對話和最新回答的 HTML 剪貼簿內容、圖片順序、方塊顏色、文字、連線與箭頭。另重測 100 輪快取與切換對話。
- 未在原始對話或 Opera 與 OneNote 實機驗收。Alt+J 與 Alt+N 這次新增的支援限於可讀取的行內 SVG，無法涵蓋所有 Canvas、iframe 或純 CSS 繪圖。

## v1.96.9（2026-12-30）

- ChatGPT Alt+J 重用已完成的問答清單，記住捲動位置與上次複製的編號，提供手動重新掃描。
- 分頁隱藏時暫停巡覽，網址變更或對話容器移除時取消工作。舊工作不得在新對話顯示清單或重設捲動位置。
- Chromium 模擬對話測試涵蓋清單重開、剪貼簿、重新掃描、切換對話及模擬分頁隱藏。尚未驗收 Opera 與 OneNote 實機貼上。

## v1.96.5（2026-12-20）

- 在 ChatGPT 監控最新回答的圖形變動及捲動。已完成生成的回答會在背景轉存可辨識的流程圖。背景作業不會寫入剪貼簿。
- 快取位於目前分頁的記憶體，最多保留 12 張，單張 PNG 上限 4 MB，合計 PNG 上限 12 MB。網址、回合、回答容器或正文改變時重新建立。重新整理頁面會清空快取。
- 已有穩定且可用的快取時可略過固定等待。流程圖離開畫面後，若仍能比對原容器或前後元素，就在原位置還原。找不到對應位置且張數低於偵測峰值時會提示。
- 首次巡覽長回答最多 32 步，每步約 155 ms 加上轉圖時間。若起初沒有圖、載入中或偵測到張數變動，巡覽後的穩定檢查會觀察約 5 秒。等待期間重複按鍵會被忽略。
- 原始頁面沒有任何圖形標記時，仍無法預知之後的圖形總數。若頁面僅在可見時下載、載入很慢、重新建立整個回答，或瀏覽器限制圖片讀取及剪貼簿寫入，可能需要手動捲到該圖，確認顯示後再次複製。
- 新增 test-cache.py，記錄背景快取、延遲載入、一般與內層捲動區、跨回合隔離和同位置換圖的回歸測試。

## v1.96.4（2026-12-20）

- ChatGPT Alt+W 每隔約 300 ms 重新檢查同一回合。圖形數量、尺寸與文字穩定至少 1.2 秒且連續三次以上相同，才開始轉圖。完全未偵測到圖形時，觀察至少 2.1 秒。
- 偵測已知零尺寸圖形及載入標記。若等待約 5 秒仍未穩定，或實際嵌入張數低於偵測峰值，會詢問是否接受目前內容。取消可保留原剪貼簿。等待時間另加轉圖和寫入時間。
- 圖形轉換暫時失敗時最多再試三次。安全限制錯誤直接回報。等待時切換回合，或轉圖期間偵測到內容變動，會取消此次複製。
- 嵌入張數表示匯出的 HTML 快照數。若網頁尚未建立任何可辨識的圖形或載入標記，腳本無從知道未來會有幾張圖。瀏覽器與貼上軟體也可能限制嵌入圖片。
- 新增 test-stability.py。既有測試改為等待複製完成事件或成功提示，保留原有輸出檢查。

## v1.96.3（2026-12-20）

- Alt+W 保留可點擊放大的圖形，辨識大型 Canvas、開放式 Shadow DOM 與可讀取的同源 iframe 內的 SVG。各張圖按原順序嵌入 HTML。
- 複製後提示會顯示嵌入圖形數。這個數字代表匯出資料中的快照數，貼上軟體可能另行過濾圖片。
- 使用 Ctrl+V 並保留來源格式。若複製提示張數正確但貼上缺圖，可先在另一個支援 HTML 的編輯器比對。
- 新增 test-two-flows.py，包含 Chromium 原生剪貼簿與 HTML 貼上測試。執行時會改寫測試瀏覽器的剪貼簿，請使用隔離測試環境。

## v1.96.2（2026-12-19）

- Alt+W 在清理版面前先讀取程式碼行，保留縮排、空白行與欄位對齊。HTML 使用明確換行，純文字使用實際換行。
- 一般相鄰段落增加留白。單純文字段落內的原始換行會轉成 HTML 換行。
- 可辨識的 SVG 流程圖會轉成 PNG 放回原位。受限的 iframe 或無法轉換的圖形會保留可讀標籤並提示。
- 在 Outlook 或 OneNote 貼上時請使用 Ctrl+V 並保留來源格式。純文字格式只能保留圖形標籤。
- 新增 test-altw.py。測試條件與限制請見 TEST_REPORT.md。

## v1.96.1：雙色配速卡片原位匯出（2026-12-14）

本版接續 v1.96.0，修正 ChatGPT「三種配速策略 | Pacing Strategy」的 Positive、Even、Negative Split 雙色配速卡片貼到 OneNote 後被拆成縱向文字的問題。

- 新增 `pacing` 圖形辨識，將同一區塊的三組藍色／綠色水平配速卡片轉成單張原位 PNG，保留前後 50m 的數字、顏色、說明與布局。
- 僅針對被辨識的配速圖形進行圖片化，配速圖前後文字保留可編輯的富文本。
- 一般 HTML 表格仍保留 `<table>` 欄列，不轉成圖片。
- 保留原有 Alt+W 最新回答、Alt+N 完整 Session 的選取方式與其他既有圖形處理流程。
- 本套件隨附 `test-pacing.py` 與 `pacing-preview.png`，供重現 Chromium 人工 DOM 測試。

**驗證界限**：Chrome/Chromium 人工 DOM 測試與實際 Opera → OneNote 貼上是不同驗收階段；本版尚未取得實際 OneNote 貼上驗收結果。

## v1.96.0：表格與圖形分類修正（2026-12-14）

本版以 v1.95.9 完整腳本為基準，只修改 Alt+W 圖形候選分類、表格可讀性、純文字表格欄列及少量輸出雜訊清理。

- 保留含多列 `<table>` 的真實表格為可編輯 HTML，不將整個表格或含表格的祖先節點轉成圖片。
- 表格的 HTML 欄位有明顯邊框與合理內距；`階段 / 課表 / 器材` 三欄使用 15% / 60% / 25% 欄寬。純文字備援採 Tab 分欄。
- 藍綠雙色長條優先分類為長條圖，避免被誤判為多卡片架構圖。
- 帶有範圍滑桿／數字輸入的計算器不再被誤判為一般架構圖；含遠端圖片的外層不當作可完全重繪的圖形。其原生互動外觀尚未保證能完整轉存。
- 僅針對匯出複本的文字節點清理字面 `&#x20;`、`&nbsp;` 等雜訊，避免破壞 HTML 本身。
- 不修改快捷鍵註冊、最新回答邊界、完整 Session 收集、Checklist 與既有圖形繪製函式。

**驗證狀態**：請以同版 TEST_REPORT.md 為準。人工 Chromium DOM 測試不代表已完成 Opera → OneNote 實機驗收。

## v1.95.9 修正重點

本版以 v1.95.8 完整腳本為基準，新增互動式 Checklist 的視覺匯出，沿用既有架構圖、垂直流程圖與其他圖形處理。

- **Checklist 來源辨識**：支援 `input[type="checkbox"]`、`role="checkbox"` 與 `aria-checked` 等常見控制項，辨識含標題、分組及進度的清單區塊。
- **勾選狀態與外觀**：在 PNG 中重繪勾選圓圈與目前選取狀態，保留分類結構、項目順序、進度資訊及相對布局。
- **圖形原位定位**：擷取前暫時標記來源 DOM 的 Checklist 區塊，避免 HTML 清理刪除 checkbox／SVG 後，使圖片找不到原始插入位置；處理後移除標記。
- **編輯性界限**：貼入 OneNote 的 Checklist **是圖片而非原生可勾選待辦項目**；只有圖片外的普通正文保持可編輯。進度數字也不會在 OneNote 內自動更新。
- **垂直流程圖辨識**：區分多張垂直排列、以向下箭頭連接的流程卡片與多欄架構圖，避免使用不適合的圖形分類。
- **圖形操作按鈕**：辨識圖形文字時排除 `Copy` 按鈕等操作控制，減少 OneNote HTML 清理後文字指紋不相符而無法替換 PNG 的問題。
- **原位圖文混合匯出**：在可確認的原位置，以 PNG 取代複雜圖形；正文、一般表格與一般段落仍採可編輯 HTML。
- **個別失敗處理**：若某個圖形無法轉成 PNG 或無法原位替換，保留其他可用圖片與文字，並顯示圖形類型及錯誤摘要，不將部分成功描述為全部成功。
- **剪貼簿回退**：主要圖片剪貼簿寫入失敗時，嘗試 HTML 複製事件；是否能在 OneNote 看到內嵌 PNG，取決於瀏覽器及貼上目標。
- **既有功能保留**：Alt+W 仍只針對最新 AI 回答，Alt+N 仍處理已載入的完整 Session；舊版的一般文字／表格／箭頭、架構圖、長條圖、編號卡片與 Q1–Q4 Roadmap 支援均應列入回歸檢查。

## 已執行測試與尚未驗收項目

以下明確區分 **v1.95.9 Checklist 專項測試**、**v1.95.8 舊版回歸紀錄**與**尚未完成的實機測試**，不能用舊版測試替代本版驗收。

| 測試項目 | 狀態 |
| --- | --- |
| `test-checklist.py`：24 項原生 Checkbox、勾選狀態與分類、進度、原位 PNG | v1.95.9 Chromium 人工 DOM 測試通過 |
| `test-checklist.py`：24 項 `role=checkbox`、HTML 正文及 Alt+N | v1.95.9 Chromium 人工 DOM 測試通過 |
| JavaScript 語法、JS／TXT 一致性 | 依實際發布前檢查結果為準；不得以 README 宣稱未重跑的結果 |
| `test-visual.py`、`test-roadmap.py`、`test-connectors.py`、`test-vertical-flow.py` | v1.95.8 曾通過；v1.95.9 完整回歸尚未全部完成 |
| `test-flow-controls.py`（流程圖含 Copy 按鈕） | v1.95.8 最近一次封裝測試逾時，本版尚待重跑 |
| Opera／Tampermonkey → OneNote 的 Checklist 真正貼上與外觀比對 | **尚未驗證** |
| OneNote 原生互動 Checkbox 匯出 | **尚未實作；本版輸出的是 PNG** |

**圖形匯出限制**：Canvas 重繪與 HTML 內嵌圖片無法保證所有 CSS、SVG、捲動外區塊、外部圖片與 Office 行為完全相同。Checklist 轉圖片可保留視覺資訊，但無法直接在 OneNote 中勾選。當 Alt+W 警告部分圖形未能保留時，必須檢查實際貼上內容與 Console 診斷。

## 專案檔案與開發檢查

| 檔案 | 用途 |
| --- | --- |
| `ai-prompt-bridge.user.js` | Tampermonkey 完整使用者腳本 |
| `ai-prompt-bridge.user.txt` | 與 JS 同版的文字備份 |
| `README.md` | 本文件，包含最新使用說明與歷史記錄 |
| `TEST_REPORT.md` | 如套件內有提供，記載實際回歸測試結果 |
| `test-*.py` | 如套件內有提供，供 Chromium／Playwright 重跑測試 |

在 Git 專案根目錄至少執行：

```powershell
node --check .\ai-prompt-bridge.user.js
(Get-FileHash .\ai-prompt-bridge.user.js -Algorithm SHA256).Hash -eq (Get-FileHash .\ai-prompt-bridge.user.txt -Algorithm SHA256).Hash
git diff --check
```

發布前還要檢查 `Alt+W`、`Alt+N`、多圖形的原位次序，以及實際 OneNote 貼上結果；不能僅以語法通過宣稱功能已修正。

## v1.95 系列版本沿革

| 版本 | 主要修改方向 |
| --- | --- |
| v1.95.0 | ChatGPT 最新回答邊界與完整 Session 的回合辨識 |
| v1.95.1 | 圖文混合匯出，加入架構圖 PNG 嘗試 |
| v1.95.2 | 多圖形辨識與原位替換、長條圖及編號卡片 |
| v1.95.3 | 收斂架構圖容器邊界及 OneNote 圖片尺寸 |
| v1.95.4 | Q1–Q4 Roadmap 卡片圖像化 |
| v1.95.5 | CSS 水平／垂直邊框與偽元素連接線處理 |
| v1.95.6 | 依卡片幾何關係補繪缺失的架構圖連接線（Git 基準 Commit `8ec51b0`） |
| v1.95.7 | 垂直流程圖辨識；圖形失敗時保留文字與其他可用圖片 |
| v1.95.8 | 排除圖形內操作按鈕對文字指紋的影響、改善原位替換與失敗訊息 |
| v1.95.9 | 支援互動式 Checklist 轉成原位 PNG，保留勾選狀態／分組／進度；新增暫時 DOM 來源標記 |

> **沿革說明**：以上記錄各版的開發修改方向，**不代表每一項已經通過 Opera → OneNote 實機驗收**。Git Commit 代表程式版本已提交，與功能驗收是不同事件。

---

# 歷史文件 A：v1.94.9 原始說明與 v1.95.0 更新紀錄

下方保留前版來源文件的完整文字，供查閱 Alt+J、指定對話、選取邊界與 OneNote 輸出設計。**歷史版本的安裝指令與版本號不適用於 v1.95.8。**

# AI Prompt Bridge v1.95.0

以使用者上傳的 **v1.94.9 完整程式**為基準，只更新 ChatGPT User/AI 回合擷取邏輯與 Alt+W 提示。保留其餘功能與既有 OneNote 匯出轉換。下方保留 v1.94.9 原始說明，供版本追溯。

## v1.95.0 變更

- Alt+W：根據已辨識 User 回合切割 DOM，擷取最新一則 AI 回答，不把整個 Session 當作單則答案。標準角色標記、DIL、Markdown 及有回答專屬工具列的無角色標記內容均納入測試。
- Alt+N：共用正確的回合邊界，維持完整已載入 User／AI 回合順序。
- 最新 User 問題尚未回答、只有程式碼 Copy 按鈕等不可確認的情境，保留剪貼簿並顯示警示。
- 保留既有 16pt OneNote 段落、箭頭、樹狀目錄、Phase、表格，以及 Alt+S、Alt+J、Gemini 等快捷鍵實作。
- 成功提示增加 v1.95.0 版本號，便於確認執行中的 Tampermonkey 腳本。

## 安裝與測試

1. Tampermonkey 只保留 **一份啟用**的 AI Prompt Bridge。
2. 將本 ZIP 的 `ai-prompt-bridge.user.js` **完整內容**取代現有腳本，確認版本 1.95.0，儲存並重新整理頁面。
3. 在多回合 ChatGPT 對話按 Alt+W，確認 OneNote 只含最後一則 AI 完整回答；按 Alt+N，確認包含所有已載入的 User/AI 回合。
4. 驗證表格、普通箭頭句子及樹狀目錄的貼上格式，並測試 Alt+S／Alt+J。

**驗證界限：** Node.js 語法與 Chromium／Playwright 人工 DOM 回歸已通過；尚未連線至使用者實際 Opera／Tampermonkey／OneNote 做端到端實機驗收。請勿在確認功能前推送為穩定版本。

## v1.94.9 原始 README（保留）

# AI Prompt Bridge v1.94.9

以 v1.94.8 為基準。Alt+N 複製目前對話後，提示會顯示平台、頁面可取得的標題、可辨識的對話 ID，以及則數與字數。OneNote 正文沿用既有格式。

## Alt+J 依編號複製一輪問答

在目前對話按 Alt+J。ChatGPT 會自動捲動對話、收集各段出現的問答，然後回到原位置。清單由舊到新列出已載入的回合，每列附問題與回答開頭。點「預覽第 N 輪全文」可展開該輪的完整已擷取文字，再點一次即可收合。圖片提問顯示附件提示。輸入編號後按 Enter，或直接點選一列，複製該輪的問題與完整已載入回答。按 Esc 可關閉清單。純圖片提問顯示「圖片或附件」，該輪仍可從回答開頭辨認。

ChatGPT 與 Gemini 使用各自的回合辨識。其他平台需有可辨認的提問與回答標記。Alt+W 複製最新回答，Alt+N 複製整個已載入對話。

## 指定要複製的對話

1. 在浮動面板或 Tampermonkey 選單按「指定對話網址 → OneNote」。
2. 貼上個別對話網址。支援 ChatGPT 一般及 Project 對話、Gemini、Claude、DeepSeek、Perplexity 與 Qwen 的對話網址。
3. 目前頁面就是目標時直接複製。其他對話會在新分頁開啟，等內容載入後，按右上方「複製這個指定對話到 OneNote」。需要歷史訊息時，先向上捲動讓較早的回合載入。
4. 若網站登入或重新導向後沒有顯示按鈕，可在確認對話名稱後按 Alt+N。

## 安裝

1. 在 Tampermonkey 編輯原本的 AI Prompt Bridge。
2. 以 `AI_Prompt_Bridge_v1.94.9.user.js` 完整取代原始碼並儲存；TXT 是完全相同的備份。
3. 重新整理 ChatGPT 頁面，再使用快捷鍵。請只啟用一份腳本。

## 修正內容

- Alt+W 在目前可辨識的對話區，從最後一則使用者訊息之後擷取回答。純圖片提問也可作為回合起點。若這一輪仍沒有可辨識的回答，會停止複製。

- Alt+W 與 Alt+N 的 OneNote HTML 匯出會把有獨立上下箭頭的流程圖轉成逐行段落，保留來源換行與縮排。
- 引文保留原有段落與行內標記，並以灰色左欄和縮排和正文區隔。

- Alt+W 在網頁層的快捷鍵處理前接收按鍵，只把最新 AI 回答寫成 HTML 和純文字。若主要剪貼簿 API 失敗，改用瀏覽器複製事件寫入相同兩種格式。
- Alt+W 和 Alt+N 使用相同的 OneNote HTML 外層和 16 pt 正文字級。Alt+W 仍使用既有段落、箭頭、樹狀目錄、Phase 和表格轉換。

- Alt+W：先依 User 問題劃定回合範圍，再擷取最新 AI 回答；保留同一回答的多個區塊、表格與 Writing Block。整個 Session 的選取範圍不會取代最新回答。
- Alt+N：使用相同的回合清單，按順序匯出全部已載入的 User 與 AI 訊息，並忽略目前選取範圍。
- 支援官方 role、DIL、MarkdownRoot 與 markdown/prose 回答容器；先裁切再處理 DIL，避免外層 Session 容器被當成一則回答。
- 普通段落、箭頭、樹狀目錄、Phase 區塊與表格沿用 v1.93 排版函式。快捷鍵註冊、選單及其他功能保留。
- 最新問題尚未獲答、回答仍在生成，或只有無法確認回合邊界的容器時，Alt+W 會提示並保留剪貼簿。

## 驗證與範圍

本版已執行 Node.js 語法檢查及指定對話流程模擬測試，詳見 TEST_REPORT.md。
隨附的 Chromium 整合測試支援使用者提供的 Opera 頁面 DOM 及人工建立的回歸案例，在 Chromium 觸發鍵盤事件，讀回實際剪貼簿的 HTML 與純文字。部分既有結構測試使用 API 攔截。Windows Opera／Tampermonkey 即時頁面及 OneNote 應用程式貼上仍待實機驗證。
匯出範圍為網頁目前已載入且可辨識的訊息，未載入的歷史訊息不在 DOM 內。

## 檔案

- JS、TXT：完整可安裝程式，兩檔逐 byte 相同。
- test-regression.cjs：可重現 Chromium 測試。
- baseline/：取得的 v1.93 原始 JS 與完整說明，供比對；請勿與新版同時啟用。
- SHA256SUMS.txt：檔案 SHA-256。

## 重跑

安裝 Node.js 與 Playwright，執行 `npx playwright install chromium`，再執行：

```sh
node --check AI_Prompt_Bridge_v1.94.9.user.js
node test-regression.cjs
```

也可設定 `CHROMIUM_PATH` 指向既有 Chromium 可執行檔。

---

# 歷史文件 B：v1.93 保存的完整繁體中文 README

以下為 v1.93 附件所保存的歷史完整 README，內容涵蓋 v1.85 的使用說明與更早版本沿革。此區保持原有章節與文字，不把過時快捷鍵敘述當成目前 v1.95.8 的規格。

# AI Prompt Bridge v1.85｜使用說明（繁體中文）

AI Prompt Bridge 是支援 ChatGPT、Gemini、Claude、DeepSeek 等網站的 Tampermonkey 使用者腳本，可搬運 AI 回答、產生跨 AI 提示詞，以及將對話匯出為 Word／OneNote 友善格式。

> **版本狀態**：本文件以 v1.85 的預期行為為主；JavaScript 語法檢查不等於實際擷取驗收。ChatGPT 新版 DIL 介面及 Gemini 完整 Session 尚未完成 Opera＋OneNote 實機驗證。若使用者訊息無法辨識，程式可能拒絕匯出，以免把部分對話誤當完整 Session。
>
> **歷史紀錄**：本檔案保留 v1.71 之前的原始完整 README，歷史章節中的快捷鍵說明及舊字體設定，可能已被新版本取代。請以本頁「目前快捷鍵」為準。

## 目前快捷鍵與用途

| 快捷鍵 | 作用範圍 | 輸出用途 |
| --- | --- | --- |
| **Alt+W** | 最新一則 AI 完整回答（不是整段對話） | 可編輯的 Word／OneNote 富文本，預期正文 18pt |
| **Alt+Shift+W** | 最新一則 AI 完整回答 | 盡量接近畫面配置的視覺富文本 |
| **Alt+N** | 目前頁面已載入的整個 Session：使用者問題＋AI 回答 | Word／OneNote 富文本 |
| **Alt+S** | 目前頁面已載入的整個 Session：使用者問題＋AI 回答 | 原始純文字 |
| **Alt+C** | 選取文字或最近回答 | 暫存並複製文字，供其他 AI 使用 |
| **Alt+V** | 將暫存內容轉為 Cursor 修正提示詞 | 貼給 ChatGPT／Cursor 使用 |
| **Alt+B／Alt+R** | 腳本面板 | 隱藏／顯示；重置位置 |

### ChatGPT 與 Gemini 操作方式

1. 開啟目標聊天。想保存**最新 AI 回答**，按 `Alt+W`，切換至 OneNote 後貼上；想保存**整個聊天 Session**，按 `Alt+N`（富文本）或 `Alt+S`（純文字）。
2. 對話過長時，先向上捲動使歷史內容載入；腳本只能擷取網頁當下已渲染或可辨識的內容，無法保證取得未載入的歷史訊息。
3. 當出現「無法確認使用者問題是否完整載入」時，代表安全檢查拒絕複製，**不是已成功備份**。此時可在 DevTools Console 查看 `[AI Prompt Bridge]` 診斷資訊。
4. ChatGPT 使用 DIL 介面時，Alt+W 優先使用 `DilResponseRoot` 整個回答容器，而非只抓最後一段；Gemini 仍須在實際頁面驗證選擇器與完整性。
5. 對表格、程式碼、Writing Block、圖片和 OneNote 字型，均須檢查貼上結果；瀏覽器複製成功不保證 Office 保留全部樣式。

## 安裝或更新

1. 在 Tampermonkey 匯出備份目前版本。
2. 將 `ai-prompt-bridge.user.js` 完整內容貼入既有腳本並儲存，不要與舊版本同時啟用。
3. 重新整理 ChatGPT／Gemini 分頁；必要時在 Opera 擴充功能設定確認 Tampermonkey 有網站存取權及使用者腳本權限。
4. 確認腳本標頭 `@version` 及內部 `AI_PROMPT_BRIDGE_VERSION` 均為 `1.85.0`。

## v1.83～v1.85 更新摘要

### v1.83 — ChatGPT DIL 完整回答擷取

- 根據 Opera DOM 診斷，優先擷取包含開頭、課表 A／B／C、結尾的整個 `DilResponseRoot`。
- 保留回答內部 Writing Block 的可見正文，不將它直接視為輸入框刪除。
- 在匯出前比較前後文字與標題；若懷疑清理造成漏段，停止複製並記錄診斷。
- 其他快捷鍵原則上保留既有行為，**不代表已通過新介面回歸驗證**。

### v1.84 — ChatGPT／Gemini 擷取來源整合

- 對最新回答與完整 Session 增加共用蒐集／檢查邏輯；完整 Session 應按畫面順序涵蓋 User 與 AI。
- 若 DOM 只能辨識 AI 回答，卻無法確認 User 訊息，Alt+N／Alt+S 可能拒絕匯出，避免顯示假成功。
- Gemini 使用既有容器辨識及 fallback；尚未從使用者的實際 Gemini DOM 完成驗證。

### v1.85 — ChatGPT 使用者訊息（User Bubble）辨識

- 改進 ChatGPT 使用者問題容器的偵測，嘗試支援不同世代的 role／testid／class 標記。
- 避免將回答內的 Writing Block、Sidebar、Composer 誤認成 User 訊息。
- Alt+N 與 Alt+S 共用 Session 訊息清單，盡量維持原始順序及避免重複擷取。
- 若無法確認完整對話，仍會拒絕覆寫剪貼簿；**並未保證所有網頁或所有歷史訊息可完整擷取**。
- Alt+W、Alt+Shift+W、Alt+C、Alt+V、Review、Panel 等沿用既有功能。

## 發布前驗收清單

- [ ] ChatGPT Alt+W：從第一段到最後一段完整，無其他對話混入。
- [ ] ChatGPT Alt+N：每一個已載入的 User 問句與 AI 回答都按順序出現。
- [ ] ChatGPT Alt+S：與 Alt+N 同一份訊息順序，格式改成純文字。
- [ ] Gemini Alt+W／Alt+N／Alt+S：分別核對最新回答與整段對話。
- [ ] OneNote：18pt 正文、標題、清單、表格、程式碼換行、Writing Block 已檢查。
- [ ] Alt+C／Alt+V／Alt+B／Alt+R、Panel、Review、Project Context 未回歸。
- [ ] `node --check ai-prompt-bridge.user.js`、`git diff --check` 與實機貼上測試通過後再提交。

---

# 原版 README 歷史紀錄（保留原文，版本截至 v1.71）
# AI Prompt Bridge v1.71

AI Prompt Bridge 是一個 Tampermonkey userscript，用來在 ChatGPT、Gemini、Claude、DeepSeek、Perplexity、Qwen、Cursor 等頁面之間快速搬運內容、生成 review prompt、生成 Cursor fix prompt、整理筆記，以及複製 Word / OneNote 可用的乾淨富文本。

> v1.8 是 public-safe 版本：預設不包含作者個人專案名稱、本機路徑或私人工作流。所有 Project Context 都改成通用模板。

---

## 1. 功能總覽

```text
Alt+C：抓目前 AI 回覆 / 選取文字，存暫存區並複製純文字
Alt+V：把暫存內容轉成 Cursor 修正 Prompt
Alt+S：複製目前頁面整個 session 純文字
Alt+N：把暫存內容轉成 OneNote / Markdown 筆記整理 Prompt
Alt+W：複製單段 / 選取內容的 Word / OneNote 富文本格式
Alt+Shift+W：複製整個 session 的 Word / OneNote 富文本格式
Alt+B：隱藏 / 顯示面板
Alt+R：重置面板位置
```

---

## 2. 支援網站

```text
https://chatgpt.com/*
https://chat.openai.com/*
https://gemini.google.com/*
https://claude.ai/*
https://chat.deepseek.com/*
https://www.perplexity.ai/*
https://chat.qwen.ai/*
https://cursor.com/*
```

---

## 3. 安裝方式

### 3.1 安裝 Tampermonkey

在 Chrome / Edge / Opera 安裝 Tampermonkey。

### 3.2 匯入腳本

```text
Tampermonkey Dashboard
→ 新增腳本
→ 貼上 ai-prompt-bridge.user.js 全部內容
→ Ctrl+S 儲存
```

### 3.3 Opera 必開設定

如果使用 Opera，請到：

```text
opera://extensions
```

確認：

```text
研發人員模式：開
Tampermonkey：啟用
網站存取權：在所有網站上
允許使用者腳本令碼：開
```

如果 `允許使用者腳本令碼` 沒開，腳本會出現在 Tampermonkey 選單，但不會真正注入頁面。

---

## 4. Project Context

v1.8 預設只提供通用 Project Context，不包含任何私人專案名稱或本機路徑。

內建選項：

```text
Auto Detect
Generic Project
Python GUI App
Browser Extension / Userscript
Data / Quant Analysis
Media Processing Tool
Downloader / Automation Tool
```

### 4.1 為什麼移除私人專案？

公開分享 userscript 時，不應該內建作者私人專案名稱、本機資料夾、客戶資訊、公司內部專案、特殊路徑或工作流。

v1.8 的原則：

```text
Public script：只放通用模板
Private presets：由使用者自行保存在本機私人版本或另行維護
```

---

## 5. 面板按鈕

```text
Project Context 下拉選單

① 抓這邊並複製 Alt+C
② 複製暫存原文
③ 給 Gemini 看 UI
④ 給對方審 Code
⑤ 給 ChatGPT 轉 Cursor Alt+V
⑥ 變成 Cursor Rule
⑦ 複製整個 Session Alt+S
⑨ 整理成 OneNote 筆記 Alt+N
⑩ 複製 Word/OneNote 格式 Alt+W
⑪ 複製整頁 Word/OneNote Alt+Shift+W
⑧ 重置面板位置
🙈 隱藏 Alt+B
```

---

## 6. 基本使用邏輯

```text
來源 AI：Alt+C
目標 AI：Alt+V / Alt+N / Code Review / Visual Review
輸入框：Ctrl+V
送出
```

### 6.1 Gemini → ChatGPT → Cursor

```text
1. Gemini 看截圖或分析 UI 問題
2. Gemini 回答完成後按 Alt+C
3. 切到 ChatGPT
4. 按 Alt+V
5. ChatGPT 輸入框 Ctrl+V
6. ChatGPT 產出 Cursor 修正 prompt
7. 貼到 Cursor Composer
```

### 6.2 ChatGPT → DeepSeek → ChatGPT

```text
1. ChatGPT 先產出修正方向
2. 按 Alt+C
3. 切到 DeepSeek
4. 點 ④ 給對方審 Code
5. DeepSeek 輸入框 Ctrl+V
6. DeepSeek review 完後按 Alt+C
7. 切回 ChatGPT
8. 按 Alt+V
9. ChatGPT 整合成最終 Cursor prompt
```

---

## 7. OneNote / Markdown 筆記整理

### 7.1 單段整理

```text
1. 在來源 AI 選取有用段落
2. 按 Alt+C
3. 切到 ChatGPT
4. 按 Alt+N
5. ChatGPT 輸入框 Ctrl+V
6. 送出
7. 複製整理後內容到 OneNote / Notion / Markdown
```

### 7.2 整段 session 整理

```text
1. 在目前 AI 頁面按 Alt+S
2. 切到 ChatGPT
3. 按 Alt+N
4. ChatGPT 輸入框 Ctrl+V
5. 送出
6. 將整理後版本貼到 OneNote / Markdown
```

---

## 8. Word / OneNote 富文本複製

### 8.1 複製單段格式

```text
1. 在 AI 頁面選取要保存的內容
2. 按 Alt+W
3. 到 Word / OneNote / Outlook / Notion
4. Ctrl+V
```

若未選取內容，會嘗試自動抓最後一段 AI 回答。

### 8.2 複製整個 session 格式

```text
1. 在 AI 頁面先往上捲動，讓舊訊息載入
2. 按 Alt+Shift+W
3. 到 Word / OneNote / Outlook / Notion
4. Ctrl+V
```

`Alt+Shift+W` 會自動加入：

```text
AI Session Export
Source
Captured At
URL
```

---

## 9. Alt+S vs Alt+Shift+W

| 快捷鍵 | 格式 | 適合用途 |
|---|---|---|
| Alt+S | 純文字 | Notepad++、raw log、交給 ChatGPT 整理 |
| Alt+Shift+W | HTML 富文本 + 純文字 | Word、OneNote、Outlook、Notion |

---

## 10. 面板拖曳

v1.7 起，面板內所有非功能區域都可拖曳。

可以拖曳：

```text
面板標題列
面板空白區
提示文字區
按鈕之間的間距
Project Context 周圍空白區
```

不會觸發拖曳：

```text
按鈕
下拉選單
輸入框
文字區
連結
可編輯區域
```

---

## 11. 面板不見 / 無作用排查

### 11.1 面板不見

```text
Alt+R：重置面板位置
Alt+B：隱藏 / 顯示面板
```

### 11.2 腳本沒注入

在 AI 頁面按 F12 → Console，搜尋：

```text
[AI Prompt Bridge] injected
```

如果沒有，檢查：

```text
Tampermonkey 是否啟用
AI Prompt Bridge 是否啟用
網站存取權是否是「在所有網站上」
Opera 是否開啟「允許使用者腳本令碼」
目前網址是否符合 @match
```

---

## 12. 隱私與公開分享原則

v1.8 是 public-safe build。

公開版本不應包含：

```text
私人專案名稱
本機絕對路徑
客戶名稱
公司內部 repo
API key / token
cookies
個人 email 以外的敏感資訊
```

建議做法：

```text
公開版：使用 ai-prompt-bridge.user.js
私人版：自己另存 ai-prompt-bridge.private.user.js，放個人專案 preset
```

---

## 13. Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "chore: remove private project presets from public build" -m "- Remove personal project names and local paths from default Project Context presets.
- Replace private presets with generic public-safe templates.
- Keep project-aware prompt injection while avoiding exposure of private repositories.
- Update README with public-safe usage, privacy guidance, and generic project contexts."
```

---

## v1.9：OneNote 20pt 舒適字體輸出

v1.9 針對 OneNote / Word 富文本貼上做字體改善。

### 為什麼 OneNote 貼上字體常常太小？

OneNote 是「無限畫布」設計，不像 Word 以 A4 紙張為中心。它常用 10.5pt～11pt 作為預設字體，這在 2K / 4K 螢幕上會顯得太小。從網頁貼入 HTML 時，OneNote 又會優先採用剪貼簿裡的 HTML 樣式，所以只改 OneNote 預設字型不一定能影響外部貼上的內容。

因此 v1.9 在 `Alt+W` 與 `Alt+Shift+W` 複製 HTML 時，直接注入 OneNote 友善的大字體樣式。

---

### v1.9 字體規則

```text
一般內文：20pt
大標題 H1/H2/H3/H4：維持來源原本大小，不再強制放大
code / pre：16pt
行高：1.6
字體：Microsoft JhengHei / Segoe UI / Calibri / Noto Sans TC
```

---

### 影響範圍

這些功能會使用 20pt 富文本：

```text
Alt+W：複製單段 / 選取內容到 Word / OneNote
Alt+Shift+W：複製整個 session 到 Word / OneNote
```

不受影響：

```text
Alt+C：仍保留純文字 / AI 搬運用途
Alt+S：仍保留純文字 session 備份用途
Alt+N：仍是產生筆記整理 prompt
Alt+V：仍是 Cursor fix prompt
```

---

### 使用方式

```text
1. 在 ChatGPT / Gemini / Claude / DeepSeek 頁面
2. 選取要複製的內容，或不選取直接抓最後一段回答
3. 按 Alt+W
4. 到 OneNote / Word Ctrl+V
```

完整 session：

```text
1. 先往上捲動，讓舊訊息載入
2. 按 Alt+Shift+W
3. 到 OneNote / Word Ctrl+V
```

---

### OneNote 本身也可以調整

如果你希望自己手動輸入的字也變大，可以在 OneNote：

```text
檔案
→ 選項
→ 一般
→ 預設字型
→ 大小改成 18 或 20
```

但這只影響 OneNote 自己的新輸入內容。從網頁貼上的 HTML 仍會以剪貼簿 HTML 樣式為主，所以 v1.9 的 20pt HTML 注入仍然必要。

---

## v1.9 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "feat: improve OneNote rich-text font size" -m "- Set Word / OneNote rich-text exports to a 20pt readable default font size.
- Add larger heading sizes and comfortable line-height for pasted AI content.
- Apply inline styles to improve OneNote compatibility.
- Keep Alt+C and Alt+S plain-text workflows unchanged.
- Update README with OneNote font behavior and v1.9 usage notes."
```

---

## v1.10：保留大標題原本大小，只放大內文字體

v1.10 修正 v1.9 的字體策略：

```text
v1.9：內文 20pt，H1/H2/H3/H4 也被強制放大
v1.10：內文 / 小字體改成 20pt，大標題維持原本大小
```

### 為什麼要這樣改？

貼到 OneNote 時，最需要改善的是：

```text
一般段落太小
清單太小
表格文字太小
span / div 小字太小
```

但 ChatGPT / Gemini 原本的大標題通常已經夠大，如果再強制變成 30pt / 26pt，貼到 OneNote 會顯得過大、版面不平衡。

所以 v1.10 改成：

```text
一般內文：20pt
清單：20pt
表格：20pt
span / div 小字：20pt
code / pre：16pt
大標題 H1/H2/H3/H4/H5/H6：不強制指定 font-size，盡量保留來源大小
```

### 影響範圍

```text
Alt+W：單段 / 選取內容富文本
Alt+Shift+W：整個 session 富文本
```

不影響：

```text
Alt+C
Alt+S
Alt+N
Alt+V
Project Context
面板拖曳
```

---

## v1.10 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve heading sizes in OneNote rich text export" -m "- Keep original heading font sizes when copying rich text to Word / OneNote.
- Enlarge normal body text, list items, table cells, divs, and spans to 20pt.
- Keep code and preformatted blocks at 16pt for readability.
- Update README with v1.10 OneNote typography behavior."
```

---

## v1.12：恢復 Alt+S 原始 Session，Alt+N 改成一鍵貼 OneNote

v1.12 依照使用習慣重新分配快捷鍵：

```text
Alt+S：保留原本功能，複製整個 session 原始純文字
Alt+N：新的 OneNote 20pt 富文本 session，一鍵複製到 OneNote / Word
Alt+Shift+N：保留舊的「整理成 OneNote / Markdown 筆記 Prompt」
Alt+Shift+W：保留完整 session 富文本複製的相容快捷鍵
```

### 為什麼這樣改？

`Alt+S` 原本已經形成肌肉記憶，用來保存 raw session / 貼到 Notepad++ / 交給 AI 再整理。
因此 v1.12 恢復 `Alt+S` 原始功能。

`Alt+N` 原本是「產生 OneNote 筆記整理 Prompt」，但它和「直接複製到 OneNote」使用情境高度重疊，所以改成：

```text
Alt+N = 直接把整個 session 複製成 OneNote / Word 富文本
```

### 字體規則

```text
一般內文：20pt
清單：20pt
表格文字：20pt
span / div 小字：20pt
code / pre：16pt
大標題 H1/H2/H3/H4/H5/H6：維持來源原本大小，不強制放大
```

### 使用方式

原始 session 備份：

```text
Alt+S
→ Notepad++ / raw log / ChatGPT
→ Ctrl+V
```

整個 session 直接貼到 OneNote：

```text
Alt+N
→ OneNote / Word / Outlook
→ Ctrl+V
```

舊版整理筆記 Prompt：

```text
Alt+Shift+N
→ ChatGPT 輸入框
→ Ctrl+V
```

---

## v1.12 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "feat: map Alt+N to OneNote full-session rich copy" -m "- Restore Alt+S as the original full-session raw text copy shortcut.
- Make Alt+N copy the full current AI session as OneNote / Word rich text.
- Preserve heading sizes while enlarging body text to 20pt for OneNote readability.
- Move the old OneNote note-prompt generator to Alt+Shift+N.
- Keep Alt+Shift+W as a compatibility shortcut for full-session rich text export."
```

---

## v1.13：明確定義 Alt+N 是 Alt+W 的全 Session 加強版

v1.13 主要是把功能定義整理清楚：

```text
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
Alt+N：整個 session → OneNote / Word 富文本
Alt+S：整個 session → 原始純文字
```

### Alt+N 正式定位

`Alt+N` 不是整理 Prompt。
`Alt+N` 是 `Alt+W` 的加強版：

```text
Alt+W = 複製單段內容到 OneNote / Word
Alt+N = 複製整個 session 到 OneNote / Word
```

### Alt+N 輸出規則

```text
來源：目前頁面整個已載入 session
輸出：乾淨 HTML 富文本 + 純文字備援
貼到：OneNote / Word / Outlook / Notion / Google Docs
內文：20pt
清單：20pt
表格文字：20pt
span / div 小字：20pt
code / pre：16pt
大標題 H1/H2/H3/H4/H5/H6：維持來源原本大小，不強制放大
```

### Alt+S 保留原本功能

`Alt+S` 仍是原本的 raw session：

```text
Alt+S
→ 複製整個 session 原始純文字
→ 適合貼到 Notepad++ / raw log / 再丟給 ChatGPT 整理
```

### 使用方式

複製整個 session 到 OneNote：

```text
1. 在 ChatGPT / Gemini / Claude / DeepSeek 頁面
2. 如果對話很長，先往上捲動讓舊訊息載入
3. 按 Alt+N
4. 到 OneNote / Word
5. Ctrl+V
```

複製整個 session 原始純文字：

```text
1. 在 AI 頁面按 Alt+S
2. 到 Notepad++ / ChatGPT
3. Ctrl+V
```

---

## v1.13 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "docs: clarify Alt+N full-session OneNote export" -m "- Clarify that Alt+N is the full-session enhanced version of Alt+W.
- Keep Alt+S as the original raw full-session text copy shortcut.
- Update panel labels and hints to distinguish raw session copy from OneNote rich-text export.
- Document that Alt+N exports the loaded full session with 20pt body text and preserved heading sizes."
```

---

## v1.14：修正 Alt+N 全 Session 擷取與圖片保留

v1.14 修正 `Alt+N` 和 `Alt+W` 的差異問題。

### 問題原因

之前的 `Alt+N` 使用過度保守的 transcript selector，可能只抓到部分訊息，導致看起來不像完整 session。
而某些 fallback 會抓到整個頁面 root，導致 sidebar、聊天列表、非對話區一起被帶進去。

### v1.14 修正

```text
1. ChatGPT 優先使用 [data-message-author-role] 逐則抓 user / assistant 訊息。
2. 不再用整個頁面 root 當主要來源，避免 sidebar 被一起複製。
3. 每則訊息會加上 User / Assistant 區塊標題。
4. Alt+N 會複製目前已載入 DOM 的整個 session。
5. 若對話很長，仍需先往上捲動讓舊訊息載入。
```

### 圖片支援

`Alt+W` 與 `Alt+N` 會保留 HTML 內的 `<img>` 標籤，並把圖片來源轉成絕對 URL。

但要注意：

```text
1. Word / OneNote 是否能真的貼出圖片，取決於該圖片 URL 是否可被 OneNote / Word 讀取。
2. 如果圖片是 blob:、受權限保護、需要登入 token、或被 CORS 限制，OneNote / Word 可能只貼文字或空白。
3. ChatGPT 生成圖有時候是受保護下載連結，瀏覽器看得到，不代表 OneNote 一定能直接嵌入。
4. 最穩方式仍是圖片另存後再插入 OneNote。
```

### 快捷鍵定義

```text
Alt+W：單段 / 選取內容 → OneNote / Word 富文本，會嘗試保留圖片
Alt+N：整個已載入 session → OneNote / Word 富文本，會嘗試保留圖片
Alt+S：整個 session 原始純文字
```

---

## v1.14 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: improve full-session rich text extraction" -m "- Fix Alt+N full-session export to collect ChatGPT user and assistant messages via data-message-author-role.
- Avoid copying sidebar and non-conversation UI into rich session exports.
- Preserve image tags in Alt+W and Alt+N rich-text exports when browser clipboard allows it.
- Add source URL normalization for images and document image-copy limitations.
- Update README with full-session extraction and image handling notes."
```

---

## v1.15：修正 Alt+W 單段複製與圖片 / 連結保留

v1.15 修正 `Alt+W` 看起來內容不完整的問題。

### 問題原因

`Alt+W` 是單段 / 選取內容富文本複製，不是整個 session。
但舊版在 ChatGPT 頁面抓最新 assistant 訊息時，可能只抓 `.markdown` 文字區，導致圖片卡片、下載卡片、按鈕式連結被排除。

另外，舊版清理 HTML 時會直接移除所有 `button`，這會誤刪某些 AI 平台用 button 包裝的檔案卡片 / 下載卡片。

### v1.15 修正

```text
1. ChatGPT 的 Alt+W 優先抓完整 assistant 訊息容器，而不是只抓 .markdown。
2. 清理 HTML 前先保留有意義的 button 文字、連結與圖片。
3. text/plain 備援內容會補上連結 URL 與圖片標記。
4. Alt+W / Alt+N 都會嘗試保留 <img>。
```

### 圖片限制

`Alt+W` / `Alt+N` 會嘗試保留圖片，但是否能貼進 OneNote / Word 取決於圖片來源：

```text
可成功：公開圖片 URL、一般 https 圖片
可能失敗：blob: 圖片、需登入 token 的圖片、ChatGPT 受保護生成圖、CORS / 權限限制圖片
```

最穩方式仍是圖片另存後再插入 OneNote。

---

## v1.15 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve links and images in rich copy" -m "- Make Alt+W prefer the full ChatGPT assistant message container instead of markdown-only content.
- Preserve meaningful button-based cards before removing utility buttons.
- Add link URLs and image markers to plain-text clipboard fallback.
- Keep image tags and normalize image URLs for Word / OneNote rich-text paste.
- Update README with Alt+W behavior and image-copy limitations."
```

---

## v1.16：修正 Alt+S 沒反應

v1.16 修正 `Alt+S` 沒反應的問題。

### 問題原因

v1.12～v1.15 期間，`Alt+S` 已經被重新定義為「原本的完整 session 原始純文字」，但是腳本內部缺少 `copyFullSessionRawText()` 包裝函式，導致快捷鍵觸發時會在 Console 出現 `ReferenceError`，看起來就像完全沒反應。

### v1.16 修正

```text
1. 補回 copyFullSessionRawText()，內部呼叫 captureFullSession()
2. Alt+S 恢復為完整 session 原始純文字
3. Alt+N 維持為完整 session → OneNote / Word 富文本
4. keydown 改成 capture phase，提高快捷鍵被頁面攔截前觸發的機率
5. 增加 event.code fallback，避免不同鍵盤語系下 event.key 判斷失效
6. Tampermonkey 選單新增 Test Shortcut / Copy Raw Session Now，方便排查
```

### 快捷鍵

```text
Alt+S：完整 session 原始純文字
Alt+N：完整 session → OneNote / Word 富文本
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
Alt+C：單段原文 / AI 搬運暫存
```

### 如果 Alt+S 還是沒反應

請在 ChatGPT 頁面點 Tampermonkey 圖示，選：

```text
Test Shortcut / Copy Raw Session Now
```

如果選單可以複製，代表腳本正常，是瀏覽器或網站攔截快捷鍵。
如果選單也不能複製，請開 F12 → Console 看錯誤訊息。

---

## v1.16 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: restore Alt+S raw session copy" -m "- Add the missing copyFullSessionRawText wrapper for full-session raw text export.
- Restore Alt+S as the original raw full-session copy shortcut.
- Keep Alt+N as the full-session OneNote / Word rich-text export.
- Improve shortcut reliability with capture-phase keydown handling and event.code fallback.
- Add a Tampermonkey menu command for raw session copy testing."
```

---

## v1.17：清理 Alt+S / Alt+V 不必要文字

v1.17 修正 `Alt+S` 和 `Alt+V` 會生成不必要文字的問題。

### 修正原因

舊版 `Alt+S` 會在 structured transcript 和 generic page text 之間選比較長的內容。
ChatGPT 頁面的 generic text 很容易包含：

```text
左側 sidebar
聊天歷史
導覽選單
AI Prompt Bridge 面板文字
Project Context 下拉選單
頁面提示文字
```

這導致 `Alt+S` 複製出一大段非對話內容，`Alt+V` 再包裝這些暫存內容時，也會一起把雜訊帶進 Cursor prompt。

### v1.17 修正

```text
1. Alt+S 優先使用 structured transcript，不再因為 generic text 比較長就改抓整頁。
2. ChatGPT 使用 data-message-author-role 抓 user / assistant 對話。
3. generic fallback 會移除 sidebar、nav、header、footer、composer、AI Prompt Bridge 面板。
4. Alt+S 不再自動加 # Full Session Export / Source / Captured_At / URL header。
5. Alt+V 預設不再注入 Source / Captured_At / URL。
6. Project Context 只有在手動選擇具體 preset 時才會注入。
7. Auto Detect 不再掃描整個 body，避免被 AI Prompt Bridge 面板文字誤判成 Python GUI / Media Tool。
8. Alt+V prompt 縮短，只保留必要 Cursor 修正要求。
```

### 快捷鍵保持不變

```text
Alt+S：完整 session 原始純文字
Alt+V：把暫存內容轉成 Cursor Fix Prompt
Alt+N：完整 session → OneNote / Word 富文本
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
```

---

## v1.17 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: clean noisy session and cursor prompts" -m "- Make Alt+S prefer structured transcripts instead of longer generic page text.
- Remove sidebar, navigation, composer, and AI Prompt Bridge panel text from fallback session exports.
- Stop adding export metadata headers to raw Alt+S session copies.
- Keep Project Context out of prompts unless a concrete preset is manually selected.
- Simplify Alt+V Cursor Fix prompt to avoid unnecessary Source, URL, and auto-detected project text."
```

---

## v1.18：修正 Alt+N / Alt+W 混淆與全 Session 提示

v1.18 針對「按 Alt+N 卻只看到 125 字」這類混淆做修正。

### 問題原因

`Alt+W` 是單段 / 選取內容富文本複製。
`Alt+N` 才是完整 session 富文本複製。

舊版 toast 都寫「OneNote 富文本」，看起來很像同一個功能，因此容易誤判到底觸發了 Alt+W 還是 Alt+N。

### v1.18 修正

```text
1. Alt+W toast 改成：Alt+W 單段已複製到 OneNote / Word
2. Alt+N toast 改成：Alt+N 全 Session 已複製到 OneNote / Word
3. Alt+N 會顯示訊息數與字數，例如：8 則 / 3200 字
4. Alt+N 強制忽略目前選取文字，只抓整個 session
5. Alt+Shift+W 保留為全 session 富文本備用快捷鍵
6. keydown 改成 capture phase 並使用 stopImmediatePropagation，降低被 ChatGPT / Gemini 攔截機率
7. 面板按鈕文案改成更直覺：
   - Alt+S 全 Session 原始純文字
   - Alt+W 單段 → OneNote/Word 20pt
   - Alt+N 全 Session → OneNote/Word 20pt
```

### 正確快捷鍵定義

```text
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
Alt+N：整個已載入 session → OneNote / Word 富文本
Alt+S：整個已載入 session → 原始純文字
```

### 如果 Alt+N 顯示只抓到 1 則

代表目前頁面 DOM 只載入了一則訊息，請先往上捲動讓舊訊息載入，再按 Alt+N。

---

## v1.18 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: clarify Alt+N full-session export" -m "- Make Alt+N full-session rich export ignore current text selection.
- Add message count and character count to full-session OneNote / Word export toast.
- Make Alt+W toast clearly identify single-answer rich copy.
- Update panel labels to distinguish raw session, single-answer rich copy, and full-session rich copy.
- Improve shortcut reliability with capture-phase keydown and stopImmediatePropagation.
- Update README with v1.18 shortcut behavior and troubleshooting notes."
```

---

## v1.19：修正 ChatGPT 新版版面 Alt+W 找不到 AI 回答

v1.19 修正新版 ChatGPT / 專案頁面中，按 `Alt+W` 出現：

```text
沒有找到可複製的 AI 回答。請先選取內容，或確認目前頁面有 AI 回覆。
```

### 問題原因

ChatGPT 的 DOM 版面會變動。部分頁面不一定有舊版 `.markdown`、`.agent-turn` 或 `[data-message-author-role="assistant"]` 結構，導致 `Alt+W` 找不到最新回答。

### v1.19 修正

```text
1. 增加新版 ChatGPT selector：
   - [data-testid*="conversation-turn"]
   - [data-testid*="assistant"]
   - [class*="group/conversation-turn"]
   - article
   - main article
   - main [class*="markdown"]
   - main [class*="prose"]

2. Alt+W 加入 visible content fallback。
3. fallback 會排除 sidebar、composer、AI Prompt Bridge 面板、輸入框與導覽列。
4. Alt+C 若 getLastAnswer 失敗，也會改用同一套 visible fallback。
5. 錯誤提示改成建議使用手動選取，或 Alt+S / Alt+N 複製整個 session。
```

### 使用建議

```text
Alt+W：複製目前最新可見 AI 回答或手動選取內容
Alt+S：複製完整 session 原始純文字
Alt+N：複製完整 session 到 OneNote / Word
```

如果 `Alt+W` 在特殊頁面仍抓不到，請直接框選要保存的段落再按 `Alt+W`。

---

## v1.19 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: improve ChatGPT answer detection for rich copy" -m "- Add robust ChatGPT selectors for newer conversation layouts.
- Add visible-content fallback for Alt+W when standard answer selectors miss.
- Exclude sidebar, composer, navigation, and AI Prompt Bridge panel from fallback extraction.
- Let Alt+C reuse the latest-answer fallback when normal text extraction fails.
- Update README with v1.19 troubleshooting notes for Alt+W."
```

---

## v1.20：修正 Alt+W 誤觸發全 Session

v1.20 修正 `Alt+W` 有時被判定成 `Alt+Shift+W`，導致變成完整 session 複製的問題。

### 問題原因

`Alt+N` 已經是正式的完整 session → OneNote / Word 富文本快捷鍵。
`Alt+Shift+W` 原本只是保留相容用的備用快捷鍵，但在部分瀏覽器 / 鍵盤狀態 / 輸入法情境下，可能造成使用者按 `Alt+W` 時誤以為觸發到完整 session 匯出。

### v1.20 修正

```text
1. Alt+W：固定為單段 / 選取內容 → OneNote / Word 富文本
2. Alt+Shift+W：也改成單段 / 選取內容 → OneNote / Word 富文本
3. 完整 session 富文本只使用 Alt+N
4. 面板保留一個「全 Session → OneNote/Word 備用按鈕」，但不再綁 Alt+Shift+W
```

### 最新快捷鍵定義

```text
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
Alt+Shift+W：同 Alt+W，避免誤觸變完整 session
Alt+N：完整 session → OneNote / Word 富文本
Alt+S：完整 session → 原始純文字
```

---

## v1.20 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: prevent Alt+W from triggering full-session export" -m "- Make Alt+W always perform single-answer rich text copy.
- Change Alt+Shift+W to the same single-answer rich copy behavior to avoid accidental full-session export.
- Keep Alt+N as the only keyboard shortcut for full-session OneNote / Word rich-text export.
- Keep a panel-only fallback button for full-session rich export.
- Update README with v1.20 shortcut behavior."
```

---

## v1.21：修正 Alt+W 仍複製整個 Session

v1.21 針對 `Alt+W` 仍然抓到整個 session 的問題做強化修正。

### 問題原因

v1.20 已經移除 `Alt+Shift+W` 的完整 session 快捷鍵，但 `Alt+W` 的「自動抓最新回答」仍可能選到過大的 ChatGPT 容器，例如：

```text
main
article 外層容器
conversation-turn 外層容器
包含多個 [data-message-author-role] 的父層
```

這些容器看起來像一段回答，但實際上可能包住整個 session。

### v1.21 修正

```text
1. Alt+W 不再使用 main / article / conversation root 當優先候選。
2. Alt+W 會拒絕包含多個 [data-message-author-role] 的容器。
3. Alt+W 會拒絕過大的 root / main / body 類容器。
4. Alt+W fallback 改成 single-answer fallback，不再用全頁 div fallback。
5. 如果候選內容像完整 session，Alt+W 會停止並提醒：
   - 手動框選單段後再按 Alt+W
   - 完整 session 請用 Alt+N
```

### 最新定義

```text
Alt+W：只允許單段 / 選取內容
Alt+N：完整 session → OneNote / Word
Alt+S：完整 session → 原始純文字
```

### 使用建議

如果自動偵測仍不準，請直接用滑鼠框選紅圈段落，再按 `Alt+W`。
手動選取永遠是最高優先。

---

## v1.21 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: prevent Alt+W from copying whole session containers" -m "- Harden Alt+W latest-answer detection to reject whole-session containers.
- Reject body, main, root, and elements containing multiple data-message-author-role nodes for single-answer copy.
- Replace broad visible div fallback with a strict single-answer fallback.
- Stop Alt+W with a clear warning if the candidate looks like a full session.
- Keep Alt+N as the full-session OneNote / Word rich-text export shortcut."
```

---

## v1.22：修正 Alt+W / Alt+Shift+W 找不到單段內容

v1.22 修正 `Alt+W` / `Alt+Shift+W` 在新版 ChatGPT 頁面中出現：

```text
沒有找到可複製的 AI 回答
```

或因為過度保守而抓不到目前可見回答的問題。

### 問題原因

v1.21 為了避免 `Alt+W` 誤抓整個 session，把 root / main / 外層 conversation container 都擋掉。
這雖然避免了全 session 誤複製，但在新版 ChatGPT DOM 中，有些回答沒有穩定的 `.markdown` / `.prose` 單段節點，因此會抓不到。

### v1.22 修正

```text
1. Alt+W 保持「只複製單段」原則。
2. Alt+Shift+W 同 Alt+W，也只複製單段。
3. 新增 safe visible-text fallback：
   - 只抓目前螢幕可見的 p / li / h1-h4 / blockquote / pre / table
   - 排除 sidebar、composer、AI Prompt Bridge 面板、輸入框與導覽列
   - 限制最大文字量，避免複製整個 session
4. 若標準 selector 找不到回答，Alt+W 會改抓目前 viewport 內的可見回答文字。
5. 手動框選仍是最高優先。
```

### 最新快捷鍵

```text
Alt+W：單段 / 選取內容 → OneNote / Word 富文本
Alt+Shift+W：同 Alt+W，單段 / 選取內容
Alt+N：完整 session → OneNote / Word 富文本
Alt+S：完整 session → 原始純文字
```

---

## v1.22 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: add safe visible fallback for Alt+W" -m "- Keep Alt+W and Alt+Shift+W as single-answer rich copy only.
- Add a safe visible-text fallback for newer ChatGPT layouts where standard answer selectors miss.
- Collect only visible viewport text blocks and exclude sidebar, composer, navigation, and bridge UI.
- Cap fallback text length to prevent whole-session copying.
- Update README with v1.22 Alt+W fallback behavior."
```

---

## v1.23：完整修復 Alt+W / Alt+Shift+W / Alt+N 匯出異常

v1.23 是針對 v1.19～v1.22 的完整收斂修正版，不再用過寬的全頁 fallback。

### 修正問題

```text
1. Alt+W / Alt+Shift+W 不應複製整個 session。
2. Alt+W 不應抓到畫面上方舊回答或無意義範例文字。
3. Alt+W 應從目前可見回答區塊的第一段有效文字開始，例如：
   「這組圖的核心不是『上班沒用』，而是...」
4. Alt+N 不應輸出只有：
   ## 1. message
   ## 2. message
   但沒有內容的空白 session。
```

### v1.23 行為定義

```text
Alt+W：
- 有手動選取：只複製手動選取內容。
- 沒有手動選取：複製目前螢幕可見的最新 AI 回答段落。
- 不再抓 main/body/root/container。
- 不再複製整個 session。

Alt+Shift+W：
- 與 Alt+W 相同。
- 不再作為 full-session shortcut。

Alt+N：
- 完整 session → OneNote / Word 富文本。
- 改用 raw transcript 重建富文本，避免 DOM clone 後只剩 message 標題、內容空白。

Alt+S：
- 保持完整 session 原始純文字。
```

### 實作重點

```text
1. 新增 getCurrentVisibleAssistantContainer()：
   只找目前 viewport 內最接近輸入框的 AI 回答容器。

2. 新增 buildVisibleTextSegmentFromContainer()：
   從目前 AI 回答容器內，抓第一個可見有效文字段落開始往下整理。

3. 新增 textToRichBlock() / createTranscriptBlockFromText()：
   Alt+N 直接用 raw transcript 重建 HTML 富文本，避免空白 message。

4. 保留手動框選最高優先：
   想精準複製某一段，滑鼠框選後按 Alt+W。
```

---

## v1.23 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: stabilize rich copy and full-session export" -m "- Rebuild Alt+W and Alt+Shift+W to copy only the current visible AI answer segment.
- Avoid broad page, root, main, and whole-session fallbacks for single-answer rich copy.
- Start Alt+W export from the first visible meaningful text block in the current answer.
- Rebuild Alt+N rich full-session export from the raw transcript to prevent blank message sections.
- Keep Alt+S raw full-session export and other prompt workflows unchanged.
- Update README with v1.23 behavior and troubleshooting notes."
```

---

## v1.24：修正 Alt+W / Alt+Shift+W 仍抓到雜訊與錯段問題

v1.24 針對實測影片中的問題修正：

```text
1. Alt+W / Alt+Shift+W 不應出現 Visible AI Answer 標題。
2. Alt+W / Alt+Shift+W 不應複製「純文字」、「ChatGPT 說」、「複製 / 編輯 / 分享」等 UI 或輔助文字。
3. Alt+W / Alt+Shift+W 不應抓到畫面上方舊片段。
4. Alt+W / Alt+Shift+W 應只複製目前可見的 AI 回答正文。
```

### v1.24 行為

```text
Alt+W：
- 有手動選取：只複製選取內容。
- 沒有選取：只抓目前畫面可見的 AI 回答正文。
- 不再使用 getLatestAnswerElement 的全頁 fallback。
- 不再輸出 Visible AI Answer 標題。

Alt+Shift+W：
- 與 Alt+W 完全相同。
- 不再是 full-session 功能。

Alt+N：
- 維持完整 session → OneNote / Word。
- 繼續使用 raw transcript 重建 HTML，降低空白 message 風險。
```

### v1.24 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: remove noisy labels from rich copy" -m "- Make Alt+W and Alt+Shift+W copy only the current visible assistant body.
- Remove Visible AI Answer, ChatGPT 說, 純文字, and utility UI labels from rich-copy output.
- Stop Alt+W from using broad latest-answer fallback when no safe current answer is detected.
- Prefer primary markdown/prose content roots inside assistant messages.
- Keep Alt+N full-session rich export and Alt+S raw export behavior unchanged."
```

---

## v1.25：Alt+W 改為複製「最新 AI 回答整段」

v1.25 重新定義並修正 `Alt+W` / `Alt+Shift+W`：

```text
Alt+W 不是只複製目前 viewport 看到的幾個段落。
Alt+W 應該複製最新一則 assistant 回答的完整內容。
```

### 最新定義

```text
Alt+W：
- 有手動選取：複製手動選取內容。
- 沒有手動選取：複製最新一則 AI 回答整段內容。
- 輸出 Word / OneNote 可貼上的富文本。
- 不應複製整個 session。
- 不應插入 Visible AI Answer / ChatGPT 說 / 純文字 等雜訊標題。

Alt+Shift+W：
- 同 Alt+W。

Alt+N：
- 完整 session → Word / OneNote 富文本。

Alt+S：
- 完整 session → 原始純文字。
```

### v1.25 修正內容

```text
1. 新增 getLatestAssistantAnswerContainer()：
   找出最新一則 assistant 回答，而不是目前可見片段。

2. 新增 buildFullSingleAnswerElement()：
   從最新 assistant 回答內抓主要 markdown/prose 內容，完整複製該回答。

3. Alt+W 不再使用 viewport-only visible segment 作為主要來源。

4. Alt+W 仍保留手動選取最高優先。
```

---

## v1.25 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: make Alt+W copy latest full answer" -m "- Redefine Alt+W and Alt+Shift+W to copy the latest assistant answer as a full single answer.
- Keep manual selection as the highest priority for Alt+W.
- Add latest assistant answer detection and primary content extraction.
- Avoid copying full sessions or viewport-only partial snippets for Alt+W.
- Keep Alt+N as the full-session Word / OneNote rich export shortcut."
```

---

## v1.26：修正新版 ChatGPT 沒有穩定 assistant marker 時 Alt+W 找不到最新回答

v1.26 修正 `Alt+W` 出現：

```text
Alt+W 沒有找到最新 AI 回答
```

的問題。

### 問題原因

部分 ChatGPT / Project / GPT 頁面沒有穩定的：

```text
[data-message-author-role="assistant"]
.markdown
.prose
```

或這些標記不在目前可讀內容的外層，導致 v1.25 找不到最新 assistant answer。

### v1.26 修正

```text
1. Alt+W 仍以「最新一則 AI 回答整段」為目標。
2. 優先使用 assistant marker / markdown / prose。
3. 若標準偵測失敗，改用 readable-block fallback：
   - 從 main 內找可見的 p / li / h1-h4 / blockquote / table / pre
   - 排除 sidebar / composer / buttons / AI Prompt Bridge panel
   - 從靠近輸入框的最新可讀內容往上合併
   - 避免抓整個 session
4. 手動框選仍是最高優先。
```

### 最新定義

```text
Alt+W：最新 AI 回答整段 → Word / OneNote
Alt+Shift+W：同 Alt+W
Alt+N：完整 session → Word / OneNote
Alt+S：完整 session → 原始純文字
```

---

## v1.26 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: add readable fallback for Alt+W latest answer" -m "- Keep Alt+W and Alt+Shift+W as latest full assistant answer copy.
- Add readable-block fallback for ChatGPT layouts without stable assistant markers.
- Build latest answer content from visible readable blocks near the composer when standard selectors fail.
- Exclude sidebar, composer, buttons, and bridge UI from fallback extraction.
- Keep Alt+N as the full-session Word / OneNote rich export shortcut."
```

---

## v1.27：Office Export Clean Format 版

v1.27 針對 Word / OneNote 富文本輸出做收斂修正。

### 修正問題

```text
1. Alt+N 複製整個 session 到 OneNote / Word 時，格式不能跑掉。
2. Alt+N 不應再輸出 AI Session Export / Source / Captured At / URL / Messages 這些 metadata。
3. Alt+N / Alt+W 不應帶入「純文字」、「啟用自動換行」、「ChatGPT 說」、「Visible AI Answer」等無用贅字。
4. Alt+N 不應變成一整串沒有段落的文字。
5. Alt+W 仍維持複製最新一則 AI 回答整段內容。
```

### v1.27 行為定義

```text
Alt+W：
- 有手動選取：複製手動選取內容。
- 沒有手動選取：複製最新一則 AI 回答整段內容。
- 輸出 Word / OneNote 富文本。
- 套用同一套 Office 清理邏輯。

Alt+Shift+W：
- 同 Alt+W。

Alt+N：
- 完整 session → Word / OneNote 富文本。
- 保留段落、標題、清單、引用結構。
- 移除 metadata 與 UI 贅字。

Alt+S：
- 完整 session → 原始純文字。
```

### 已清理的常見贅字

```text
Visible AI Answer
AI Answer
ChatGPT 說
純文字
啟用自動換行
複製
編輯
分享
更多
資料來源
ChatGPT 可能會出錯。請查證重要資訊。
```

---

## v1.27 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: clean Word and OneNote rich exports" -m "- Clean Alt+N full-session rich export for Word and OneNote.
- Remove AI Session Export metadata headers from Alt+N output.
- Preserve paragraphs, headings, lists, and blockquotes in Office rich text.
- Filter noisy UI labels such as 純文字, 啟用自動換行, ChatGPT 說, and Visible AI Answer.
- Apply the same Office cleanup to Alt+W latest-answer rich copy.
- Keep Alt+S raw full-session export behavior unchanged."
```

---

## v1.28：Alt+N 全 Session 可讀排版修正版

v1.28 針對 Alt+N 貼到 OneNote / Word 後排版混亂、只抓到一則、或整段擠成一大段的問題修正。

### 修正問題

```text
1. Alt+N 不應只抓到 1. message。
2. Alt+N 應盡量抓整個已載入 session。
3. Alt+N 貼到 OneNote / Word 應保持可讀段落，不應橫向爆版。
4. Alt+N 不應帶入：
   - 正在載入較早的訊息
   - 純文字
   - 啟用自動換行
   - ChatGPT 說
   - 你說
   - ChatGPT 可能會出錯
5. Alt+W / Alt+Shift+W 不改功能，仍是最新回答整段。
```

### v1.28 實作

```text
1. 新增 getFullSessionBlocks()：
   優先讀取 [data-message-author-role]，若不足則解析 main.innerText。

2. 新增 parseRoleBlocksFromText()：
   可解析 ChatGPT 頁面中「你說：」「ChatGPT 說：」混在一起的原始文字。

3. Alt+N 改成 role blocks → Office HTML：
   讓每則 user / assistant message 成為獨立 section。

4. OneNote / Word 外層容器固定：
   max-width: 980px
   font-size: 20pt
   line-height: 1.55
   white-space: normal
```

### 快捷鍵

```text
Alt+W：最新 AI 回答整段 → Word / OneNote
Alt+Shift+W：同 Alt+W
Alt+N：完整已載入 session → Word / OneNote
Alt+S：完整已載入 session → 原始純文字
```

---

## v1.28 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: improve Alt+N full-session Office export layout" -m "- Improve Alt+N full-session extraction with role-based DOM and text parsing.
- Parse ChatGPT raw transcript markers such as 你說 and ChatGPT 說 when DOM role nodes are unavailable.
- Keep each user and assistant message as a readable Office section.
- Remove loading text, code-block labels, auto-wrap labels, and ChatGPT footer noise from exports.
- Constrain Office HTML width and paragraph layout for better OneNote and Word readability.
- Keep Alt+W and Alt+Shift+W latest-answer behavior unchanged."
```

---

## v1.29：Alt+N 保留 ChatGPT 版面排版

v1.29 針對 Alt+N 貼到 OneNote / Word 後「不像 ChatGPT、字太大、橫向爆版、出現 1. User / 2. Assistant」的問題修正。

### 修正重點

```text
1. Alt+N 優先使用每則訊息的原始 DOM rich content。
2. 不再把整個 session 先轉成純文字再重建。
3. 不再輸出 1. User / 2. Assistant 這種人工大標題。
4. 保留 ChatGPT 原本的段落、粗體、清單、引用、表格與 code block 結構。
5. 加上 Office 安全樣式：
   - max-width: 980px
   - white-space: normal
   - word-break: break-word
   - overflow-wrap: anywhere
   避免貼到 OneNote 後橫向爆版。
6. Alt+W 維持原本正常邏輯，不改行為。
```

### 快捷鍵

```text
Alt+W：最新 AI 回答整段 → Word / OneNote
Alt+Shift+W：同 Alt+W
Alt+N：完整已載入 session → Word / OneNote，保留 ChatGPT-like 排版
Alt+S：完整已載入 session → 原始純文字
```

---

## v1.29 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve ChatGPT layout in Alt+N Office export" -m "- Make Alt+N full-session rich export preserve each message DOM instead of rebuilding oversized plain text.
- Remove artificial numbered User and Assistant headings from Alt+N rich output.
- Keep ChatGPT-like paragraphs, lists, blockquotes, tables, and code blocks when copying to OneNote or Word.
- Add Office-safe width, wrapping, and word-break styles to prevent horizontal overflow.
- Keep Alt+W and Alt+Shift+W latest-answer rich copy behavior unchanged."
```

---

## v1.30：Alt+N 強制 DOM Rich Export 修正版

v1.30 針對 Alt+N 貼到 OneNote / Word 仍然變成純文字、出現 User / Assistant、段落擠在一起的問題修正。

### 問題原因

部分 ChatGPT 頁面沒有穩定的 `[data-message-author-role]`，v1.29 會退回文字解析模式。
文字解析模式只能拿到 plain text，因此會失去 ChatGPT 原本的清單縮排、粗體、段落與引用排版。

### v1.30 修正

```text
1. Alt+N 不再只依賴 [data-message-author-role]。
2. 新增 DOM rich candidates：
   - article
   - [data-testid*="conversation-turn"]
   - [data-testid*="message"]
   - [class*="conversation-turn"]
3. 每則訊息優先複製其 markdown / prose / rich content root。
4. 只有完全抓不到 DOM 訊息時才退回 plain text。
5. 移除 text fallback 裡的人工 User / Assistant 標題。
6. Alt+W / Alt+Shift+W 不改行為。
```

### 驗收標準

```text
Alt+N 貼到 OneNote / Word：
- 不應出現 User / Assistant 人工標題
- 不應整篇變成一大段純文字
- 應保留 ChatGPT 的清單、粗體、段落、引用
- 不應橫向爆版
```

---

## v1.30 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: force DOM-rich Alt+N session export" -m "- Add DOM-rich message candidate extraction for ChatGPT layouts without stable role markers.
- Preserve markdown and prose content roots for Alt+N full-session Office export.
- Avoid plain-text User and Assistant fallback when rich DOM messages are available.
- Remove artificial fallback role labels from Alt+N output.
- Keep Alt+W and Alt+Shift+W latest-answer rich copy behavior unchanged."
```

---

## v1.31：Alt+N 改成「全 Session 版 Alt+W」

v1.31 針對 Alt+N 仍然把內容變成純文字、User 問題消失或混在同一段的問題做收斂修正。

### 核心定義

```text
Alt+W：複製最新一則 AI 回答整段 rich DOM。
Alt+N：複製目前已載入 session 內每一則 user / assistant 訊息的 rich DOM。
```

也就是：Alt+N 是「全 session 版 Alt+W」，不是再把整頁文字 parse 成純文字。

### v1.31 修正重點

```text
1. Alt+N 優先收集所有已載入的 [data-message-author-role] 訊息。
2. 每一則 user / assistant 都用 Alt+W 類似方式 clone rich DOM。
3. User 問題會以 ChatGPT-like 右側淺藍 bubble 保留，不再消失。
4. Assistant 回答保留原本段落、粗體、清單、表格、引用與 code block。
5. 只有完全抓不到 rich DOM 時才退回文字 fallback。
6. Alt+W / Alt+Shift+W 不改行為。
```

### 驗收標準

```text
Alt+N 貼到 OneNote / Word：
- 需要看到 user 問句
- 需要看到 assistant 回答
- 不應出現人工 User / Assistant 大標題
- 不應全部變成一大段純文字
- 排版要接近 ChatGPT 畫面
```

---

## v1.31 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: make Alt+N a full-session rich copy" -m "- Treat Alt+N as the full-session version of Alt+W.
- Clone each loaded user and assistant message as rich DOM instead of parsing the whole page as plain text.
- Preserve user prompts as ChatGPT-like right-side bubbles in Word and OneNote exports.
- Preserve assistant paragraphs, bold text, lists, tables, blockquotes, and code blocks.
- Keep Alt+W and Alt+Shift+W latest-answer rich copy behavior unchanged."
```

---

## v1.32：Alt+N 固定輸出 User + ChatGPT 對話版

v1.32 針對 Alt+N 仍然變成一大段、User 問句不見、或 assistant 排版消失的問題做收斂修正。

### 這版的固定規則

```text
Alt+N = 全 session 版 Alt+W
但不再 clone broad conversation container。
```

### 修正重點

```text
1. Alt+N 優先讀官方 [data-message-author-role]：
   - user 保留成 ChatGPT-like 淺藍 bubble
   - assistant 保留 rich DOM 排版

2. 如果官方 role DOM 不存在：
   - 改解析目前 main.innerText
   - 用「你說：」「ChatGPT 說：」切成 user / assistant
   - 保留換行、標題、清單、縮排，不再全部 normalize 成一段

3. 禁止再 clone broad conversation container：
   - 這是之前變成一大坨純文字的原因。

4. Alt+W / Alt+Shift+W 不改。
```

### 驗收標準

```text
Alt+N 貼到 OneNote / Word：
- 必須看到 user 問句，例如：
  「蛋白質 要吃什麼 像蜂蜜這樣 便宜 方便又健康」
- 接著看到 ChatGPT 回答。
- Assistant 的清單、粗體、段落盡量接近 ChatGPT 畫面。
- 不應只剩一大段文字。
```

---

## v1.32 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: export Alt+N as user assistant chat blocks" -m "- Make Alt+N export loaded sessions as user and assistant chat blocks.
- Prefer official data-message-author-role DOM for accurate user prompts and assistant rich layout.
- Preserve multiline text structure when falling back to raw transcript parsing.
- Stop cloning broad conversation containers that caused one giant plain-text block.
- Keep Alt+W and Alt+Shift+W latest-answer rich copy behavior unchanged."
```

---

## v1.33：Alt+N 修正缺失 content root 與 bubble 樣式被清掉

v1.33 針對 v1.32 仍然排版混亂的問題修正。

### 根因

```text
1. v1.32 呼叫 getMessageContentRoot()，但該 helper 沒有穩定定義在最終檔案裡，會導致 Alt+N 走錯 fallback。
2. Alt+N 建好 user bubble 後，又對整個 transcript 做 cleanOfficeExportElement()，會把 bubble / message 樣式洗掉。
3. user prompt 不應 clone broad wrapper，應直接用乾淨文字建立右側 bubble。
```

### v1.33 修正

```text
1. 新增穩定 getMessageContentRoot()。
2. Alt+N 每則 assistant 優先抓 markdown/prose rich root。
3. Alt+N user prompt 改用乾淨文字建立 ChatGPT-like bubble。
4. 移除 transcript-level cleanOfficeExportElement()，避免 user bubble 樣式被清掉。
5. Alt+W / Alt+Shift+W 不改。
```

### 驗收

```text
Alt+N 貼到 OneNote / Word 應看到：
- user 問句在淺藍 bubble
- assistant 回答保留清單 / 粗體 / 段落
- 不應是一整坨純文字
```

---

## v1.33 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve Alt+N chat layout and user prompts" -m "- Add stable getMessageContentRoot helper for Alt+N session export.
- Build user prompts as clean ChatGPT-like bubbles instead of cloning broad wrappers.
- Preserve assistant markdown and prose roots for rich Office output.
- Avoid transcript-level cleanup that stripped bubble and message layout styles.
- Keep Alt+W and Alt+Shift+W latest-answer behavior unchanged."
```

---

## v1.34：Alt+N Structured DOM 排版修正版

v1.34 針對 Alt+N 貼到 OneNote / Word 後仍然像純文字一大段的問題修正。

### 核心原則

```text
Alt+W：複製最新 assistant rich DOM。
Alt+N：對每一則已載入 user / assistant 訊息做同樣的 rich DOM 複製。
```

### v1.34 修正

```text
1. 如果 [data-message-author-role] 可用：
   使用官方 user / assistant DOM。

2. 如果官方 role DOM 不可用：
   不再直接 parse main.innerText。
   改抓 main 裡的 structured DOM blocks：
   - p
   - ol / ul
   - blockquote
   - table
   - pre
   - h1~h4

3. 依照位置與 user bubble 特徵分成 user / assistant。
4. 保留 assistant 的清單、粗體、段落、引用、表格、code block。
5. raw text parser 只作最後 fallback。
6. Alt+W / Alt+Shift+W 不改。
```

### 驗收標準

```text
Alt+N 貼到 OneNote / Word：
- user 問句要保留
- assistant 清單要保留縮排
- 不應全部變成一大段文字
- 排版要接近 Alt+W 的輸出
```

---

## v1.34 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve structured DOM layout in Alt+N" -m "- Add structured DOM fallback for Alt+N full-session Office export.
- Preserve paragraph, list, blockquote, table, and code block nodes when role DOM is unavailable.
- Infer user bubbles and assistant blocks from layout instead of flattening main.innerText.
- Keep raw text parsing only as the last fallback.
- Keep Alt+W and Alt+Shift+W latest-answer behavior unchanged."
```

---

## v1.35：Alt+W 不再只複製 code block / 小片段

v1.35 修正 `Alt+W` 只複製到 28 個字的問題。

### 問題原因

新版 ChatGPT 頁面中，最新版回答的最下方可能是 code block、短段落或 list item。舊邏輯會把這個最下方小節點當成「最新回答」，所以只複製到很短的片段。

### 修正

```text
1. Alt+W selector 如果命中 pre / code / p / li / markdown fragment，
   會先往上找到完整 assistant turn。

2. 再從 assistant turn 裡選主要 markdown / prose content root。

3. 若候選內容太短，會再次往上找完整回答容器。

4. Alt+N 不改核心邏輯。
```

---

## v1.35 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: expand Alt+W from fragment to full answer" -m "- Make Alt+W climb from code blocks, paragraphs, and markdown fragments to the full assistant turn.
- Select the main markdown or prose root from the latest assistant answer.
- Add a safety fallback to avoid copying tiny answer fragments.
- Keep Alt+N full-session structured DOM export behavior unchanged."
```

---

## v1.36：Alt+W 改用 Alt+N 的 structured DOM 分組

v1.36 修正 v1.35 仍然只複製最新回答尾端小片段的問題。

### 問題原因

只往上找 assistant turn 還不夠。某些 ChatGPT 專案頁面中，最新回答是由多個段落 / code block / p / ul / ol 分散組成，單一 markdown root 不一定包住全部內容。

### 修正

```text
1. ChatGPT 的 Alt+W 先呼叫 Alt+N 已有的 collectStructuredDomTranscriptBlocks()。
2. 從 structured blocks 裡取最後一個 assistant block。
3. 直接複製該 assistant block 的 DOM 結構。
4. 不再用最底部 pre / code / p 當最新回答。
5. Alt+N 不改核心邏輯。
```

### 驗收

```text
Alt+W：
- 應複製最新一則完整 assistant 回答。
- 不應只複製 28 / 118 字。
- code block 前後的說明文字都應保留。
```

---

## v1.36 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: use structured assistant block for Alt+W" -m "- Make ChatGPT Alt+W reuse the structured DOM grouping used by Alt+N.
- Copy the latest assistant block instead of the lowest visible code block or paragraph.
- Preserve code block context and surrounding explanation text.
- Keep Alt+N structured DOM full-session behavior unchanged."
```

---

## v1.37：Alt+W 合併最新回答的所有 assistant structured blocks

v1.37 修正 `Alt+W` 仍然只複製最新回答尾端 118 字的問題。

### 根因

v1.36 雖然改用 structured DOM，但仍然只取「最後一個 assistant block」。
如果一則 ChatGPT 回答內有：

```text
段落
code block
段落
code block
最後補充段落
```

它可能被切成多個 structured blocks，導致 Alt+W 只複製最後補充段落。

### 修正

```text
1. Alt+W 不再只取最後一個 assistant block。
2. Alt+W 會找最新 user 問句之後的所有 assistant blocks。
3. 若 user bubble 偵測失敗，則合併尾端連續 assistant blocks。
4. collectStructuredDomTranscriptBlocks 不再用 vertical gap 切 assistant 回答。
5. Alt+N 保持 structured DOM 行為。
```

### 驗收

```text
Alt+W：
- 應複製最新 ChatGPT 回答整段。
- code block 前後說明都要保留。
- 不應只複製 118 字或最後一小段。
```

---

## v1.37 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: merge latest assistant blocks for Alt+W" -m "- Make Alt+W copy all assistant structured blocks after the latest user prompt.
- Merge trailing assistant blocks when user bubble detection is unavailable.
- Stop splitting assistant answers by vertical gap in structured DOM extraction.
- Preserve code block context and surrounding explanation text.
- Keep Alt+N structured DOM export behavior unchanged."
```

---

## v1.38：Alt+W 只複製最新 assistant 回答，不再混入前面 session

v1.38 修正 v1.37 把多個舊 assistant blocks 合併進 Alt+W 的問題。

### 正確定義

```text
Alt+W：只複製最新一則 assistant 回答。
Alt+N：複製完整已載入 session。
```

### 問題原因

v1.37 為了避免只複製最後 118 字，改成「合併最新 user 之後的 assistant blocks」。
但在某些 ChatGPT 專案頁面，user bubble 偵測失敗時，會錯把前面多個 assistant blocks 一起合併，導致 Alt+W 變得像 Alt+N。

### v1.38 修正

```text
1. Alt+W 優先使用官方 [data-message-author-role="assistant"] 的最後一則。
2. 若官方 role 不存在，才使用最新 user bubble 的下緣作為邊界。
3. 只抓該 user bubble 之後的 assistant 結構化 DOM。
4. 如果連 user bubble 都抓不到，最後 fallback 只取最新一個 assistant block。
5. Alt+N 不改，仍然是完整 session。
```

### 驗收

```text
Alt+W：
- 只複製最新 ChatGPT 回答。
- 不應包含上一輪回答。
- 不應變成完整 session。
- 不應只剩最後 118 字。

Alt+N：
- 才是完整 session。
```

---

## v1.38 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: keep Alt+W limited to latest answer" -m "- Keep Alt+W scoped to the latest assistant answer only.
- Prefer the latest official assistant role node when available.
- Use latest user bubble boundary only as a fallback for structured DOM extraction.
- Avoid merging old trailing assistant blocks into Alt+W output.
- Keep Alt+N as the full-session export behavior."
```

---

## v1.39：Alt+W 固定用「最新 user 後方回答」作為主路徑

v1.39 修正 v1.38 又退回只複製最後一小段的問題。

### 根因

v1.38 雖然加入 user boundary fallback，但實際執行順序仍然優先使用官方 assistant role。
在部分 ChatGPT Project 頁面，官方 assistant role 的 content root 會解析成最後一個 paragraph，導致 Alt+W 又只複製 121 字。

### v1.39 修正

```text
1. Alt+W 主路徑改成：
   最新 user bubble 下緣
   ↓
   抓它後方的 p / ol / ul / blockquote / table / pre / h1~h4
   ↓
   組成最新 assistant 回答

2. 官方 assistant role 只當 fallback。
3. fallback 時 clone 整個 assistant turn，不再猜內層 content root。
4. 若有下一個 user bubble，Alt+W 會在下一個 user bubble 前停止。
5. Alt+N 不改。
```

### 定義

```text
Alt+W：最新 user 問句之後的最新 assistant 回答。
Alt+N：完整 session。
```

---

## v1.39 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: make Alt+W use latest user boundary first" -m "- Make Alt+W use the latest user bubble boundary as the primary extraction path.
- Extract structured assistant content after the latest user prompt.
- Stop extraction before the next user bubble when present.
- Use official assistant role nodes only as fallback and clone the whole turn.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.40：Alt+W Strict Range Extractor

v1.40 修正 Alt+W 一直退回只複製最後 121 字的問題。

### 核心修正

```text
Alt+W 不再優先使用 official assistant role。
Alt+W 主路徑固定為 strict range：

最新 user prompt bubble 底部
↓
下一個 user bubble 或 composer 之前
↓
收集中間的 p / ol / ul / blockquote / table / pre / h1~h4
↓
組成最新 assistant 回答
```

### 為什麼這版不同

前幾版一直在 assistant role / markdown root / block 合併之間切換，容易遇到 ChatGPT Project DOM 變形後只抓到最後一段。

v1.40 改成直接用「最新 user 問句」當錨點，抓它後面的回答區間，所以不應再只抓到最後 121 字，也不應抓成完整 session。

### 定義

```text
Alt+W：最新 user 問句後方的 assistant 回答。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.40 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: use strict range extraction for Alt+W" -m "- Make Alt+W extract the range between the latest user prompt and the next user prompt or composer.
- Collect structured answer nodes including paragraphs, lists, blockquotes, tables, and code blocks.
- Avoid relying on official assistant role nodes as the primary path.
- Keep official assistant and structured block extraction as fallbacks only.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.41：Alt+W Toolbar Anchor Extractor

v1.41 修正 ChatGPT Project 頁面中 Alt+W 一直只複製最後 91/121 字的問題。

### 核心改法

```text
Alt+W 主路徑改成：

最新 assistant 回答底下那排 toolbar icon
(copy / share / read aloud / regenerate / thumbs / more)
作為底部錨點

然後往上找最新 user bubble 作為頂部錨點

只複製兩者中間的 p / ol / ul / blockquote / table / pre / h1~h4。
```

這代表 Alt+W 不再猜：

```text
最後一個 assistant role
最後一個 markdown root
最後一個 paragraph
```

而是直接用 ChatGPT 畫面結構：
**最新 user 問句 → 最新回答 toolbar** 之間的內容。

### 定義

```text
Alt+W：最新回答，不是完整 session。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.41 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: use assistant toolbar anchor for Alt+W" -m "- Make Alt+W use the latest assistant toolbar as the bottom anchor.
- Use the latest user bubble before that toolbar as the top anchor.
- Copy only structured answer DOM between those two anchors.
- Avoid guessing assistant role or markdown roots as the primary path.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.42：Alt+W Clone Latest Answer Container

v1.42 修正 Alt+W 只抓到頭尾句、或只抓最後 91/121 字的問題。

### 核心定義

```text
Alt+W：複製最新 assistant 回答整段。
Alt+N：複製完整 session。
Alt+S：複製完整 session 原始純文字。
```

### v1.42 修正方式

```text
1. 找最新 assistant 回答底下的 toolbar。
2. 從 toolbar 往上找「真正包含整個回答的容器」。
3. clone 該容器。
4. 移除 toolbar / button / svg / composer 雜訊。
5. 保留 paragraph、list、blockquote、table、code block。
6. 只有 container clone 失敗時，才退回 v1.41 range extractor。
```

這版不再只用 p/ol/ul 節點拼接，也不再只取最後 paragraph。

---

## v1.42 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: clone latest answer container for Alt+W" -m "- Make Alt+W clone the latest assistant answer container anchored by its toolbar.
- Preserve the whole latest answer instead of only first or last paragraphs.
- Remove toolbar buttons, icons, and composer noise from the cloned answer.
- Keep structured range extraction as fallback only.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.43：修正 Alt+W code block / 純文字區塊貼到 OneNote 變成一行

v1.43 修正最新回答整段已抓對，但貼到 OneNote / Word 後，ChatGPT 的「純文字 / code block」區塊被壓成同一行的問題。

### 問題原因

部分 ChatGPT Project 頁面的「純文字」灰框不是標準 `<pre><code>`，而是由多個 `div/span` 加 CSS 顯示成 code block。
複製到 OneNote 時，CSS 顯示換行會遺失，所以變成：

```text
Contributor A 已訂閱 Creator X ↓ Contributor A ...
```

### v1.43 修正

```text
1. cleanRichClone() 時先偵測 ChatGPT rendered code block。
2. 將「純文字 / plaintext / code-like 灰框」轉成真正的 <pre><code>。
3. 保留 code block 內的換行、箭頭、縮排。
4. OneNote / Word 匯出時，pre/code 強制 white-space: pre-wrap。
5. 不影響 Alt+N / Alt+S / Cursor / Review 功能。
```

---

## v1.43 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve code block formatting in Alt+W exports" -m "- Convert ChatGPT rendered plaintext/code blocks into real pre/code blocks before cleanup.
- Preserve line breaks, arrows, and indentation when pasting to OneNote or Word.
- Prevent OneNote body styling from flattening code block spans.
- Keep Alt+W latest-answer container clone behavior unchanged.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.44：Alt+W 最新回答 Range Clone + code block 換行修正

v1.44 修正兩個問題：

```text
1. 第一次 Alt+W 可能抓到過多舊對話。
2. 第二次 Alt+W 範圍正確，但 code block / 純文字灰框貼到 OneNote 後變成一行。
```

### v1.44 修正方式

```text
1. Alt+W 主路徑改成真正 DOM Range clone：
   最新 user prompt / 前一個 assistant toolbar
   ↓
   最新 assistant toolbar

2. 不再優先 clone 大 container，避免抓到整個 session。

3. 在 cleanup 前先把 ChatGPT rendered code block 轉成真正 <pre><code>。

4. 若 code block 被扁平成一行，會把 ↓ / → 重新拆成換行。

5. Alt+N / Alt+S / Cursor / Review 功能不改。
```

---

## v1.44 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: stabilize Alt+W range copy and code formatting" -m "- Make Alt+W clone a DOM range from the latest user prompt or previous toolbar to the latest assistant toolbar.
- Avoid cloning oversized answer containers that can include older session content.
- Convert rendered ChatGPT plaintext/code blocks into real pre/code blocks before cleanup.
- Preserve arrow-based line breaks in copied code blocks for OneNote and Word.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.45：修正 Alt+W F5 後抓到舊 session + code block 換行仍被壓扁

v1.45 修正兩個 v1.44 仍存在的問題：

```text
1. F5 後第一次 Alt+W 可能抓到 7782 字，混入舊 session。
2. 範圍正確後，ChatGPT 的「純文字 / code block」灰框貼到 OneNote 仍被壓成一行。
```

### 根因

```text
1. F5 後 ChatGPT Project 頁面的 user bubble 可能還沒完全穩定。
   v1.44 會退回用「前一個 assistant toolbar」當起點，
   這可能把前面舊回答一起 clone 進來。

2. ChatGPT 的灰色「純文字」區塊常不是標準 <pre><code>，
   而是 div/span + CSS 偽裝成 code block。
   Detached clone 上 innerText / CSS 換行不穩，貼到 OneNote 會被壓成一行。
```

### v1.45 修正

```text
1. Alt+W range clone 必須找到最新 user bubble。
   找不到時不再用前一個 assistant toolbar 當 fallback 起點，避免抓到舊 session。

2. Alt+W 加上 12000 字 guardrail。
   超過就視為可能抓到 full session，拒絕該路徑。

3. code block 轉換時不再依賴 isConnected / CSS innerText。
   改用 DOM 子節點 walk，依 div / p / li / br / pre / code 重建換行。

4. 再把 fake code block 轉成真正 <pre><code>，
   保留 ↓ / → / 縮排 / 換行。
```

---

## v1.45 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: prevent Alt+W session leakage and preserve code lines" -m "- Require the latest user bubble for Alt+W range cloning instead of falling back to the previous toolbar.
- Add a smaller guardrail to reject oversized Alt+W ranges that look like full-session captures.
- Rebuild rendered code block text from DOM child nodes instead of relying on detached innerText.
- Convert fake ChatGPT plaintext blocks into real pre/code blocks while preserving arrows and line breaks.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.46：Alt+W 移除 user prompt 與 ChatGPT UI 贅字

v1.46 修正 Alt+W 已能抓到最新回答，但匯出內容仍混入不需要文字的問題。

### 修正問題

```text
1. Alt+W 內容開頭可能混入最新 user prompt：
   coomer 是怎讀取非訂閱內容

2. Alt+W 可能混入 ChatGPT UI 贅字：
   檢視版本
   新增至專案來源
   回應
   回應欠佳
   另外
   ChatGPT 可能會出錯。請查證重要資訊。
```

### v1.46 修正

```text
1. 新增 removeLeadingUserPromptFromAltW()
   Alt+W 匯出前移除開頭的 user bubble / prompt label。

2. 新增 removeExportNoiseNodes()
   清除 ChatGPT UI chrome / feedback / project-source buttons。

3. code block 文字 normalizer 也同步排除 UI label。

4. Alt+N / Alt+S / Cursor / Review 不改。
```

### 定義

```text
Alt+W：最新 assistant 回答整段，且不包含 user prompt / UI 贅字。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.46 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: remove UI noise from Alt+W exports" -m "- Remove accidental leading user prompt text from Alt+W latest-answer exports.
- Strip ChatGPT UI noise such as project-source, response, bad-response, version, and footer labels.
- Apply noise cleanup before Office rich-text formatting.
- Keep code block line preservation from v1.45.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.47：Alt+W 改用目前畫面最新可見 assistant toolbar

v1.47 修正 v1.46 仍可能抓到舊 session 的問題。

### 問題

F5 或 ChatGPT Project 頁面重排後，DOM 裡可能同時存在舊對話、隱藏節點、virtualized content。
前幾版用 DOM 順序找 latest toolbar，可能選到不是目前畫面上正在看的回答，導致 Alt+W 貼出舊內容，例如：

```text
今天 上午1:53
下一版我已經先做成 v5.2 Stable UI...
```

### v1.47 修正

```text
1. Alt+W 主路徑改成只找「目前 viewport 可見」的 assistant toolbar。
2. 選目前畫面中最靠近 composer 的可見 toolbar。
3. 再找該 toolbar 上方最近的可見 user bubble。
4. 只 clone 兩者中間的 DOM Range。
5. 若內容仍含舊 session 特徵，直接拒絕該路徑。
6. Alt+N / Alt+S / Cursor / Review 不改。
```

### 定義

```text
Alt+W：目前畫面最新可見 assistant 回答整段。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.47 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: anchor Alt+W to visible latest answer" -m "- Make Alt+W choose the latest visible assistant toolbar in the current viewport.
- Use the nearest visible user bubble above that toolbar as the range start.
- Clone only the visible latest answer range to avoid hidden or old session content after refresh.
- Reject ranges that still contain known stale-session markers.
- Keep Alt+N full-session behavior unchanged."
```

---

## v1.53：回到 v1.47 基準，只做 Alt+W 防呆修正

v1.53 是 rollback-safe 版本。
它不沿用 v1.51 / v1.52 的「visible user prompt → composer」路徑，因為該路徑會把 composer 草稿或舊 session 誤當成最新回答，導致 Alt+W 複製 6987 字。

### 修正原則

```text
1. 以 v1.47 為基準。
2. 移除 v1.51 / v1.52 的 first-load user-to-composer path。
3. 不改 Alt+N。
4. 不改 Alt+S。
5. 不改 Alt+V / Cursor / Review / Panel / Project Context。
6. Alt+W 若偵測到舊 session / composer 草稿，直接停止複製，不覆蓋剪貼簿。
```

### v1.53 修正

```text
1. 停用 Alt+W 的 broad container clone fallback。
   這個 fallback 在 ChatGPT Project 頁面可能抓到整個 session。

2. 新增 isBadAltWExportText()：
   若 Alt+W 候選內容含以下舊 session / composer 草稿標記，直接停止：
   - 下一版我已經先做成 v5.2 Stable UI
   - 下一版 2.coomer.su 無法使用
   - 2.coomer.su 無法使用
   - 處理時間為 11s
   - 今天 上午1:53
   - 新增至專案來源
   - 回應欠佳

3. Alt+W 超過 12000 字也停止，避免誤複製 full session。
```

### 定義

```text
Alt+W：最新 assistant 回答整段。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.53 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: rollback Alt+W to v1.47 baseline with stale-session guard" -m "- Base Alt+W behavior on v1.47 instead of the broken v1.51/v1.52 user-to-composer path.
- Disable broad container clone fallback that can capture full sessions after refresh.
- Add stale-session and composer-draft guardrails before writing to clipboard.
- Prevent Alt+W from overwriting the clipboard when candidate text looks like an old session.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.54：恢復 v1.47 的完整回答 fallback，但加嚴格防呆

v1.53 過度保守，停用了 toolbar container fallback，導致 Alt+W 又退回只抓目前可見片段，變成約 465 字。

### v1.54 修正

```text
1. 保留 v1.47 / v1.53 主流程。
2. 恢復 v1.47 的 toolbar container fallback。
3. 但改成 guarded fallback：
   - 含 composer / input / textarea / contenteditable：拒絕
   - 含 user role：拒絕
   - 含多個 assistant toolbar：拒絕
   - 含舊 session / composer draft 標記：拒絕
   - 超過 12000 字：拒絕
4. 目標是恢復正確的 13xx 字完整最新回答，且保留 code block / 純文字灰框排版。
5. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant 回答整段，正常應包含 code block / 純文字灰框。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.54 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: restore guarded Alt+W full-answer fallback" -m "- Restore the v1.47-style toolbar container fallback for Alt+W.
- Guard the fallback against composer drafts, user turns, multiple toolbars, stale sessions, and full-session captures.
- Fix the 465-character partial answer regression from v1.53.
- Preserve code block and plaintext block formatting for OneNote and Word.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.55：修正 Alt+W 又退回 465 字片段

v1.55 以 v1.54 為基準，只修 Alt+W 的執行順序。

### 問題

v1.54 已恢復 guarded toolbar container fallback，但順序仍是：

```text
range clone
↓
guarded full container
```

所以 range clone 先成功時，就會直接回傳目前畫面可見片段，造成：

```text
Alt+W = 465 字
```

而不會進到後面的 guarded full container。

### v1.55 修正

```text
1. Alt+W 第一順位改成 guarded full-answer container。
2. guarded container 會保留完整回答與 code/plaintext block，目標恢復正確 13xx 字。
3. range clone 只當 fallback。
4. 若候選內容符合已知 465 字片段特徵，直接拒絕。
5. 若候選內容符合 6xxx 舊 session / composer 草稿特徵，直接拒絕。
6. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant 回答整段，正常應包含 code block / 純文字灰框。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.55 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: prioritize guarded full answer for Alt+W" -m "- Make Alt+W try the guarded full-answer container before range-clone fallback.
- Prevent the 465-character partial fragment from being accepted as a valid latest answer.
- Keep stale-session and composer-draft guardrails to avoid 6xxx full-session captures.
- Preserve code/plaintext block formatting for OneNote and Word.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.56：依 DOM log 鎖定正確 MarkdownRoot 回答節點

v1.56 是根據實際 DevTools DOM debug log 修正，不再猜 toolbar / range。

### DOM log 結論

實際頁面裡同時存在三種候選：

```text
1. 6xxx 字：外層 transcript / workspace container，會抓到整個 session。
2. 465 字：目前畫面底部可見片段，會漏掉中間 code block。
3. 1257 / 13xx 字：正確的單一 assistant MarkdownRoot 回答節點。
```

正確節點特徵：

```text
class 包含 MarkdownRoot
visible = true
chars 約 1257
preview 從「Coomer 能讓...」開始
內部包含 p / code / pre / list 等回答內容
不含 user role / composer / toolbar
```

### v1.56 修正

```text
1. Alt+W 第一順位改成搜尋 visible MarkdownRoot / markdown / prose answer root。
2. 只接受部分可見的單一 assistant 回答 root。
3. 排除：
   - user role
   - composer / input / textarea / contenteditable
   - assistant toolbar
   - full transcript container
   - 舊 session / composer draft marker
   - 465 字片段
   - 6xxx session
4. 保留 code block / plaintext block / list / paragraph 格式。
5. Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context 不改。
```

### 定義

```text
Alt+W：複製目前最新 assistant MarkdownRoot 回答整段，正常應是約 13xx 字且排版正確。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.56 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: select visible MarkdownRoot for Alt+W" -m "- Add a DOM-log based Alt+W extractor that prioritizes the visible MarkdownRoot assistant answer.
- Avoid full transcript containers that produce 6xxx-character copies.
- Avoid visible range fragments that produce 465-character partial copies.
- Preserve code/plaintext block, list, and paragraph formatting for OneNote and Word.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.57：修正 Alt+W v1.56 貼到 OneNote / Word 字體變小

v1.56 已經正確鎖定 visible MarkdownRoot，能避免 465 字片段與 6xxx session 問題。
但 MarkdownRoot 內部保留了 ChatGPT 的 `CodeContent` / `text-size-code` / `MarkdownRoot` 樣式，貼到 OneNote / Word 時會把部分內容變成小字。

### v1.57 修正

```text
1. Alt+W 的 MarkdownRoot export 會強制套用 Office-friendly inline style。
2. 一般文字固定 20pt。
3. code / pre 也固定 20pt，但保留 monospace 與灰底區塊。
4. 標題保留較大字體：
   - H1: 24pt
   - H2/H3/H4: 22pt
5. 保留 paragraph / list / code block 排版。
6. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段，貼到 OneNote / Word 時內文 20pt。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.57 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: normalize Alt+W MarkdownRoot font size for Office" -m "- Keep the v1.56 visible MarkdownRoot extractor.
- Force Office-friendly inline font styles for MarkdownRoot Alt+W exports.
- Keep normal text and code/pre blocks at 20pt when pasted into OneNote or Word.
- Preserve monospace code blocks, gray code backgrounds, lists, paragraphs, and headings.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.58：修正 Alt+W code / 純文字區塊仍貼成小字

v1.57 已修正 MarkdownRoot 抓取正確，但舊的 Office export 樣式仍殘留 `pre/code = 16pt` 的規則。
因此 OneNote / Word 貼上後，灰底 code / 純文字區塊仍會變小。

### v1.58 修正

```text
1. 移除 Alt+W Office export 裡所有 16pt。
2. pre / code / pre* / code* 全部強制 20pt。
3. normalizeRichHtml 的 font-size 改成 20pt !important。
4. MarkdownRoot export 最後再跑一層 universal 20pt inline pass。
5. 保留 monospace、灰底、邊框、換行。
6. 不改 Alt+W 抓取邏輯。
7. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段；一般文字與 code/plaintext block 都是 20pt。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.58 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: force Alt+W code blocks to 20pt" -m "- Keep the v1.56/v1.57 visible MarkdownRoot extractor unchanged.
- Remove remaining 16pt styling from pre and code Office exports.
- Force pre, code, and their descendants to 20pt for OneNote and Word.
- Add a final MarkdownRoot 20pt inline-style pass before clipboard export.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.59：修正 Alt+W 貼到 OneNote / Word 全文像被反白

v1.58 修正了 20pt，但 MarkdownRoot / CodeContent 的背景樣式仍可能被 OneNote / Word 帶入，造成一般段落貼上後像整段被灰色反白。

### v1.59 修正

```text
1. 不改 Alt+W 抓取邏輯。
2. 一般 paragraph / span / div / list 背景強制 transparent。
3. inline code 背景改 transparent，避免整段看起來反白。
4. 只有真正的 pre code block 保留灰底、邊框、monospace。
5. 全部文字仍維持 20pt。
6. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段；格式接近 ChatGPT，正常段落不反白，code block 保留灰底。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.59 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: remove Alt+W gray highlight leakage" -m "- Keep the v1.56 visible MarkdownRoot extractor unchanged.
- Keep Alt+W text and code blocks at 20pt.
- Remove inherited gray backgrounds from normal paragraphs, spans, divs, and inline code.
- Preserve gray background only for real pre/code blocks.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.60：修正 Alt+W code block 內部 span 背景造成整段反白

v1.59 已移除一般段落背景，但 ChatGPT 的 code block 內部仍可能有 syntax-highlight span / CodeContent 背景。
OneNote / Word 會把這些 span 背景保留下來，造成貼上後看起來像每行、每段都被反白。

### v1.60 修正

```text
1. 不改 Alt+W 抓取邏輯。
2. 複製前把 pre/code block 重新建成乾淨結構：
   pre
   └── code 純文字
3. 移除 code block 內所有 syntax-highlight span 背景。
4. 只有 pre 外框保留單一灰底與邊框。
5. inline code 背景仍為 transparent。
6. 全部文字維持 20pt。
7. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段；正常段落不反白，code block 是單一灰底區塊。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.60 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: rebuild Alt+W code blocks for Office" -m "- Keep the v1.56 visible MarkdownRoot extractor unchanged.
- Rebuild pre/code blocks into clean plain code nodes before clipboard export.
- Remove syntax-highlight span backgrounds that caused gray highlight leakage in OneNote and Word.
- Preserve a single gray background only on the outer pre block.
- Keep all Alt+W exported text at 20pt and leave Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.61：重建 Alt+W Office HTML，徹底移除反白與 ChatGPT class

v1.60 只重建 pre/code，但 OneNote / Word 仍可能從 ChatGPT 的 MarkdownRoot、CodeContent、span、mark、class 或背景樣式繼承 highlight。
v1.61 改成在 Alt+W 複製前，為 Office 重新建立一份乾淨 HTML，不再直接貼原始 ChatGPT DOM。

### v1.61 修正

```text
1. 不改 Alt+W 抓取節點邏輯。
2. Alt+W MarkdownRoot 取得後，重新產生 Office-only HTML。
3. 移除所有 ChatGPT class / bgcolor / span / mark 背景。
4. 一般段落用乾淨 p/div/list，不保留 highlight。
5. code block 重新建成：
   pre
   └── code 純文字
6. 只有 pre 外層保留單一灰底與邊框。
7. 全部文字 20pt。
8. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段；貼到 OneNote / Word 時接近 ChatGPT 排版，但無整段反白。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.61 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: rebuild clean Office HTML for Alt+W" -m "- Keep the v1.56 visible MarkdownRoot extractor unchanged.
- Rebuild Alt+W MarkdownRoot content into a clean Office-only HTML tree.
- Remove ChatGPT classes, spans, marks, bgcolor, and inherited highlight backgrounds.
- Preserve paragraphs, lists, blockquotes, and single gray pre/code blocks at 20pt.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.63：基於 v1.61 修正 Alt+W 反白，不使用 v1.62 Safe Mode

v1.62 會把格式壓平成整段，所以不採用。
v1.63 回到 v1.61 的抓取與結構保留策略，只針對 OneNote / Word 的反白問題修正。

### v1.63 修正

```text
1. 基於 v1.61，不採用 v1.62 Safe Mode。
2. Alt+W 抓取邏輯不改，仍使用 visible MarkdownRoot。
3. 移除 ChatGPT span / mark / class / bgcolor，避免 Office 變成逐字反白。
4. code block 不再輸出 pre/code。
5. code block 改成 Office 友善的一欄表格：
   table
   └── tr
       └── td
6. 只有 td 保留單一灰底，不保留每行 / 每字背景。
7. 一般段落、粗體、清單、blockquote、表格結構保留。
8. 全部文字維持 20pt。
9. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

### 定義

```text
Alt+W：最新 assistant MarkdownRoot 回答整段；保留段落與 code block 可讀性，不再逐字反白。
Alt+N：完整 session。
Alt+S：完整 session 原始純文字。
```

---

## v1.63 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve Alt+W layout while removing highlight leakage" -m "- Base the fix on v1.61 and do not use the v1.62 Safe Mode flattening path.
- Keep the visible MarkdownRoot Alt+W extractor unchanged.
- Rebuild code blocks as one-cell Office tables instead of pre/code nodes.
- Remove ChatGPT span, mark, class, bgcolor, and inherited backgrounds from normal text.
- Preserve paragraphs, lists, blockquotes, bold text, and readable code blocks at 20pt.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.67：基於 v1.63，code block 改成每行一列 table row

v1.64：一個 table cell 放全部 code，Word / OneNote 會壓成一段。
v1.65：每行 div，Office 仍可能壓成 inline。
v1.66：每行 p，Office 仍可能壓成 inline。

v1.67 回到 v1.63，保留反白修正，但 code block 改成「每一行一個 table row」。

### v1.67 修正

```text
1. 基於 v1.63。
2. 不採用 v1.64 one-cell table。
3. 不採用 v1.65 div line。
4. 不採用 v1.66 p line。
5. Alt+W 抓取邏輯不改，仍使用 visible MarkdownRoot。
6. code block 不輸出 pre/code。
7. code block 改成：
   table[data-codeblock]
   ├── tr 第 1 行 → td
   ├── tr 第 2 行 → td
   └── tr 第 N 行 → td
8. 每行空白轉成 NBSP，避免 Word / OneNote 壓縮縮排。
9. 用 table row 強制 Office 保留換行。
10. 保留 v1.63 的反白修正。
11. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

---

## v1.67 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: preserve Alt+W code block rows for Office" -m "- Base the fix on v1.63 and avoid the v1.64 one-cell table path.
- Avoid the v1.65 div-line and v1.66 p-line paths.
- Keep the visible MarkdownRoot Alt+W extractor unchanged.
- Render code blocks as Office-safe tables with one row per original line.
- Convert spaces inside code-block lines to NBSP so Word and OneNote preserve flowchart indentation.
- Preserve the v1.63 highlight-leakage fix and keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.71：基於 v1.67，只隱藏 Word / OneNote 的 code block 表格線

v1.67 的架構是正確的：每一行一個 table row，能保留 code block 的換行。
v1.70 則會把 code block 內容壓成一行，所以不採用。

v1.71 回到 v1.67，只加強 Office 專用隱藏格線設定。

### v1.71 修正

```text
1. 基於 v1.67。
2. 不採用 v1.70。
3. Alt+W 抓取邏輯不改。
4. code block 仍維持一行一列，保留換行。
5. 加上 border=0 / frame=void / rules=none。
6. 加上 border-color:transparent。
7. 加上 mso-border-alt:none。
8. 加上 mso-table-lspace/rspace:0pt。
9. 不改 Alt+N / Alt+S / Alt+V / Cursor / Review / Panel / Project Context。
```

---

## v1.71 Git Commit

```bash
git add README.md ai-prompt-bridge.user.js ai-prompt-bridge.user.txt
git commit -m "fix: hide Office grid lines in Alt+W code blocks" -m "- Base the fix on v1.67 because its one-row-per-line code block structure is correct.
- Avoid the v1.70 single-cell path because it collapses code block line breaks.
- Keep the visible MarkdownRoot Alt+W extractor unchanged.
- Add border=0, frame=void, rules=none, transparent border color, and mso-border-alt:none to code-block tables and cells.
- Preserve line breaks, arrows, indentation, and the v1.63 highlight-leakage fix.
- Keep Alt+N, Alt+S, Cursor, Review, Panel, and Project Context unchanged."
```

---

## v1.89.0：Alt+W OneNote 排版改善（2026-11-05）

- 以 v1.88 的 HTML/Office 匯出管線為基準，保留 v1.87 完整性與單則回答保護。
- 支援將以 `div/section` 呈現的資料夾樹狀結構轉為逐行等寬的 Office 表格，保留 `├──`、`└──`、`│`、原始換行與連續空白。
- 對 DIL Phase 卡片的 `Phase 1/2/3/4` 標題建立 H3 標題及清楚區塊間距，保留原始說明，不重新生成文字。
- 既有 Markdown HTML table 不重建，避免破壞文件清單的欄列與邊框。
- 若轉換後遺失顯著文字或開頭結尾，直接停止複製。
- 保留 Alt+N、Alt+S、Alt+Shift+W、Gemini 與其他既有流程。

### 測試與限制

- 通過 JavaScript 語法、JS/TXT 位元組一致性與套件完整性檢查。
- 尚未在 Windows Opera + OneNote 實機驗收；不同 DIL DOM 佈局或 OneNote 貼上模式可能影響結果。
- 測試案例：樹狀目錄、Phase 卡片、原生文件表格、文字完整性與不同快捷鍵。

---

## v1.90.0：Alt+W 一般句子中的箭頭與文字不再意外分行

### 修正
- 針對 ChatGPT DIL 可能以多個巢狀 `div` 表示同一句話的情況，在 Alt+W 匯出時辨識短篇箭頭串接敘述。
- 把符合條件的非語意區塊包裝轉回真正的行內 `span`，讓 OneNote 保留「長 → 短，不要 50 → 100 → 200 → 400」這類完整句子。
- 避免把原本的 HTML 表格、項目清單、程式區塊、樹狀目錄、Phase 分區及明確換行合併。
- 保留 DIL 正文完整性驗證、Alt+N／Alt+S、Alt+Shift+W 與其他快捷鍵的既有流程。

### 驗證
- JavaScript `node --check`：通過。
- JS/TXT SHA-256：一致。
- 靜態回歸：驗證變更限於 Alt+W 匯出路徑、保留原始表格與程式區塊處理函式。
- Opera → OneNote 的實際剪貼簿排版：尚待實機驗收。

---

## v1.91.0：修正 Alt+W 逐行格線退化

- 根因：v1.90 對所有 `<pre>` 無條件建立 Office 表格，導致一般段落被轉成表格列。
- 現在只辨識多行樹狀目錄、明確的等寬欄位及 CLI 輸出，其餘保留原本 HTML 結構。
- 特殊等寬內容改以逐行 `<div>` 配合 NBSP 保留縮排，不新增表格格線。
- 保留 Phase 區塊、原生 Markdown 表格、DIL 回答完整性檢查及原有快捷鍵流程。
- 本地驗證：JS 語法、JS/TXT 一致、靜態回歸及 ZIP 完整性。Opera → OneNote 實機結果仍待確認。

---

## v1.92：Alt+W 箭頭句子保留原始行內排版

- 修正 `normalizeExportCodeText()` 無條件把每個 `→`、`↓` 插入換行，造成 OneNote 的普通敘述被拆成多個段落。
- 收緊非標準程式區塊的辨識條件：多個箭頭或外層複製按鈕不再單獨構成程式碼判據。
- 保留原有換行、真正樹狀目錄的縮排、Phase 分區及原生 HTML 表格。
- 保留 Alt+N、Alt+S、Alt+Shift+W、Gemini 等既有工作流程。
- 驗證涵蓋 JavaScript 語法及模擬 DOM 的正常箭頭句子／真正程式區塊；Opera 到 OneNote 的實際貼上仍需驗收。

---

## v1.93.0：Alt+W 嚴格限定最新 AI 回答

- ChatGPT DIL 介面改用最後一個獨立的 `DilResponseRoot`，不再由完整 Session 訊息清單選取 Alt+W 匯出範圍。
- 在匯出前確認容器內沒有使用者問題、其他回答回合、輸入框或巢狀 DIL 根節點。
- 若無法確認單一回答，停止複製並保留剪貼簿；完整 Session 維持使用 Alt+N。
- 保留 v1.92 的 OneNote 文字／表格／樹狀結構處理，以及 Alt+N、Alt+S、Gemini 等既有功能。
- Node.js 語法與靜態隔離測試已執行；Opera／OneNote 實機驗收尚未完成。


---

## v1.96.7：最新回答邊界診斷（2026-12-29）

- 多個 ChatGPT navigation-content 節點時，使用共同的 active main 判定範圍。
- 缺少回覆工具列時，允許以明確的 assistant turn 標記確認候選內容。
- 補充 Alt+W 無法確定回合邊界時的 Console 診斷資訊。
- 此版未完成 Opera／Chromium → OneNote 實機驗收。

---

## v1.96.8：完整文件與版本一致性修正（2026-12-30）

- 修正上一版 `@version` 為 1.96.7、內部 `AI_PROMPT_BRIDGE_VERSION` 卻為 1.96.6 的不一致。
- 恢復原始完整 README，保留安裝設定、功能操作、排錯與歷史變更紀錄；新紀錄放在末尾。
- 保留 Alt+W、Alt+N、Alt+Shift+W、Alt+S、OneNote 富文字及圖形處理原有實作。
- 已完成 JavaScript 語法檢查、檔案一致性與 ZIP CRC 檢查。
- 尚未在實際 Opera／Chromium 與 OneNote 執行端對端測試，不能據此宣稱先前的 Alt+W／Alt+N 問題已修復。
