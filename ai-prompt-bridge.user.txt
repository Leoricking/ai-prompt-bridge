// ==UserScript==
// @name         AI Prompt Bridge
// @namespace    https://ai-prompt-bridge.local/ai-prompt-bridge
// @version      1.96.10
// @description  Cross-AI prompt bridge for ChatGPT, Gemini, Claude, DeepSeek, Qwen, Perplexity and Cursor workflows. Dual Alt+W modes: editable OneNote readable export and Alt+Shift+W ChatGPT visual snapshot.
// @author       Rossi
// @match        https://chatgpt.com/*
// @match        https://chat.openai.com/*
// @match        https://gemini.google.com/*
// @match        https://claude.ai/*
// @match        https://chat.deepseek.com/*
// @match        https://www.perplexity.ai/*
// @match        https://chat.qwen.ai/*
// @match        https://qwenlm.github.io/*
// @match        https://www.cursor.com/*
// @match        https://cursor.com/*
// @include      https://*.chatgpt.com/*
// @include      https://*.gemini.google.com/*
// @include      https://*.claude.ai/*
// @include      https://*.deepseek.com/*
// @include      https://*.perplexity.ai/*
// @include      https://*.qwen.ai/*
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_setClipboard
// @grant        GM_registerMenuCommand
// @run-at       document-idle
// ==/UserScript==

(function () {
    "use strict";

    const AI_PROMPT_BRIDGE_VERSION = "1.96.10";
    console.log("[AI Prompt Bridge] injected", AI_PROMPT_BRIDGE_VERSION, location.href);

    function showStartupProbe() {
        try {
            const probeId = "ai-prompt-bridge-startup-probe";
            if (document.getElementById(probeId)) return;
            const probe = document.createElement("div");
            probe.id = probeId;
            probe.textContent = "AI Prompt Bridge loaded";
            probe.style.position = "fixed";
            probe.style.left = "12px";
            probe.style.bottom = "12px";
            probe.style.zIndex = "2147483647";
            probe.style.background = "#111827";
            probe.style.color = "#fff";
            probe.style.padding = "8px 12px";
            probe.style.borderRadius = "10px";
            probe.style.fontSize = "12px";
            probe.style.fontFamily = "Arial, sans-serif";
            probe.style.boxShadow = "0 8px 24px rgba(0,0,0,.25)";
            (document.body || document.documentElement).appendChild(probe);
            setTimeout(() => probe.remove(), 2500);
        } catch (error) {
            console.warn("[AI Prompt Bridge] startup probe failed", error);
        }
    }

    function onReady(callback) {
        if (document.readyState === "loading") {
            document.addEventListener("DOMContentLoaded", callback, { once: true });
        } else {
            callback();
        }
    }

    const STORAGE_KEY = "ai_prompt_bridge_payload_v171";
    const PANEL_POS_KEY = "ai_prompt_bridge_panel_position_v171";
    const PANEL_ID = "ai-prompt-bridge-panel-v171";
    const BUBBLE_ID = "ai-prompt-bridge-restore-bubble-v171";
    const COLLAPSED_KEY = "ai_prompt_bridge_collapsed_v171";
    const HIDDEN_KEY = "ai_prompt_bridge_hidden_v171";
    const PROJECT_KEY = "ai_prompt_bridge_project_key_v171";

    const PROJECTS = {
        auto: {
            name: "Auto Detect",
            path: "",
            techStack: "依頁面內容自動判斷專案類型。",
            goldenRules: "若無法判斷專案，使用通用最高原則：不可破壞既有功能、只做最小修改、完整檔案輸出。",
            testCommands: "",
            docsTargets: "README.md / docs / CHANGELOG.md / .cursor/rules",
            keywords: []
        },
        generic: {
            name: "Generic Project",
            path: "",
            techStack: "未指定。請根據使用者提供的專案內容、檔案與 log 判斷。",
            goldenRules: [
                "原本可用功能不可被改壞。",
                "只針對指定異常做最小範圍修正。",
                "不可提供簡化版、閹割版、回退版。",
                "若提供程式碼，必須提供完整檔案，可直接覆蓋。",
                "必須列出測試方式、風險與可能 regression。"
            ].join("\n"),
            testCommands: "依專案 README / package / requirements / pyproject / 測試檔判斷。",
            docsTargets: "README.md / docs / CHANGELOG.md / .cursor/rules",
            keywords: []
        },
        python_gui: {
            name: "Python GUI App",
            path: "",
            techStack: "Python, Tkinter / PyQt / GUI, background workers, file I/O",
            goldenRules: [
                "不可阻塞 GUI 主執行緒，耗時任務必須放到 worker / thread / async flow。",
                "GUI 元件更新必須回到主執行緒或框架允許的安全更新方式。",
                "必須處理 Windows / macOS / Linux 路徑差異、中文路徑、特殊字元與長路徑。",
                "修 progress / cancel / ETA / status bar 時，不可破壞既有任務流程。",
                "不可刪除既有功能，不可用簡化版取代完整檔案。"
            ].join("\n"),
            testCommands: [
                "python main.py",
                "python -m pytest",
                "手動測試：啟動 GUI、長任務、取消、進度、中文檔名、錯誤流程"
            ].join("\n"),
            docsTargets: "README.md / docs/BUGFIX_LOG.md / docs/DESIGN_DECISIONS.md / .cursor/rules/python-gui.mdc",
            keywords: ["python", "tkinter", "pyqt", "gui", "thread", "progress", "cancel", "eta", "視窗", "介面"]
        },
        browser_extension: {
            name: "Browser Extension / Userscript",
            path: "",
            techStack: "JavaScript, Tampermonkey / Chrome Extension, DOM, Clipboard API, browser permissions",
            goldenRules: [
                "不可破壞既有快捷鍵、剪貼簿與面板功能。",
                "所有 selector 必須有 fallback，避免單一網站 DOM 改版造成整體失效。",
                "涉及 clipboard / file / network / permissions 時，必須說明瀏覽器限制與降級方案。",
                "避免把 private project names、local paths、API keys、tokens 寫進公開腳本。",
                "修改後必須通過 JavaScript syntax check。"
            ].join("\n"),
            testCommands: [
                "node --check ai-prompt-bridge.user.js",
                "手動測試：ChatGPT、Gemini、DeepSeek、Claude、複製、貼上、拖曳、重置面板"
            ].join("\n"),
            docsTargets: "README.md / CHANGELOG.md / docs/USAGE.md / docs/PRIVACY.md",
            keywords: ["userscript", "tampermonkey", "extension", "clipboard", "browser", "dom", "javascript", "chatgpt", "gemini"]
        },
        data_analysis: {
            name: "Data / Quant Analysis",
            path: "",
            techStack: "Python, Pandas, SQLite / Parquet, API data source, analysis / backtesting",
            goldenRules: [
                "嚴格防止 look-ahead bias，不可偷看未來資料。",
                "資料清理、特徵工程、訓練、驗證、測試必須清楚分層。",
                "大型 DataFrame 運算優先向量化，避免不必要的慢速迴圈。",
                "外部 API 必須處理 rate limit、timeout、斷線與重試。",
                "任何績效、分析或結論都必須標明假設、限制與資料品質風險。"
            ].join("\n"),
            testCommands: [
                "python -m pytest",
                "手動測試：資料下載、清理、特徵、回測、報告輸出"
            ].join("\n"),
            docsTargets: "README.md / docs/ANALYSIS_NOTES.md / docs/TEST_LOG.md / .cursor/rules/data-analysis.mdc",
            keywords: ["data", "pandas", "quant", "backtest", "analysis", "api", "sqlite", "parquet", "資料", "回測"]
        },
        media_tool: {
            name: "Media Processing Tool",
            path: "",
            techStack: "Python, ffmpeg, audio / video processing, transcription / subtitles, background tasks",
            goldenRules: [
                "不可阻塞 GUI 或主流程，長時間媒體處理必須有進度、取消與 log。",
                "必須處理 ffmpeg 路徑、檔案不存在、壞檔、中文路徑與長路徑。",
                "GPU / CPU fallback 或外部工具 fallback 必須有明確錯誤訊息。",
                "不可刪除既有輸出、暫存、摘要、字幕或轉檔功能。",
                "大型檔案處理必須避免一次性讀入造成記憶體暴衝。"
            ].join("\n"),
            testCommands: [
                "python main.py",
                "python -m pytest",
                "手動測試：短檔、長檔、壞檔、中文檔名、取消、輸出檔案驗證"
            ].join("\n"),
            docsTargets: "README.md / docs/RUNTIME.md / docs/BUGFIX_LOG.md / .cursor/rules/media-tool.mdc",
            keywords: ["media", "audio", "video", "ffmpeg", "whisper", "subtitle", "transcribe", "mp3", "mp4", "音訊", "影片"]
        },
        downloader_tool: {
            name: "Downloader / Automation Tool",
            path: "",
            techStack: "Python / JavaScript, downloader, retries, cookies, browser automation, file I/O",
            goldenRules: [
                "不可破壞既有成功下載流程。",
                "下載失敗必須保留可重試狀態、明確錯誤原因與 log。",
                "必須嚴格處理檔名限制、路徑限制、重複檔名與部分下載檔。",
                "cookies、token、headers、browser automation fallback 不可互相覆蓋有效結果。",
                "遇到 DRM、付費牆、權限不足或伺服器封鎖，必須明確提示，不可假裝可繞過。"
            ].join("\n"),
            testCommands: [
                "python main.py",
                "python -m pytest",
                "手動測試：成功下載、失敗 retry、cookies/token 更新、重複檔名、取消與恢復"
            ].join("\n"),
            docsTargets: "README.md / docs/DOWNLOAD_FLOW.md / docs/BUGFIX_LOG.md / .cursor/rules/downloader-tool.mdc",
            keywords: ["download", "downloader", "yt-dlp", "playwright", "cookies", "retry", "automation", "下載"]
        }
    };

    let selectedProjectKey = "auto";
    try {
        const storedProject = GM_getValue(PROJECT_KEY, "auto");
        if (typeof storedProject === "string" && PROJECTS[storedProject]) {
            selectedProjectKey = storedProject;
        }
    } catch (error) {
        selectedProjectKey = "auto";
    }


    function nowText() {
        const d = new Date();
        return d.toISOString().replace("T", " ").slice(0, 19);
    }

    function safeText(value) {
        return String(value || "");
    }

    function stripAnsi(text) {
        return safeText(text).replace(/\x1B\[[0-?]*[ -/]*[@-~]/g, "");
    }

    function normalizeText(text) {
        return stripAnsi(text)
            .replace(/\u00a0/g, " ")
            .replace(/[ \t]+\n/g, "\n")
            .replace(/\n{5,}/g, "\n\n\n")
            .trim();
    }

    function getSiteName() {
        const host = location.hostname;
        if (host.includes("chatgpt") || host.includes("openai")) return "ChatGPT";
        if (host.includes("gemini")) return "Gemini";
        if (host.includes("claude")) return "Claude";
        if (host.includes("deepseek")) return "DeepSeek";
        if (host.includes("perplexity")) return "Perplexity";
        if (host.includes("qwen")) return "Qwen";
        if (host.includes("cursor")) return "Cursor";
        return host;
    }

    function extractCodeBlocks(text) {
        const cleaned = normalizeText(text);
        const blocks = [];
        const re = /```(?:python|py|javascript|js|typescript|ts|json|html|css|bash|powershell|text)?\s*([\s\S]*?)```/gi;
        let match;

        while ((match = re.exec(cleaned)) !== null) {
            const code = normalizeText(match[1]);
            if (code) {
                blocks.push(code);
            }
        }

        return blocks;
    }

    function preferCodeOrText(text) {
        const cleaned = normalizeText(text);
        const blocks = extractCodeBlocks(cleaned);

        if (blocks.length > 0) {
            return blocks.join("\n\n--- CODE BLOCK ---\n\n");
        }

        return cleaned;
    }

    function getSelectedText() {
        const selected = window.getSelection ? String(window.getSelection()).trim() : "";
        if (selected) {
            return selected;
        }

        const active = document.activeElement;
        if (active && (active.tagName === "TEXTAREA" || active.tagName === "INPUT")) {
            const value = active.value || "";
            const start = active.selectionStart ?? 0;
            const end = active.selectionEnd ?? value.length;
            return value.substring(start, end).trim() || value.trim();
        }

        return "";
    }

    function getVisibleText(element) {
        if (!element) {
            return "";
        }

        const text = element.innerText || element.textContent || "";
        return normalizeText(text);
    }

    function pickLastNonEmpty(elements, minLength = 20) {
        const arr = Array.from(elements || []);

        for (let i = arr.length - 1; i >= 0; i--) {
            const text = getVisibleText(arr[i]);
            if (text && text.length >= minLength) {
                return text;
            }
        }

        return "";
    }

    function getLastBySelectors(selectors) {
        for (const selector of selectors) {
            const text = pickLastNonEmpty(document.querySelectorAll(selector));
            if (text) {
                return text;
            }
        }
        return "";
    }

    function getLastChatGPTAnswer() {
        return getLastBySelectors([
            '[data-message-author-role="assistant"]',
            '[data-testid*="conversation-turn"]',
            ".markdown",
            ".prose"
        ]);
    }

    function getLastGeminiAnswer() {
        return getLastBySelectors([
            "message-content",
            ".message-content",
            "[data-response-index]",
            ".model-response-text",
            ".markdown",
            ".response-container"
        ]);
    }

    function getLastClaudeAnswer() {
        return getLastBySelectors([
            '[data-testid="conversation-turn"]',
            ".font-claude-message",
            ".prose",
            ".markdown"
        ]);
    }

    function getLastDeepSeekAnswer() {
        return getLastBySelectors([
            ".ds-markdown",
            ".markdown",
            ".message",
            ".prose"
        ]);
    }

    function getLastPerplexityAnswer() {
        return getLastBySelectors([
            "article",
            ".prose",
            ".markdown",
            "[data-testid*='answer']"
        ]);
    }

    function getGenericAnswer() {
        const text = getLastBySelectors([
            ".markdown",
            ".prose",
            "article",
            "[role='article']",
            "[data-testid*='message']",
            ".message",
            ".answer",
            "main"
        ]);

        return text || normalizeText(document.body.innerText || "");
    }

    function getLastAnswer() {
        const selected = getSelectedText();
        if (selected) {
            return selected;
        }

        const site = getSiteName();

        if (site === "ChatGPT") return getLastChatGPTAnswer() || getGenericAnswer();
        if (site === "Gemini") return getLastGeminiAnswer() || getGenericAnswer();
        if (site === "Claude") return getLastClaudeAnswer() || getGenericAnswer();
        if (site === "DeepSeek") return getLastDeepSeekAnswer() || getGenericAnswer();
        if (site === "Perplexity") return getLastPerplexityAnswer() || getGenericAnswer();

        return getGenericAnswer();
    }

    function collectVisibleBlocks(selectors, minLength = 8) {
        const seen = new Set();
        const rows = [];

        selectors.forEach((selector) => {
            Array.from(document.querySelectorAll(selector)).forEach((element) => {
                const text = normalizeText(element.innerText || element.textContent || "");
                if (!text || text.length < minLength) return;

                const key = text.slice(0, 300);
                if (seen.has(key)) return;

                seen.add(key);
                rows.push(text);
            });
        });

        return rows;
    }

    function getChatGPTSession() {
        const turns = Array.from(document.querySelectorAll('[data-message-author-role]'));
        const rows = [];
        const seen = new Set();

        turns.forEach((element) => {
            const role = element.getAttribute("data-message-author-role") || "message";
            const root = getPrimaryContentRoot(element);
            const text = cleanExportText(root.innerText || root.textContent || "");
            if (!text || text.length < 2) return;

            const key = `${role}:${text.slice(0, 300)}`;
            if (seen.has(key)) return;

            seen.add(key);
            rows.push(`## ${role.toUpperCase()}\n${text}`);
        });

        if (rows.length > 0) {
            return rows.join("\n\n---\n\n");
        }

        return collectVisibleBlocks([
            '[data-testid*="conversation-turn"]',
            '[data-message-author-role="assistant"]',
            ".markdown",
            ".prose"
        ]).join("\n\n---\n\n");
    }

    function getGeminiSession() {
        const rows = collectVisibleBlocks([
            "message-content",
            ".message-content",
            "[data-response-index]",
            ".model-response-text",
            ".response-container",
            ".markdown"
        ]);

        return rows.join("\n\n---\n\n");
    }

    function getClaudeSession() {
        const rows = collectVisibleBlocks([
            '[data-testid="conversation-turn"]',
            ".font-claude-message",
            ".prose",
            ".markdown"
        ]);

        return rows.join("\n\n---\n\n");
    }

    function getDeepSeekSession() {
        const rows = collectVisibleBlocks([
            ".ds-markdown",
            ".markdown",
            ".message",
            ".prose"
        ]);

        return rows.join("\n\n---\n\n");
    }

    function getPerplexitySession() {
        const rows = collectVisibleBlocks([
            "article",
            ".prose",
            ".markdown",
            "[data-testid*='answer']"
        ]);

        return rows.join("\n\n---\n\n");
    }

    function cleanGenericSessionElement(element) {
        const clone = element.cloneNode(true);
        [
            `#${PANEL_ID}`,
            `#${BUBBLE_ID}`,
            "#ai-prompt-bridge-startup-probe",
            "aside",
            "nav",
            "header",
            "footer",
            "form",
            "textarea",
            "input",
            "select",
            "button",
            "script",
            "style",
            "noscript",
            "[contenteditable='true']",
            "[data-testid*='sidebar']",
            "[data-testid*='composer']"
        ].forEach((selector) => {
            try {
                clone.querySelectorAll(selector).forEach((el) => el.remove());
            } catch (_) {}
        });
        return clone;
    }

    function getGenericSession() {
        const candidates = [
            document.querySelector('[data-testid*="conversation"]'),
            document.querySelector(".conversation"),
            document.querySelector(".chat"),
            document.querySelector("main"),
            document.querySelector('[role="main"]')
        ].filter(Boolean);

        let best = "";

        candidates.forEach((element) => {
            const cleaned = cleanGenericSessionElement(element);
            const text = normalizeText(cleaned.innerText || cleaned.textContent || "");
            if (text.length > best.length) {
                best = text;
            }
        });

        return best;
    }


    // v1.85: identify modern ChatGPT user bubbles without guessing that all main text is a message.
    // A DIL answer is not a user prompt. Never classify answer descendants as user messages.
    function getChatGPTUserBubbles(main, assistantRoots, latestOnly = false) {
        const userTurn = '[data-turn="user"],[data-message-author-role="user"],[data-chatgpt-search-unit-key$=":user"],[data-content-search-unit-key$=":user"],[data-user-message-bubble="true"],[data-testid="user-message"],[class~="group/user-message"]';
        const projectUser = '[class~="group/user-message"][data-chatgpt-search-unit-key$=":user"]';
        const selectors = [
            '[data-message-author-role="user"]',
            '[data-testid="user-message"]',
            '[data-testid*="user-message"]',
            '[data-testid*="user-turn"]',
            '[class*="UserMessage"]',
            '[class*="UserBubble"]',
            '[class*="user-message"]',
            '[class*="userMessage"]',
            '[class*="HumanMessage"]',
            '[data-role="user"]',
            '[aria-label="You said"]',
            '[aria-label="你說"]',
            projectUser
        ];
        if (latestOnly) selectors.push(userTurn);
        const isAssistant = el => assistantRoots.some(a => a === el || a.contains(el) || el.contains(a));
        const excluded = el => !el || !main.contains(el) ||
            el.closest('nav,aside,header,footer,form,[role="textbox"],#'+PANEL_ID+',#'+BUBBLE_ID) ||
            el.querySelector('[data-testid*="composer"],textarea,input,[role="textbox"]') ||
            isAssistant(el);
        const candidates = [...main.querySelectorAll(selectors.join(','))];
        // Current ChatGPT often uses a plain whitespace-preserving user text bubble;
        // accept it ONLY with corroborating user-turn/bubble wrapper evidence.
        for (const el of main.querySelectorAll('.whitespace-pre-wrap,[class*="whitespace-pre-wrap"]')) {
            const ancestor = el.closest('[data-testid*="user"],[class*="user-message"],[class*="User"],[class*="Bubble"]');
            if (ancestor && ancestor !== main && !isAssistant(ancestor)) candidates.push(el);
        }
        const out = [];
        for (const raw of candidates) {
            let el = raw;
            if (excluded(el)) continue;
            // Prefer the user text over any enclosing toolbar, but keep multiline prompts.
            const text = cleanExportMultiline(el.innerText || el.textContent || '');
            if (latestOnly && !isActiveChatGPTContainer(el)) continue;
            if (!text.trim() && !(latestOnly && (el.matches(userTurn) || el.querySelector('img'))) && !(el.matches(projectUser) && el.querySelector('img'))) continue;
            if (el.querySelector('[class*="DilResponseRoot"]')) continue;
            if (out.some(prev => prev === el || prev.contains(el))) continue;
            for (let i=out.length-1; i>=0; i--) if (el.contains(out[i])) out.splice(i,1);
            out.push(el);
        }
        return out;
    }

    // The source DOM can be virtualized: only report the *loaded, identifiable* turns.
    // A complete-session command must have at least one verified user question, and
    // every DIL assistant section must remain in the captured ordered inventory.
    function diagnoseUnifiedSession(scope, office = false) {
        const blocks = office && getSiteName()==='ChatGPT' ?
            collectChatGPTBoundedTurns(false,scope,false,null,true) : getUnifiedConversationBlocks(scope);
        const users = blocks.filter(b=>b.role==='user').length;
        const assistants = blocks.filter(b=>b.role==='assistant').length;
        const status = {site:getSiteName(),users,assistants,blocks:blocks.length,
            kinds:blocks.map(b=>b.kind), lengths:blocks.map(b=>b.text.length)};
        console.info('[AI Prompt Bridge] v1.85 session verification',status);
        return {blocks,valid:users>0 && assistants>0,status};
    }

    // v1.84: DOM-grounded, ordered message collection shared by rich and raw exports.
    // Only accept identifiable message containers. Never silently treat <main> as a session.
    // v1.94: One inventory for both shortcuts. Clip DOM by user boundaries BEFORE
    // accepting renderer roots: a DilResponseRoot can wrap the entire session.
    function isActiveChatGPTContainer(el) {
        return !el.closest('[hidden],[inert],[aria-hidden="true"]') &&
            (el.checkVisibility({visibilityProperty: true}) ||
                (getComputedStyle(el).display === 'contents' &&
                 [...el.children].some(isActiveChatGPTContainer)));
    }

    function latestChatGPTThread() {
        const selector = 'main,[role="main"]';
        const mains = [...document.querySelectorAll(selector)].filter(isActiveChatGPTContainer);
        const outer = mains.filter(el => !mains.some(other => other !== el && other.contains(el)));
        if (outer.length !== 1) return null;
        const threads = [...outer[0].querySelectorAll('[data-thread-user-message-navigation-content]')]
            .filter(isActiveChatGPTContainer);
        if (threads.length === 1) return threads[0];
        // Multiple navigation-content nodes may represent individual turns,
        // not multiple conversations. Use their shared active main as the
        // boundary; the last USER bubble still defines the latest reply.
        if (threads.length > 1) {
            console.info('[AI Prompt Bridge] multiple navigation nodes; using active main', {count:threads.length});
            return outer[0];
        }
        return outer[0];
    }

    // v1.95: Determine turn boundaries before examining renderer-specific markup.
    // A DIL/Markdown root may contain several turns; it is never a trusted
    // answer boundary on its own. Do not use viewport-sized / longest fallbacks.
    function collectChatGPTBoundedTurns(latestOnly = false, main = latestOnly ? latestChatGPTThread() : document.querySelector('main,[role="main"]'), forPicker = false, graphics = null, office = false, flowCache = null) {
        if (!main) return [];
        const users = getChatGPTUserBubbles(main, [], latestOnly || forPicker).sort((a,b) =>
            (a.compareDocumentPosition(b) & Node.DOCUMENT_POSITION_FOLLOWING) ? -1 : 1);
        const blocks = [];
        const assistantSelector = '[data-message-author-role="assistant"],[data-testid*="assistant-message"],'+
            '[data-chatgpt-search-unit-key$=":assistant"],[data-content-search-unit-key$=":assistant"],'+
            '[class*="DilResponseRoot"],[class*="MarkdownRoot"],.markdown,.prose,[data-markdown-text-style]';
        const richSelector = 'p,h1,h2,h3,h4,h5,h6,li,blockquote,pre,table,[data-markdown-text-style]';
        const uiSelector = 'nav,aside,form,textarea,input,button,script,style,'+
            '[data-testid*="composer"],#'+PANEL_ID+',#'+BUBBLE_ID+',#ai-prompt-bridge-startup-probe';
        const normalize = node => cleanExportMultiline(node.innerText || node.textContent || '');
        const put = (role,node,anchor) => {
            const text = normalize(node);
            if (text || node.querySelector('img')) blocks.push({role,node,text,kind:'bounded-turn',anchor});
        };
        const content = (range, anchor) => {
            const clipped = document.createElement('div');
            clipped.appendChild(range.cloneContents());
            if ((office || forPicker) && clipped.querySelector('svg'))
                freezeRoundFlows(range,clipped,flowCache);
            if (graphics) {
                try { bindAltWGraphics(range,main,clipped,graphics); }
                catch (error) { console.warn('[AI Prompt Bridge] flow binding',error); }
            }
            // A valid user boundary should leave only this turn's reply.
            // Never silently throw out embedded user turns and call it success.
            const forbiddenUser = '[data-message-author-role="user"],[data-turn="user"],'+
                '[data-testid*="user-message"],[class~="group/user-message"],'+
                '[data-chatgpt-search-unit-key$=":user"],[data-content-search-unit-key$=":user"]';
            if (clipped.querySelector(forbiddenUser)) {
                console.warn('[AI Prompt Bridge] v1.95 nested user turn in candidate; refused');
                return;
            }
            let roots = [...clipped.querySelectorAll(assistantSelector)];
            roots = roots.filter(node=>!roots.some(parent=>parent!==node && parent.contains(node)));
            // Explicit assistant role or DIL / Markdown elements may be wrapped in
            // a partially cloned ancestor. Retain ALL siblings after the user,
            // not merely the largest individual Markdown paragraph.
            let answer = clipped;
            if (roots.length === 1 &&
                (roots[0].textContent || '').replace(/\s/g,'') === (clipped.textContent || '').replace(/\s/g,'')) {
                answer = roots[0];
            }
            if (!roots.length) {
                // Modern ChatGPT Project views can expose plain HTML / DIL
                // without an assistant class. Require an answer-specific action
                // toolbar in the clipped turn; a code-block Copy button alone
                // does NOT qualify.
                const copy = '[data-testid="copy-turn-action-button"],button[aria-label="Copy"],button[aria-label="複製"]';
                const responseActions = '[data-testid="good-response-turn-action-button"],'+
                    '[data-testid="bad-response-turn-action-button"],button[aria-label="Good response"],'+
                    'button[aria-label="Bad response"],button[aria-label="好回覆"],button[aria-label="差回覆"]';
                const bars = [...clipped.querySelectorAll('[data-talvt-turn-state="complete"] .turn-action-controls')]
                    .filter(bar=>bar.querySelector(copy));
                for (const button of clipped.querySelectorAll(copy)) {
                    for (let bar=button.parentElement;bar && bar!==clipped;bar=bar.parentElement) {
                        if (bar.querySelector(responseActions) && !bar.querySelector(richSelector)) {
                            bars.push(bar);
                            break;
                        }
                    }
                }
                const uniqueBars = [...new Set(bars)];
                if (uniqueBars.length !== 1) {
                    // Modern ChatGPT can move the response toolbar outside the
                    // answer range. Accept only an explicit assistant TURN
                    // marker within the range, never an arbitrary paragraph.
                    const explicitTurn = [...clipped.querySelectorAll(
                        '[data-message-author-role="assistant"],'+
                        '[data-testid*="assistant-message"],'+
                        '[data-chatgpt-search-unit-key$=":assistant"],'+
                        '[data-content-search-unit-key$=":assistant"]')];
                    if (!explicitTurn.length) {
                        console.warn('[AI Prompt Bridge] bounded answer rejected: no assistant marker or unique toolbar', {
                            toolbars:uniqueBars.length, userCount:users.length,
                            textChars:normalize(clipped).length
                        });
                        return;
                    }
                } else uniqueBars[0].remove();
                answer = clipped;
            }
            answer.querySelectorAll(uiSelector).forEach(node=>node.remove());
            const clean = normalize(answer);
            if (!clean && !answer.querySelector('img')) return;
            answer.querySelectorAll('[contenteditable]').forEach(node=>node.removeAttribute('contenteditable'));
            answer.setAttribute('data-ai-prompt-bridge-single-answer','1');
            answer.setAttribute('data-ai-prompt-bridge-altw-structured','1');
            put('assistant',answer,anchor);
        };
        if (!users.length) {
            const explicit = [...main.querySelectorAll('[data-message-author-role="assistant"],[data-testid*="assistant-message"]')]
                .filter(node=>!node.closest(`#${PANEL_ID},#${BUBBLE_ID}`));
            const distinct = explicit.filter(node=>!explicit.some(parent=>parent!==node && parent.contains(node)));
            for (const node of distinct) {
                const range=document.createRange(); range.selectNode(node);
                content(range,node);
            }
            return blocks;
        }
        if (latestOnly) {
            const user = users[users.length-1];
            const range=document.createRange(); range.selectNodeContents(main);
            range.setStartAfter(user);
            content(range,user);
            return blocks;
        }
        // Preserve replies whose earlier prompt is not loaded in a virtualized page.
        const leading=document.createRange(); leading.selectNodeContents(main);
        leading.setEndBefore(users[0]);
        content(leading,main);
        users.forEach((user,i)=>{
            put('user',user,user);
            const range=document.createRange(); range.selectNodeContents(main);
            range.setStartAfter(user);
            if (users[i+1]) range.setEndBefore(users[i+1]);
            content(range,user);
        });
        return blocks;
    }

    function getBoundedLatestChatGPTAnswer(latestOnly) {
        const graphics=latestOnly ? [] : null;
        const blocks = collectChatGPTBoundedTurns(latestOnly,undefined,false,graphics);
        const latest = blocks[blocks.length-1];
        // A newly submitted unanswered user prompt must not copy an older reply.
        if (!latest || latest.role !== 'assistant') {
            console.warn('[AI Prompt Bridge] latest answer boundary unavailable', {
                mainFound:!!latestChatGPTThread(), boundedBlocks:blocks.length,
                assistantRoleNodes:document.querySelectorAll('[data-message-author-role="assistant"]').length,
                userRoleNodes:document.querySelectorAll('[data-message-author-role="user"]').length,
                navigationNodes:document.querySelectorAll('[data-thread-user-message-navigation-content]').length
            });
            return null;
        }
        const memory=graphics ? attachFlowMemory(latest,graphics) : null;
        // latest.node is already a detached Range clone. Retain its node identity
        // until the diagram anchors are included in the Office working copy.
        return {element:latestOnly ? latest.node : latest.node.cloneNode(true), memory, graphics, anchor:latest.anchor, source:'unified-answer',
            sourceRoot:latest.node, sourceText:latest.text, textLength:latest.text.length,
            boundedTurn:true};
    }

    function getUnifiedConversationBlocks(scope) {
        const site = getSiteName();
        if (site === 'ChatGPT') return collectChatGPTBoundedTurns(false, scope);
        if (site !== 'Gemini') return [];
        const main = scope === undefined ? document.querySelector('main,[role="main"]') : scope;
        if (!main) return [];
        const blocks = [];
        const cleanText = el => cleanExportMultiline(el?.innerText || el?.textContent || '');
        const add = (role, el, kind) => {
            if (!el || el.closest?.(`#${PANEL_ID},#${BUBBLE_ID},#ai-prompt-bridge-startup-probe`)) return;
            const text = cleanText(el);
            if (!text && !el.querySelector?.('img')) return;
            blocks.push({role, node:el, text, kind});
        };
        if (site === 'ChatGPT') {
            const roots = [...main.querySelectorAll('[class*="DilResponseRoot"]')]
                .filter(n => !n.parentElement?.closest?.('[class*="DilResponseRoot"]'));
            if (roots.length) {
                roots.forEach(el => add('assistant',el,'dil'));
                getChatGPTUserBubbles(main, roots).forEach(el=>add('user',el,'user-bubble'));
            } else {
                [...main.querySelectorAll('[data-message-author-role]')].forEach(el => {
                    const role = el.getAttribute('data-message-author-role');
                    if (role === 'user' || role === 'assistant') add(role,el,'role');
                });
                if (!blocks.some(b=>b.role==='user')) getChatGPTUserBubbles(main,[]).forEach(el=>add('user',el,'user-bubble'));
            }
        } else {
            // Prefer actual Gemini message wrappers, not descendant Markdown blocks.
            const selectors = ['user-query','model-response','[data-testid="user-query"]',
                '[data-testid="model-response"]'];
            const wrappers = [...main.querySelectorAll(selectors.join(','))];
            if (wrappers.length) {
                wrappers.forEach(el => add(el.matches('user-query,[data-testid="user-query"]') ? 'user' : 'assistant',el,'gemini-turn'));
            } else {
                const fallback = [...main.querySelectorAll('message-content, .model-response-text, [data-response-index]')]
                    .filter(el => !el.parentElement?.closest?.('message-content,.model-response-text,[data-response-index]'));
                fallback.forEach(el => add('assistant',el,'gemini-response-only'));
            }
        }
        blocks.sort((a,b) => {
            if (a.node === b.node) return 0;
            const position = a.node.compareDocumentPosition(b.node);
            return (position & Node.DOCUMENT_POSITION_FOLLOWING) ? -1 : 1;
        });
        const unique = [];
        for (const item of blocks) {
            // Suppress only genuine nested duplicates; repeated messages remain distinct.
            if (unique.some(prev => prev.node === item.node || prev.node.contains(item.node))) continue;
            unique.push(item);
        }
        console.info('[AI Prompt Bridge] v1.84 conversation inventory', {
            site, blocks:unique.length, roles:unique.map(b=>b.role),
            lengths:unique.map(b=>b.text.length), kinds:unique.map(b=>b.kind)
        });
        return unique;
    }

    function buildUnifiedSessionTranscript(blocks = getUnifiedConversationBlocks()) {
        if (!blocks.length) return null;
        const transcript = document.createElement('div');
        transcript.setAttribute('data-ai-prompt-bridge-transcript','1');
        transcript.style.cssText = 'font-family:Microsoft JhengHei,Segoe UI,Arial,sans-serif;font-size:18pt;line-height:1.55;color:#111;max-width:980px;';
        blocks.forEach((block,index) => {
            const node = block.node.cloneNode(true);
            node.querySelectorAll('form,textarea,input,[data-testid*="composer"]').forEach(x=>x.remove());
            node.querySelectorAll('[contenteditable]').forEach(x=>x.removeAttribute('contenteditable'));
            const section = document.createElement('section');
            section.setAttribute('data-ai-prompt-bridge-message',String(index+1));
            section.setAttribute('data-role',block.role);
            section.style.cssText = 'margin:0 0 18pt 0;font-size:18pt;line-height:1.55;';
            if (block.role === 'user') section.style.cssText += 'padding:8pt;background:#f1f5f9;border-radius:8pt;';
            section.appendChild(node);
            transcript.appendChild(section);
        });
        return {transcript,blocks};
    }

    // v1.93: Alt+W is STRICTLY one assistant response. Do not trust the
    // shared full-session inventory or a class name on a broad ancestor.
    // Never promote an outer response/session container to a verified answer.
    function getStrictChatGPTLatestDilTarget() {
        const main = document.querySelector('main') || document.querySelector('[role="main"]');
        if (!main) return null;
        const roots = Array.from(main.querySelectorAll('[class*="DilResponseRoot"]'))
            .filter(el => !el.parentElement?.closest?.('[class*="DilResponseRoot"]'))
            .filter(el => !el.closest?.(`#${PANEL_ID},#${BUBBLE_ID}`));
        if (!roots.length) return null;
        const root = roots[roots.length - 1];
        const forbidden = '[data-message-author-role="user"],[data-testid*="user-message"],'+
            '[data-testid*="user-turn"],[class*="UserMessage"],'+
            '[class*="UserBubble"],[class*="user-message"],'+
            '[class*="HumanMessage"],[data-role="user"]';
        const users = getChatGPTUserBubbles(main, roots);
        const lastUser = users[users.length - 1];
        const afterUser = !lastUser || Boolean(lastUser.compareDocumentPosition(root) & Node.DOCUMENT_POSITION_FOLLOWING);
        // A nested response root, a user bubble, a composer, or more than one
        // explicit assistant turn means this is not an isolated single answer.
        const assistantTurns = root.querySelectorAll('[data-message-author-role="assistant"],'+
            '[data-testid*="assistant-message"],[data-testid*="conversation-turn"]');
        const valid = afterUser && !root.matches(forbidden) &&
            !root.querySelector(forbidden) &&
            !root.querySelector('[class*="DilResponseRoot"],form,textarea,input,[data-testid*="composer"]') &&
            assistantTurns.length <= 1;
        if (!valid) {
            console.warn('[AI Prompt Bridge] v1.93 Alt+W refused mixed-turn DIL root', {
                roots:roots.length, afterUser, assistantTurns:assistantTurns.length,
                containsUser:!!root.querySelector(forbidden), length:(root.textContent||'').length
            });
            return null;
        }
        const text = cleanExportMultiline(root.innerText || root.textContent || '');
        if (!text) return null;
        const clone = root.cloneNode(true);
        clone.querySelectorAll('[contenteditable]').forEach(el => el.removeAttribute('contenteditable'));
        clone.setAttribute('data-ai-prompt-bridge-single-answer','1');
        clone.setAttribute('data-ai-prompt-bridge-dil-whole','1');
        clone.setAttribute('data-ai-prompt-bridge-altw-structured','1');
        return {element:clone,source:'dil-whole-response',sourceRoot:root,
            sourceText:text,textLength:text.length};
    }

    function getUnifiedLatestAnswer() {
        if (getSiteName() === 'ChatGPT') return getStrictChatGPTLatestDilTarget();
        const blocks = getUnifiedConversationBlocks();
        const latest = [...blocks].reverse().find(b=>b.role==='assistant');
        if (!latest) return null;
        const clone = latest.node.cloneNode(true);
        clone.querySelectorAll('form,textarea,input,[data-testid*="composer"]').forEach(x=>x.remove());
        clone.querySelectorAll('[contenteditable]').forEach(x=>x.removeAttribute('contenteditable'));
        clone.setAttribute('data-ai-prompt-bridge-single-answer','1');
        return {element:clone,source:latest.kind==='dil'?'dil-whole-response':'unified-answer',
            textLength:latest.text.length,sourceText:latest.text,sourceRoot:latest.node};
    }

    function getCurrentSessionText() {
        const site = getSiteName();
        if (site === 'ChatGPT' || site === 'Gemini') {
            const unified = getUnifiedConversationBlocks();
            if (unified.length) return unified.map(b=>`## ${b.role.toUpperCase()}\n${b.text}`).join('\n\n---\n\n');
            console.warn('[AI Prompt Bridge] v1.84 no identifiable session blocks; using legacy fallback');
        }

        let structuredContent = "";
        if (site === "ChatGPT") structuredContent = getChatGPTSession();
        if (site === "Gemini") structuredContent = getGeminiSession();
        if (site === "Claude") structuredContent = getClaudeSession();
        if (site === "DeepSeek") structuredContent = getDeepSeekSession();
        if (site === "Perplexity") structuredContent = getPerplexitySession();

        // Alt+S should be a clean raw transcript, not Ctrl+A of the whole page.
        // Generic page text often includes sidebar, history list, model picker, and AI Prompt Bridge panel.
        if (structuredContent && structuredContent.length >= 20) {
            return normalizeText(structuredContent);
        }

        return normalizeText(getGenericSession());
    }


    async function gmSet(key, value) {
        const result = GM_setValue(key, value);
        if (result && typeof result.then === "function") {
            await result;
        }
    }

    async function gmGet(key, fallbackValue) {
        const result = GM_getValue(key, fallbackValue);
        if (result && typeof result.then === "function") {
            return await result;
        }
        return result;
    }

    async function hasPayload() {
        const payload = await gmGet(STORAGE_KEY, null);
        return Boolean(payload && payload.content);
    }

    async function savePayload(text, sourceType = "last-answer", options = {}) {
        const preserveRaw = Boolean(options.preserveRaw);

        const payload = {
            source: getSiteName(),
            sourceUrl: location.href,
            sourceType,
            createdAt: nowText(),
            content: preserveRaw ? normalizeText(text) : preferCodeOrText(text)
        };

        await gmSet(STORAGE_KEY, payload);
        await updateStatus();
        return payload;
    }

    async function loadPayload() {
        return await gmGet(STORAGE_KEY, null);
    }

    function copyText(text, message = "已複製到剪貼簿", duration) {
        GM_setClipboard(text, "text");
        toast(message, undefined, duration);
    }

    function getProjectTextSource(payload = null) {
        // Do not scan the whole page body here.
        // The bridge panel itself contains project keywords and can cause false auto-detect.
        return [
            safeText(document.title),
            safeText(payload?.content).slice(0, 12000)
        ].join(" ").toLowerCase();
    }


    function detectCurrentProjectKey(payload = null) {
        const text = getProjectTextSource(payload);

        for (const [key, project] of Object.entries(PROJECTS)) {
            if (key === "auto" || key === "generic") continue;
            if ((project.keywords || []).some((keyword) => text.includes(String(keyword).toLowerCase()))) {
                return key;
            }
        }

        return "generic";
    }

    function getActiveProjectKey(payload = null) {
        if (selectedProjectKey && selectedProjectKey !== "auto" && PROJECTS[selectedProjectKey]) {
            return selectedProjectKey;
        }
        return detectCurrentProjectKey(payload);
    }

    function getActiveProject(payload = null) {
        const key = getActiveProjectKey(payload);
        return PROJECTS[key] || PROJECTS.generic;
    }

    function buildProjectContext(payload = null) {
        // Keep prompts clean by default.
        // Only inject project context when user manually selects a concrete preset.
        if (!selectedProjectKey || selectedProjectKey === "auto" || selectedProjectKey === "generic") {
            return "";
        }

        const key = getActiveProjectKey(payload);
        const project = getActiveProject(payload);
        if (!project || key === "auto" || key === "generic") {
            return "";
        }

        return [
            `Project_Mode: manual:${key}`,
            `Project_Name: ${project.name}`,
            project.path ? `Project_Path: ${project.path}` : "",
            `Tech_Stack: ${project.techStack}`,
            `Critical_Rules:\n${project.goldenRules}`,
            project.testCommands ? `Test_Commands:\n${project.testCommands}` : "",
            project.docsTargets ? `Docs_Targets: ${project.docsTargets}` : ""
        ].filter(Boolean).join("\n");
    }


    function makeHeader(payload, projectPathOverride = "") {
        const projectContext = buildProjectContext(payload);
        const overrideLine = projectPathOverride ? `Project_Path_Override: ${projectPathOverride}` : "";

        // Source / timestamp / URL are intentionally omitted from generated prompts by default.
        // They are useful for logs, but noisy for Alt+V / review prompts.
        return [
            projectContext,
            overrideLine
        ].filter(Boolean).join("\n");
    }


    function createProjectSelector() {
        const wrapper = document.createElement("div");
        wrapper.style.display = "flex";
        wrapper.style.flexDirection = "column";
        wrapper.style.gap = "4px";
        wrapper.style.marginBottom = "4px";

        const label = document.createElement("div");
        label.textContent = "Project Context";
        label.style.fontSize = "11px";
        label.style.color = "#d1d5db";
        label.style.fontWeight = "700";

        const select = document.createElement("select");
        select.style.width = "100%";
        select.style.padding = "6px 8px";
        select.style.borderRadius = "8px";
        select.style.border = "1px solid #374151";
        select.style.background = "#030712";
        select.style.color = "#fff";
        select.style.fontSize = "12px";

        Object.entries(PROJECTS).forEach(([key, project]) => {
            const option = document.createElement("option");
            option.value = key;
            option.textContent = key === "auto" ? "Auto Detect" : project.name;
            select.appendChild(option);
        });

        select.value = selectedProjectKey || "auto";

        select.addEventListener("change", async () => {
            selectedProjectKey = select.value;
            await gmSet(PROJECT_KEY, selectedProjectKey);
            toast(`Project: ${PROJECTS[selectedProjectKey]?.name || selectedProjectKey}`);
            await updateStatus();
        });

        wrapper.appendChild(label);
        wrapper.appendChild(select);
        return wrapper;
    }

    function buildVisualReview(payload) {
        const content = payload?.content || "";

        return [
            makeHeader(payload),
            "",
            "你是 UI / UX 視覺檢查專家。",
            "",
            "請只針對 UI / 截圖 / 視覺問題分析，不要直接重寫程式碼。",
            "請同時參考上方 Project_Context 的技術棧、Critical_Rules 與 Docs_Targets。",
            "",
            "請輸出：",
            "1. 哪個 icon / label / spacing / font / alignment 有問題",
            "2. 可能是哪個 layout / style / setText / widget 建立邏輯造成",
            "3. 需要工程師檢查的檔案或函式",
            "4. 最小修正策略",
            "5. 可能 regression 風險",
            "",
            "內容：",
            "```text",
            content,
            "```"
        ].join("\n");
    }

    function buildCodeReview(payload) {
        const content = payload?.content || "";

        return [
            makeHeader(payload),
            "",
            "你是嚴格的 code reviewer。",
            "",
            "請針對以下內容做攻擊性 review，並套用上方 Project_Context 的專案禁忌與測試指令：",
            "1. 找出 bug / regression 風險",
            "2. 找出 thread-safety / encoding / Windows path / file I/O 風險",
            "3. 不要重寫整個專案",
            "4. 只提出最小修改建議",
            "5. 若提供 code，必須提供完整檔案，不要片段",
            "",
            "內容：",
            "```text",
            content,
            "```"
        ].join("\n");
    }

    function buildCursorFix(payload) {
        const content = payload?.content || "";
        const header = makeHeader(payload);

        return [
            header,
            header ? "" : "",
            "請根據以下內容修正目前 Cursor 專案。",
            "",
            "要求：",
            "1. 只做最小必要修改。",
            "2. 原本可用功能不可被改壞。",
            "3. 不可提供簡化版、閹割版、回退版。",
            "4. 若需要改程式碼，請以目前專案完整檔案為基準，提供完整可覆蓋版本。",
            "5. 請列出修改檔案、測試方式與可能 regression 風險。",
            "",
            "內容：",
            "```text",
            content,
            "```"
        ].filter((line) => line !== null && line !== undefined).join("\n");
    }


    function buildRule(payload) {
        const content = payload?.content || "";

        return [
            makeHeader(payload),
            "",
            "請把以下多模型討論結論整理成 Cursor Project Rule，並納入上方 Project_Context 的專案路徑、技術棧、禁忌與測試方式。",
            "",
            "輸出格式必須適合存成 .cursor/rules/*.mdc。",
            "",
            "必須包含：",
            "1. Rule title",
            "2. Last_Updated",
            "3. Fix_Reason",
            "4. Source",
            "5. Rules 條列",
            "",
            "要求：",
            "- 規則要具體、可執行",
            "- 要避免模型重寫整個專案",
            "- 要強調完整檔案輸出",
            "- 要保留既有功能",
            "",
            "討論結論：",
            "```text",
            content,
            "```"
        ].join("\n");
    }

    function buildOneNotePrompt(payload) {
        const content = payload?.content || "";

        return [
            makeHeader(payload),
            "",
            "請把以下內容整理成「可直接貼到 OneNote / Notion / Markdown」的決策筆記。請同時納入上方 Project_Context，尤其是專案路徑、不可破壞原則、測試指令與 docs 同步位置。",
            "",
            "整理原則：",
            "1. 不要保留廢話。",
            "2. 不要逐字摘要，請整理成可執行筆記。",
            "3. 保留最終結論、具體步驟、風險、待辦。",
            "4. 如果是專案內容，請補上可同步到 README.md / docs 的版本。",
            "5. 如果有指令、Prompt、Git commit、測試步驟，請用 code block 保留。",
            "6. 如果內容有多個模型意見，請標記來源：ChatGPT / Gemini / DeepSeek / Claude / Perplexity / 我的最終決策。",
            "7. 若資訊不足，請列在「未確認風險」。",
            "",
            "輸出格式必須如下：",
            "",
            "# 主題",
            "",
            "## 1. 最終結論",
            "-",
            "",
            "## 2. 背景",
            "-",
            "",
            "## 3. 適用情境",
            "-",
            "",
            "## 4. 可執行步驟",
            "1.",
            "2.",
            "3.",
            "",
            "## 5. 不可破壞原則 / 保留原則",
            "-",
            "",
            "## 6. 指令 / Prompt / Git Commit / 測試步驟",
            "```text",
            "",
            "```",
            "",
            "## 7. 風險與注意事項",
            "-",
            "",
            "## 8. 下一步待辦",
            "- [ ]",
            "- [ ]",
            "",
            "## 9. 可同步到 README / docs 的內容",
            "-",
            "",
            "## 10. 來源",
            "- Source:",
            "- Date:",
            "- AI:",
            "",
            "原始內容：",
            "```text",
            content,
            "```"
        ].join("\\n");
    }


    function isBridgeOrNonContentElement(element) {
        if (!element || !element.closest) return true;

        if (
            element.closest(`#${PANEL_ID}`) ||
            element.closest(`#${BUBBLE_ID}`) ||
            element.closest("#ai-prompt-bridge-startup-probe") ||
            element.closest("textarea,input,select,form,nav,aside,header,footer")
        ) {
            return true;
        }

        const text = normalizeText(element.innerText || element.textContent || "");
        if (!text) return true;

        const lower = text.toLowerCase();
        const noisy = [
            "ai prompt bridge",
            "project context",
            "alt+c",
            "alt+v",
            "alt+n",
            "alt+w",
            "chatgpt 可能會出錯",
            "想問什麼都可以",
            "new chat",
            "search chats",
            "聊天紀錄",
            "專案"
        ];

        return noisy.some((token) => lower.includes(token)) && text.length < 600;
    }

    function isVisibleElement(element) {
        if (!element || !element.getBoundingClientRect) return false;
        const rect = element.getBoundingClientRect();
        if (rect.width <= 0 || rect.height <= 0) return false;

        const style = window.getComputedStyle ? window.getComputedStyle(element) : null;
        if (style && (style.display === "none" || style.visibility === "hidden" || style.opacity === "0")) {
            return false;
        }

        return rect.bottom > 0 && rect.top < window.innerHeight;
    }

    function isPartialAltWFragmentText(text) {
        const t = cleanExportMultiline(text || "");
        if (!t) return true;

        // Known failure mode: range fallback grabs only the visible bottom fragment (~465 chars)
        // and misses the code/plaintext block in the middle of the answer.
        if (
            t.length >= 250 &&
            t.length <= 800 &&
            /Coomer 能讓「沒有訂閱的人看到內容」/.test(t) &&
            /另外通常還會有幾層/.test(t) &&
            !/Contributor\s*A/.test(t) &&
            !/Importer/.test(t)
        ) {
            return true;
        }

        return false;
    }

    function isBadAltWExportText(text) {
        const t = cleanExportMultiline(text || "");
        if (!t) return true;
        if (isPartialAltWFragmentText(t)) return true;

        // These are known stale composer / old-session leak markers from the broken v1.51/v1.52 path.
        const staleMarkers = [
            "下一版我已經先做成 v5.2 Stable UI",
            "下一版 2.coomer.su 無法使用",
            "2.coomer.su 無法使用",
            "處理時間為 11s",
            "今天 上午1:53",
            "新增至專案來源",
            "回應欠佳",
            "1.下一版 2.coomer.su 無法使用",
            "下一版 2.coomer.su 無法使用",
            "2.coomer.su 無法使用,找類似網站"
        ];

        if (staleMarkers.some((marker) => t.includes(marker))) return true;

        // Alt+W is single answer. Do not allow likely full-session exports.
        if (t.length > 12000) return true;

        return false;
    }

    // v1.87: A proven single DIL response is not a whole session just because
    // it quotes an earlier conversation or contains legacy stale-marker strings.
    function isVerifiedSingleDilAnswer(target) {
        if (target?.source !== 'dil-whole-response') return false;
        const root = target.sourceRoot;
        const main = document.querySelector('main');
        if (!root || !main || !main.contains(root) ||
            !root.matches?.('[class*="DilResponseRoot"]')) return false;
        if (root.closest?.(`#${PANEL_ID},#${BUBBLE_ID}`)) return false;
        if (root.querySelector?.('form,textarea,input,[data-testid*="composer"]')) return false;
        if (root.querySelectorAll?.('[class*="DilResponseRoot"]').length) return false;
        if (root.querySelector?.('[data-message-author-role="user"],[data-testid*="user-message"],'+
            '[class*="UserMessage"],[class*="UserBubble"],[class*="user-message"]')) return false;
        if (root.querySelectorAll?.('[data-message-author-role="assistant"],'+
            '[data-testid*="assistant-message"],[data-testid*="conversation-turn"]').length > 1) return false;
        if (!target.element?.getAttribute?.('data-ai-prompt-bridge-single-answer')) return false;
        return true;
    }

    function isLikelyWholeSessionElement(element) {
        if (!element || !element.querySelectorAll) return true;

        if (element.getAttribute?.("data-ai-prompt-bridge-fallback")) return false;
        if (element.getAttribute?.("data-ai-prompt-bridge-single-answer")) return false;

        if (element === document.body || element === document.documentElement) return true;
        if (element.matches?.("main,[role='main']")) return true;

        const roleNodes = element.querySelectorAll("[data-message-author-role]");
        if (roleNodes.length > 1) return true;

        const turnNodes = element.querySelectorAll("[data-testid*='conversation-turn'], article");
        if (turnNodes.length > 3) return true;

        const text = normalizeText(element.innerText || element.textContent || "");
        if (!text) return true;

        // Alt+W is single-answer only. Extremely large containers are almost always a session/root.
        if (text.length > 8000) return true;

        const repeatedAssistant = (text.match(/Assistant|ChatGPT|Gemini|Claude|User|使用者|你說：/g) || []).length;
        if (text.length > 2500 && repeatedAssistant >= 4) return true;

        return false;
    }

    function getSingleAnswerTextLength(element) {
        return normalizeText(element?.innerText || element?.textContent || "").length;
    }

    function makeElementFromText(text, label = "AI Answer") {
        const wrapper = document.createElement("div");
        wrapper.setAttribute("data-ai-prompt-bridge-fallback", "text");
        const pre = document.createElement("div");
        pre.style.whiteSpace = "pre-wrap";
        pre.textContent = cleanExportText(text);
        wrapper.appendChild(pre);
        return wrapper;
    }


    function getVisibleContentFallbackElement() {
        const roots = [
            document.querySelector("main"),
            document.querySelector('[role="main"]')
        ].filter(Boolean);

        const selectors = [
            '[data-message-author-role="assistant"]',
            '[data-message-author-role="assistant"] .markdown',
            ".markdown",
            ".prose",
            "article",
            "section"
        ];

        const candidates = [];
        const seen = new Set();

        roots.forEach((root) => {
            selectors.forEach((selector) => {
                try {
                    root.querySelectorAll(selector).forEach((element) => {
                        if (seen.has(element)) return;
                        seen.add(element);

                        if (!isVisibleElement(element) || isBridgeOrNonContentElement(element)) return;
                        if (isLikelyWholeSessionElement(element)) return;

                        const text = normalizeText(element.innerText || element.textContent || "");
                        if (text.length < 20 || text.length > 8000) return;

                        const rect = element.getBoundingClientRect();
                        const containsComposer =
                            element.querySelector("textarea,input,[contenteditable='true']") ||
                            text.includes("想問什麼都可以") ||
                            text.includes("問問 ChatGPT");

                        if (containsComposer) return;

                        candidates.push({
                            element,
                            textLength: text.length,
                            bottom: rect.bottom,
                            top: rect.top,
                            isAssistant: element.matches?.('[data-message-author-role="assistant"]') ? 1 : 0,
                            isMarkdown: element.matches?.(".markdown,.prose") ? 1 : 0
                        });
                    });
                } catch (error) {
                    console.warn("[AI Prompt Bridge] fallback selector failed", selector, error);
                }
            });
        });

        if (candidates.length === 0) {
            return null;
        }

        candidates.sort((a, b) => {
            const scoreA =
                a.isAssistant * 100000 +
                a.isMarkdown * 50000 +
                a.bottom +
                Math.min(a.textLength, 2000) -
                (a.textLength > 4000 ? 20000 : 0);
            const scoreB =
                b.isAssistant * 100000 +
                b.isMarkdown * 50000 +
                b.bottom +
                Math.min(b.textLength, 2000) -
                (b.textLength > 4000 ? 20000 : 0);
            return scoreA - scoreB;
        });

        return candidates[candidates.length - 1].element;
    }

    function getVisibleSingleAnswerTextFallbackElement() {
        // Last-resort fallback for Alt+W only.
        // It collects visible text blocks from the current viewport instead of copying a whole session/root.
        const root = document.querySelector("main") || document.querySelector('[role="main"]');
        if (!root) return null;

        const selectors = [
            "p",
            "li",
            "h1",
            "h2",
            "h3",
            "h4",
            "blockquote",
            "pre",
            "code",
            "table",
            "[data-testid*='message'] p",
            "[data-message-author-role='assistant'] p"
        ];

        const blocks = [];
        const seen = new Set();

        selectors.forEach((selector) => {
            try {
                root.querySelectorAll(selector).forEach((element) => {
                    if (seen.has(element)) return;
                    seen.add(element);

                    if (!isVisibleElement(element) || isBridgeOrNonContentElement(element)) return;
                    if (element.closest("textarea,input,select,form,nav,aside,header,footer")) return;

                    const text = normalizeText(element.innerText || element.textContent || "");
                    if (text.length < 2 || text.length > 3000) return;
                    if (
                        text.includes("想問什麼都可以") ||
                        text.includes("問問 ChatGPT") ||
                        text.includes("ChatGPT 可能會出錯")
                    ) {
                        return;
                    }

                    const rect = element.getBoundingClientRect();
                    // Keep only content actually near/current viewport. This prevents session-wide copy.
                    if (rect.bottom < 0 || rect.top > window.innerHeight) return;

                    blocks.push({
                        text,
                        top: rect.top,
                        bottom: rect.bottom,
                        element
                    });
                });
            } catch (error) {
                console.warn("[AI Prompt Bridge] visible text fallback selector failed", selector, error);
            }
        });

        if (blocks.length === 0) return null;

        blocks.sort((a, b) => a.top - b.top);

        // Prefer content in the lower/current reading area, but cap total text.
        const visible = blocks
            .filter((block) => block.bottom > 80 && block.top < window.innerHeight - 80)
            .slice(-18);

        const chosen = visible.length ? visible : blocks.slice(-12);
        let text = chosen.map((block) => block.text).join("\n\n");
        text = normalizeText(text);

        if (!text || text.length < 20) return null;

        // Alt+W must never copy a huge session.
        if (text.length > 5000) {
            text = text.slice(-5000);
        }

        return makeElementFromText(text, "Visible AI Answer");
    }


    function cleanExportText(text) {
        let value = safeText(text)
            .replace(/\r\n/g, "\n")
            .replace(/\u00a0/g, " ");

        const noisyExact = new Set([
            "Visible AI Answer",
            "AI Answer",
            "ChatGPT 說",
            "ChatGPT說",
            "純文字",
            "啟用自動換行",
            "自動換行",
            "Plain text",
            "Wrap text",
            "複製",
            "編輯",
            "分享",
            "更多",
            "資料來源",
            "最新回覆",
            "回覆",
            "已複製",
            "正在載入較早的訊息…",
            "正在載入較早的訊息...",
            "轉為寫作區塊",
            "ChatGPT 可能會出錯。請查證重要資訊。",
            "ChatGPT 可能會出錯，請查證重要資訊。"
        ]);

        const noisyPatterns = [
            /^ChatGPT\s*(說|said)\s*[:：]?$/i,
            /^你說\s*[:：]?$/,
            /^(copy|copied|edit|share|more|regenerate|read aloud)$/i,
            /^Alt\+[A-Za-z]/,
            /^啟用.*自動換行$/,
            /^純文字$/,
            /^```$/,
            /^`{1,3}$/,
            /^已思考\s*\d+\s*s$/i,
            /^已思考\s*\d+\s*秒$/,
            /^思考\s*\d+\s*s$/i,
            /^\d{4}年\d{1,2}月\d{1,2}日\s*(上午|下午)?\s*\d{1,2}:\d{2}$/,
            /^\d{1,2}月\d{1,2}日週[一二三四五六日天]\s*(上午|下午)\d{1,2}:\d{2}$/
        ];

        const lines = value.split("\n")
            .map((line) => line.trim())
            .filter((line) => {
                if (!line) return false;
                if (noisyExact.has(line)) return false;
                if (noisyPatterns.some((pattern) => pattern.test(line))) return false;
                return true;
            });

        return normalizeText(lines.join("\n"));
    }

    function cleanExportLine(line) {
        const raw = safeText(line).replace(/\u00a0/g, " ").trim();
        if (!raw) return "";

        const noisyExact = new Set([
            "Visible AI Answer",
            "AI Answer",
            "ChatGPT 說",
            "ChatGPT說",
            "純文字",
            "啟用自動換行",
            "自動換行",
            "Plain text",
            "Wrap text",
            "複製",
            "編輯",
            "分享",
            "更多",
            "資料來源",
            "最新回覆",
            "回覆",
            "已複製",
            "正在載入較早的訊息…",
            "正在載入較早的訊息...",
            "轉為寫作區塊",
            "ChatGPT 可能會出錯。請查證重要資訊。",
            "ChatGPT 可能會出錯，請查證重要資訊。"
        ]);

        const noisyPatterns = [
            /^ChatGPT\s*(說|said)\s*[:：]?$/i,
            /^你說\s*[:：]?$/,
            /^(copy|copied|edit|share|more|regenerate|read aloud)$/i,
            /^Alt\+[A-Za-z]/,
            /^啟用.*自動換行$/,
            /^純文字$/,
            /^```$/,
            /^`{1,3}$/,
            /^已思考\s*\d+\s*s$/i,
            /^已思考\s*\d+\s*秒$/,
            /^思考\s*\d+\s*s$/i,
            /^\d{4}年\d{1,2}月\d{1,2}日\s*(上午|下午)?\s*\d{1,2}:\d{2}$/,
            /^\d{1,2}月\d{1,2}日週[一二三四五六日天]\s*(上午|下午)\d{1,2}:\d{2}$/
        ];

        if (noisyExact.has(raw)) return "";
        if (noisyPatterns.some((pattern) => pattern.test(raw))) return "";
        return raw.replace(/[ \t]+/g, " ");
    }

    function cleanExportMultiline(text) {
        const lines = safeText(text)
            .replace(/\r\n/g, "\n")
            .replace(/\u00a0/g, " ")
            .split("\n")
            .map((line) => cleanExportLine(line))
            .filter(Boolean);

        // Collapse excessive blank/duplicate UI lines but keep real paragraph boundaries.
        return lines.join("\n").trim();
    }


    function isNoisyAutoCopyBlockText(text) {
        const t = cleanExportText(text);
        if (!t) return true;

        const exact = new Set([
            "Visible AI Answer",
            "AI Answer",
            "ChatGPT 說",
            "ChatGPT說",
            "純文字",
            "啟用自動換行",
            "自動換行",
            "Plain text",
            "Wrap text",
            "複製",
            "編輯",
            "分享",
            "更多",
            "資料來源",
            "最新回覆"
        ]);

        if (exact.has(t)) return true;
        if (/^ChatGPT\s*(說|said)\s*[:：]?$/i.test(t)) return true;
        if (/^```/.test(t)) return true;
        if (/^(copy|copied|edit|share|more|regenerate|read aloud)$/i.test(t)) return true;
        return false;
    }

    function getPrimaryContentRoot(container) {
        if (!container || !container.querySelector) return container;

        const roots = Array.from(container.querySelectorAll(".markdown,.prose,[class*='markdown'],[class*='prose']"))
            .filter((node) => {
                const text = cleanExportText(node.innerText || node.textContent || "");
                return text.length >= 10 && isVisibleElement(node);
            });

        if (roots.length > 0) {
            roots.sort((a, b) => {
                const ar = a.getBoundingClientRect();
                const br = b.getBoundingClientRect();
                return ar.top - br.top;
            });
            return roots[roots.length - 1];
        }

        return container;
    }


    function getVisibleRatio(element) {
        if (!element || !element.getBoundingClientRect) return 0;
        const rect = element.getBoundingClientRect();
        if (rect.width <= 0 || rect.height <= 0) return 0;
        const top = Math.max(rect.top, 0);
        const bottom = Math.min(rect.bottom, window.innerHeight);
        const visibleHeight = Math.max(0, bottom - top);
        return visibleHeight / Math.max(1, rect.height);
    }

    function findAssistantTurnContainerFromChild(element) {
        if (!element || !element.closest) return null;

        const roleContainer = element.closest('[data-message-author-role="assistant"]');
        if (roleContainer) return roleContainer;

        const candidates = [
            element.closest("article"),
            element.closest('[data-testid*="conversation-turn"]'),
            element.closest('[data-testid*="assistant"]'),
            element.closest('[class*="group\\/conversation-turn"]'),
            element.closest('[class*="conversation-turn"]')
        ].filter(Boolean);

        for (const candidate of candidates) {
            const text = cleanExportMultiline(candidate.innerText || candidate.textContent || "");
            if (!text || text.length < 20) continue;
            if (candidate.querySelector?.("textarea,input,[contenteditable='true']")) continue;
            if (candidate.closest?.(`#${PANEL_ID},#${BUBBLE_ID},#ai-prompt-bridge-startup-probe`)) continue;
            return candidate;
        }

        return null;
    }

    function getBestAssistantContentRoot(turnContainer) {
        if (!turnContainer) return null;

        const roots = [];
        const selectors = [
            ".markdown",
            ".prose",
            "[class*='markdown']",
            "[class*='prose']",
            "[data-message-author-role='assistant']"
        ];

        selectors.forEach((selector) => {
            try {
                turnContainer.querySelectorAll(selector).forEach((node) => {
                    const text = cleanExportMultiline(node.innerText || node.textContent || "");
                    const hasRich = Boolean(node.querySelector?.("p,li,ol,ul,blockquote,table,pre,code,img"));
                    if ((text && text.length >= 20) || hasRich) {
                        roots.push({ node, score: text.length + (hasRich ? 10000 : 0) });
                    }
                });
            } catch (_) {}
        });

        if (roots.length) {
            roots.sort((a, b) => a.score - b.score);
            return roots[roots.length - 1].node;
        }

        return turnContainer;
    }

    function isTooSmallLatestAnswerElement(element) {
        if (!element) return true;
        const text = cleanExportMultiline(element.innerText || element.textContent || "");
        if (!text) return true;
        const tag = element.tagName ? element.tagName.toLowerCase() : "";
        if (text.length < 80) return true;
        if (["pre", "code", "p", "li"].includes(tag) && text.length < 300) return true;
        return false;
    }


    function scoreLatestAssistantCandidate(element) {
        if (!element || !element.getBoundingClientRect) return -1;
        if (!isVisibleElement(element) || isBridgeOrNonContentElement(element)) return -1;
        if (element === document.body || element === document.documentElement) return -1;
        if (element.matches?.("main,[role='main']")) return -1;

        const nestedRoles = element.querySelectorAll?.("[data-message-author-role]") || [];
        if (nestedRoles.length > 1) return -1;

        const root = getPrimaryContentRoot(element);
        const text = cleanExportText(root.innerText || root.textContent || "");
        const hasImage = Boolean(root.querySelector?.("img"));
        if (text.length < 10 && !hasImage) return -1;
        if (text.length > 60000) return -1;

        const rect = element.getBoundingClientRect();
        const roleScore = element.matches?.('[data-message-author-role="assistant"]') ? 1000000 : 0;
        const markdownScore = root !== element ? 100000 : 0;
        const bottomScore = rect.bottom;
        const lengthScore = Math.min(text.length, 8000);

        return roleScore + markdownScore + bottomScore + lengthScore;
    }

    function getLatestUserBubbleBoundaryTop() {
        const main = document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
        if (!main) return null;

        const candidates = [];

        const addCandidate = (element, roleSource = "") => {
            if (!element || !element.getBoundingClientRect) return;
            if (isInsideExportNoise(element)) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            if (!text || text.length < 2 || text.length > 3000) return;

            const rect = element.getBoundingClientRect();
            if (rect.width <= 0 || rect.height <= 0) return;

            candidates.push({
                element,
                text,
                top: rect.top + window.scrollY,
                bottom: rect.bottom + window.scrollY,
                left: rect.left,
                score: (roleSource ? 100000 : 0) + rect.left + Math.min(text.length, 1000)
            });
        };

        try {
            main.querySelectorAll('[data-message-author-role="user"]').forEach((element) => {
                addCandidate(element, "role");
            });
        } catch (_) {}

        // New ChatGPT layouts often render the user prompt as a right-side bubble without stable role attrs.
        try {
            main.querySelectorAll("div,p").forEach((element) => {
                if (!isUserBubbleLike(element)) return;

                // Prefer compact bubble node instead of huge parent.
                const parent = element.parentElement;
                if (parent && isUserBubbleLike(parent)) return;

                addCandidate(element, "bubble");
            });
        } catch (_) {}

        if (!candidates.length) return null;

        candidates.sort((a, b) => a.bottom - b.bottom || a.score - b.score);
        return candidates[candidates.length - 1].bottom;
    }

    function buildAssistantStructuredElementAfterTop(boundaryTop) {
        const main = document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
        if (!main || boundaryTop === null || boundaryTop === undefined) return null;

        const selector = [
            "h1", "h2", "h3", "h4",
            "p",
            "ol", "ul",
            "blockquote",
            "table",
            "pre"
        ].join(",");

        // Find the next user bubble after this boundary, so Alt+W never leaks into later turns.
        let nextUserTop = Infinity;
        try {
            main.querySelectorAll('[data-message-author-role="user"], div, p').forEach((node) => {
                if (!isUserBubbleLike(node)) return;
                const rect = node.getBoundingClientRect();
                const top = rect.top + window.scrollY;
                if (top > boundaryTop + 2 && top < nextUserTop) {
                    nextUserTop = top;
                }
            });
        } catch (_) {}

        const items = [];
        const seen = new Set();

        Array.from(main.querySelectorAll(selector)).forEach((element) => {
            if (seen.has(element)) return;
            seen.add(element);

            if (!isLayoutVisibleEnough(element)) return;
            if (isInsideExportNoise(element)) return;
            if (isUserBubbleLike(element)) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            if (top <= boundaryTop - 2) return;
            if (top >= nextUserTop - 2) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            const hasMedia = Boolean(element.querySelector("img,table,pre,code"));
            if ((!text || text.length < 2) && !hasMedia) return;
            if (isNoisyAutoCopyBlockText(text)) return;

            if (element.closest?.('[data-testid*="composer"], form, textarea, input, [contenteditable="true"]')) return;

            items.push({ element, top, left: rect.left, text });
        });

        if (!items.length) return null;

        items.sort((a, b) => a.top - b.top || a.left - b.left);

        const selectedSet = new Set(items.map((item) => item.element));
        const wrapper = document.createElement("div");
        let count = 0;

        items.forEach((item) => {
            if (shouldSkipNestedStructuredBlock(item.element, selectedSet)) return;

            const cloned = cleanRichClone(item.element);
            absolutizeImageSources(cloned);
            cleanOfficeExportElement(cloned);
            normalizeOfficeLayoutStyles(cloned);
            wrapper.appendChild(cloned);
            count += 1;
        });

        const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!count || !text || text.length < 20) return null;

        wrapper.setAttribute("data-ai-prompt-bridge-altw-structured", "1");
        return wrapper;
    }

    function getLatestOfficialAssistantElement() {
        try {
            const nodes = Array.from(document.querySelectorAll('[data-message-author-role="assistant"]'));
            if (!nodes.length) return null;

            const latest = nodes[nodes.length - 1];
            const root = latest; // entire latest assistant message, not its largest/last Markdown subsection

            const clone = cleanRichClone(root);
            absolutizeImageSources(clone);
            cleanOfficeExportElement(clone);
            normalizeOfficeLayoutStyles(clone);

            const text = cleanExportMultiline(clone.innerText || clone.textContent || "");
            if (!text || text.length < 20) return null;

            const wrapper = document.createElement("div");
            wrapper.setAttribute("data-ai-prompt-bridge-altw-structured", "1");
            wrapper.appendChild(clone);
            return wrapper;
        } catch (error) {
            console.warn("[AI Prompt Bridge] latest official assistant extraction failed", error);
            return null;
        }
    }


    function getLatestOfficialAssistantElementWholeTurn() {
        try {
            // A single visible ChatGPT answer can have several assistant role nodes.
            // Taking nodes[nodes.length - 1] loses its beginning (observed: only the C workout).
            const all = Array.from(document.querySelectorAll('[data-message-author-role]'));
            let lastUserIndex = -1;
            for (let i = 0; i < all.length; i += 1) {
                if (all[i].getAttribute('data-message-author-role') === 'user') lastUserIndex = i;
            }
            const assistantNodes = all.slice(lastUserIndex + 1)
                .filter((node) => node.getAttribute('data-message-author-role') === 'assistant')
                .filter((node) => !node.closest(`#${PANEL_ID},#${BUBBLE_ID}`));
            if (!assistantNodes.length) return null;

            // Only include the latest exchange; never include older answers or user text.
            const wrapper = document.createElement('div');
            wrapper.setAttribute('data-ai-prompt-bridge-altw-structured', '1');
            wrapper.setAttribute('data-ai-prompt-bridge-altw-turn-parts', String(assistantNodes.length));
            for (const node of assistantNodes) {
                const clone = cleanRichClone(node);
                absolutizeImageSources(clone);
                cleanOfficeExportElement(clone);
                normalizeOfficeLayoutStyles(clone);
                const part = cleanExportMultiline(clone.innerText || clone.textContent || '');
                if (part && part.length >= 2) wrapper.appendChild(clone);
            }
            const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || '');
            if (!text || text.length < 20) return null;
            return wrapper;
        } catch (error) {
            console.warn('[AI Prompt Bridge] latest official assistant whole-turn extraction failed', error);
            return null;
        }
    }

    function getMainConversationRoot() {
        return document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
    }

    function getComposerTopBoundary() {
        const candidates = [
            document.querySelector('[data-testid*="composer"]'),
            document.querySelector("form textarea")?.closest("form"),
            document.querySelector("textarea")?.closest("form"),
            document.querySelector('[contenteditable="true"]')?.closest("form"),
            document.querySelector("footer")
        ].filter(Boolean);

        const tops = candidates
            .map((node) => {
                try {
                    const rect = node.getBoundingClientRect();
                    if (rect.width <= 0 || rect.height <= 0) return null;
                    return rect.top + window.scrollY;
                } catch (_) {
                    return null;
                }
            })
            .filter((value) => typeof value === "number");

        return tops.length ? Math.min(...tops) : Infinity;
    }

    function getLatestUserPromptBoundaryStrict() {
        const main = getMainConversationRoot();
        if (!main) return null;

        const mainRect = main.getBoundingClientRect();
        const mainLeft = mainRect.left;
        const mainWidth = Math.max(mainRect.width, 1);
        const candidates = [];

        const consider = (element, sourceScore = 0) => {
            if (!element || !element.getBoundingClientRect) return;
            if (isInsideExportNoise(element)) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            if (!text || text.length < 2 || text.length > 4000) return;
            if (isNoisyAutoCopyBlockText(text)) return;

            const rect = element.getBoundingClientRect();
            if (rect.width <= 0 || rect.height <= 0) return;

            const style = window.getComputedStyle ? window.getComputedStyle(element) : null;
            const bg = style?.backgroundColor || "";
            const radius = parseFloat(style?.borderRadius || "0") || 0;

            const centerX = rect.left + rect.width / 2;
            const rightAligned = centerX > mainLeft + mainWidth * 0.58 || rect.left > mainLeft + mainWidth * 0.42;
            const compact = rect.width < mainWidth * 0.82;
            const bubbleStyle =
                radius >= 8 ||
                (!/rgba?\(\s*255\s*,\s*255\s*,\s*255/.test(bg) &&
                 !/rgba?\(\s*0\s*,\s*0\s*,\s*0\s*,\s*0\s*\)/.test(bg) &&
                 bg !== "transparent");

            const roleHit = element.matches?.('[data-message-author-role="user"]') ||
                element.closest?.('[data-message-author-role="user"]');

            if (!roleHit && !(rightAligned && compact && bubbleStyle)) return;

            // Reject assistant code blocks / answer body that happen to be tinted.
            if (element.closest?.('[data-message-author-role="assistant"]')) return;
            if (element.querySelector?.("pre,code,table,ul,ol,blockquote") && !roleHit) return;

            candidates.push({
                element,
                text,
                top: rect.top + window.scrollY,
                bottom: rect.bottom + window.scrollY,
                area: rect.width * rect.height,
                sourceScore: roleHit ? 100000 : sourceScore
            });
        };

        try {
            main.querySelectorAll('[data-message-author-role="user"]').forEach((node) => consider(node, 100000));
        } catch (_) {}

        try {
            main.querySelectorAll("div,p,article").forEach((node) => consider(node, 0));
        } catch (_) {}

        if (!candidates.length) return null;

        // Prefer the lowest prompt; for nested duplicates prefer compact/smaller area.
        candidates.sort((a, b) => {
            if (Math.abs(a.bottom - b.bottom) > 4) return a.bottom - b.bottom;
            return (b.sourceScore - a.sourceScore) || (b.area - a.area);
        });

        const latest = candidates[candidates.length - 1];
        return {
            top: latest.top,
            bottom: latest.bottom,
            text: latest.text,
            element: latest.element
        };
    }

    function getNextUserBoundaryAfter(startBottom) {
        const main = getMainConversationRoot();
        if (!main || startBottom === null || startBottom === undefined) return Infinity;

        const items = [];

        const consider = (element) => {
            if (!element || !element.getBoundingClientRect) return;
            if (isInsideExportNoise(element)) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            if (!text || text.length < 2 || text.length > 4000) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            if (top <= startBottom + 2) return;

            if (element.matches?.('[data-message-author-role="user"]') || element.closest?.('[data-message-author-role="user"]') || isUserBubbleLike(element)) {
                items.push(top);
            }
        };

        try {
            main.querySelectorAll('[data-message-author-role="user"], div,p,article').forEach(consider);
        } catch (_) {}

        return items.length ? Math.min(...items) : Infinity;
    }

    function buildLatestAnswerFromStrictRange() {
        const boundary = getLatestUserPromptBoundaryStrict();
        if (!boundary) return null;

        const main = getMainConversationRoot();
        if (!main) return null;

        const composerTop = getComposerTopBoundary();
        const nextUserTop = getNextUserBoundaryAfter(boundary.bottom);
        const stopTop = Math.min(composerTop, nextUserTop);

        const selector = [
            "h1", "h2", "h3", "h4",
            "p",
            "ol", "ul",
            "blockquote",
            "table",
            "pre"
        ].join(",");

        const candidates = [];
        const seen = new Set();

        Array.from(main.querySelectorAll(selector)).forEach((element) => {
            if (seen.has(element)) return;
            seen.add(element);

            if (!isLayoutVisibleEnough(element)) return;
            if (isInsideExportNoise(element)) return;
            if (isUserBubbleLike(element)) return;
            if (element.closest?.('[data-message-author-role="user"]')) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            if (top <= boundary.bottom + 2) return;
            if (top >= stopTop - 2) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            const hasMedia = Boolean(element.querySelector("img,table,pre,code"));
            if ((!text || text.length < 2) && !hasMedia) return;
            if (isNoisyAutoCopyBlockText(text)) return;
            if (element.closest?.('[data-testid*="composer"], form, textarea, input, [contenteditable="true"]')) return;

            candidates.push({ element, top, left: rect.left, text });
        });

        if (!candidates.length) return null;

        candidates.sort((a, b) => a.top - b.top || a.left - b.left);

        const selectedSet = new Set(candidates.map((item) => item.element));
        const wrapper = document.createElement("div");
        wrapper.setAttribute("data-ai-prompt-bridge-altw-structured", "1");
        wrapper.setAttribute("data-ai-prompt-bridge-range-boundary", boundary.text.slice(0, 80));

        let count = 0;
        candidates.forEach((item) => {
            if (shouldSkipNestedStructuredBlock(item.element, selectedSet)) return;
            const cloned = cleanRichClone(item.element);
            absolutizeImageSources(cloned);
            cleanOfficeExportElement(cloned);
            normalizeOfficeLayoutStyles(cloned);
            wrapper.appendChild(cloned);
            count += 1;
        });

        const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!count || !text || text.length < 20) return null;

        return wrapper;
    }


    function getLatestAssistantToolbarBoundary() {
        const main = getMainConversationRoot();
        if (!main) return null;

        const composerTop = getComposerTopBoundary();
        const candidates = [];
        const seen = new Set();

        const consider = (element) => {
            if (!element || seen.has(element) || !element.getBoundingClientRect) return;
            seen.add(element);

            if (isInsideExportNoise(element)) return;
            if (element.closest?.("pre,code,table")) return;

            const buttons = Array.from(element.querySelectorAll?.("button,[role='button']") || []);
            if (buttons.length < 3) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            // Assistant action toolbar should be mostly icons, not content.
            if (text.length > 80) return;

            const rect = element.getBoundingClientRect();
            if (rect.width <= 0 || rect.height <= 0) return;

            const top = rect.top + window.scrollY;
            const bottom = rect.bottom + window.scrollY;
            if (top >= composerTop - 2) return;

            // Must be below some meaningful assistant text/pre.
            const hasMeaningfulBefore = Array.from(main.querySelectorAll("p,ol,ul,blockquote,table,pre,h1,h2,h3,h4"))
                .some((node) => {
                    if (!node.getBoundingClientRect || isInsideExportNoise(node) || isUserBubbleLike(node)) return false;
                    const r = node.getBoundingClientRect();
                    const nodeBottom = r.bottom + window.scrollY;
                    if (nodeBottom >= top - 2) return false;
                    const t = cleanExportMultiline(node.innerText || node.textContent || "");
                    return t.length >= 2 || node.querySelector?.("img,table,pre,code");
                });
            if (!hasMeaningfulBefore) return;

            candidates.push({ element, top, bottom, buttonCount: buttons.length });
        };

        try {
            main.querySelectorAll("div").forEach((div) => {
                consider(div);
                // Parent row sometimes owns the visual toolbar while children own buttons.
                if (div.parentElement) consider(div.parentElement);
            });
        } catch (_) {}

        if (!candidates.length) return null;

        // Choose the lowest toolbar before composer.
        candidates.sort((a, b) => a.top - b.top || a.buttonCount - b.buttonCount);
        const latest = candidates[candidates.length - 1];

        return {
            top: latest.top,
            bottom: latest.bottom,
            element: latest.element
        };
    }

    function getLatestUserBoundaryBefore(topLimit) {
        const main = getMainConversationRoot();
        if (!main) return null;

        const mainRect = main.getBoundingClientRect();
        const mainLeft = mainRect.left;
        const mainWidth = Math.max(mainRect.width, 1);
        const candidates = [];
        const seen = new Set();

        const consider = (element, sourceScore = 0) => {
            if (!element || seen.has(element) || !element.getBoundingClientRect) return;
            seen.add(element);

            if (isInsideExportNoise(element)) return;
            if (element.closest?.('[data-message-author-role="assistant"]')) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            if (!text || text.length < 2 || text.length > 3000) return;
            if (isNoisyAutoCopyBlockText(text)) return;

            const rect = element.getBoundingClientRect();
            if (rect.width <= 0 || rect.height <= 0) return;

            const top = rect.top + window.scrollY;
            const bottom = rect.bottom + window.scrollY;
            if (bottom >= topLimit - 2) return;

            const centerX = rect.left + rect.width / 2;
            const rightAligned =
                centerX > mainLeft + mainWidth * 0.56 ||
                rect.left > mainLeft + mainWidth * 0.42 ||
                rect.right > mainLeft + mainWidth * 0.78;

            const compact = rect.width < mainWidth * 0.88;
            const roleHit = element.matches?.('[data-message-author-role="user"]') ||
                element.closest?.('[data-message-author-role="user"]');

            if (!roleHit && !(rightAligned && compact)) return;

            // Avoid selecting parent containers that include previous assistant toolbars/content.
            if (element.querySelector?.("pre,code,table,ol,ul,blockquote") && !roleHit) return;

            candidates.push({
                element,
                text,
                top,
                bottom,
                area: rect.width * rect.height,
                score: (roleHit ? 100000 : sourceScore) + bottom
            });
        };

        try {
            main.querySelectorAll('[data-message-author-role="user"]').forEach((node) => consider(node, 100000));
        } catch (_) {}

        try {
            main.querySelectorAll("div,p,article").forEach((node) => consider(node, 0));
        } catch (_) {}

        if (!candidates.length) return null;

        candidates.sort((a, b) => {
            if (Math.abs(a.bottom - b.bottom) > 4) return a.bottom - b.bottom;
            return (a.area - b.area) || (a.score - b.score);
        });

        const latest = candidates[candidates.length - 1];
        return {
            top: latest.top,
            bottom: latest.bottom,
            text: latest.text,
            element: latest.element
        };
    }

    function buildLatestAnswerFromToolbarRange() {
        const toolbar = getLatestAssistantToolbarBoundary();
        if (!toolbar) return null;

        const userBoundary = getLatestUserBoundaryBefore(toolbar.top);
        if (!userBoundary) return null;

        const main = getMainConversationRoot();
        if (!main) return null;

        const selector = [
            "h1", "h2", "h3", "h4",
            "p",
            "ol", "ul",
            "blockquote",
            "table",
            "pre"
        ].join(",");

        const candidates = [];
        const seen = new Set();

        Array.from(main.querySelectorAll(selector)).forEach((element) => {
            if (seen.has(element)) return;
            seen.add(element);

            if (!isLayoutVisibleEnough(element)) return;
            if (isInsideExportNoise(element)) return;
            if (isUserBubbleLike(element)) return;
            if (element.closest?.('[data-message-author-role="user"]')) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            const bottom = rect.bottom + window.scrollY;

            // Strict answer range: after latest user prompt, before latest assistant toolbar.
            if (top <= userBoundary.bottom + 1) return;
            if (top >= toolbar.top - 1) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            const hasMedia = Boolean(element.querySelector("img,table,pre,code"));
            if ((!text || text.length < 2) && !hasMedia) return;
            if (isNoisyAutoCopyBlockText(text)) return;

            if (element.closest?.('[data-testid*="composer"], form, textarea, input, [contenteditable="true"]')) return;

            candidates.push({ element, top, bottom, left: rect.left, text });
        });

        if (!candidates.length) return null;

        candidates.sort((a, b) => a.top - b.top || a.left - b.left);

        const selectedSet = new Set(candidates.map((item) => item.element));
        const wrapper = document.createElement("div");
        wrapper.setAttribute("data-ai-prompt-bridge-altw-toolbar-range", "1");
        wrapper.setAttribute("data-ai-prompt-bridge-user-boundary", userBoundary.text.slice(0, 80));

        let count = 0;
        candidates.forEach((item) => {
            if (shouldSkipNestedStructuredBlock(item.element, selectedSet)) return;

            const cloned = cleanRichClone(item.element);
            absolutizeImageSources(cloned);
            cleanOfficeExportElement(cloned);
            normalizeOfficeLayoutStyles(cloned);
            wrapper.appendChild(cloned);
            count += 1;
        });

        const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!count || !text || text.length < 20) return null;

        return wrapper;
    }


    function isAssistantToolbarElement(element) {
        if (!element || !element.querySelectorAll) return false;
        if (isInsideExportNoise(element)) return false;

        const buttons = Array.from(element.querySelectorAll("button,[role='button']"));
        if (buttons.length < 3) return false;

        const text = cleanExportMultiline(element.innerText || element.textContent || "");
        if (text.length > 120) return false;

        return true;
    }

    function removeToolbarAndNoiseFromClone(clone) {
        if (!clone || !clone.querySelectorAll) return clone;

        Array.from(clone.querySelectorAll("button,[role='button'],svg")).forEach((node) => {
            const toolbar = node.closest("div");
            if (toolbar && isAssistantToolbarElement(toolbar)) {
                toolbar.remove();
            } else {
                node.remove();
            }
        });

        Array.from(clone.querySelectorAll('[data-testid*="composer"], form, textarea, input, [contenteditable="true"]')).forEach((node) => {
            node.remove();
        });

        return clone;
    }

    function getLatestAssistantToolbarElement() {
        const boundary = getLatestAssistantToolbarBoundary ? getLatestAssistantToolbarBoundary() : null;
        return boundary?.element || null;
    }

    function buildLatestAnswerFromToolbarContainer() {
        const toolbar = getLatestAssistantToolbarElement();
        if (!toolbar) return null;

        const main = getMainConversationRoot();
        if (!main) return null;

        let best = null;
        let node = toolbar.parentElement;
        let depth = 0;

        while (node && node !== document.body && depth < 12) {
            if (node === main.parentElement) break;
            if (isInsideExportNoise(node)) {
                node = node.parentElement;
                depth += 1;
                continue;
            }

            const rect = node.getBoundingClientRect?.();
            const text = cleanExportMultiline(node.innerText || node.textContent || "");
            const hasToolbar = node.contains(toolbar);
            const hasComposer = Boolean(node.querySelector?.('[data-testid*="composer"], textarea, input, [contenteditable="true"]'));
            const hasUser = Boolean(node.querySelector?.('[data-message-author-role="user"]'));

            if (
                hasToolbar &&
                !hasComposer &&
                !hasUser &&
                text &&
                text.length >= 20 &&
                rect &&
                rect.width > 0 &&
                rect.height > 0
            ) {
                const clone = cleanRichClone(node);
                convertRenderedCodeBlocksToPre(clone);
                removeToolbarAndNoiseFromClone(clone);
                absolutizeImageSources(clone);
                cleanOfficeExportElement(clone);
                normalizeOfficeLayoutStyles(clone);

                const cloneText = cleanExportMultiline(clone.innerText || clone.textContent || "");
                const richScore = clone.querySelectorAll("p,ol,ul,blockquote,table,pre,code,h1,h2,h3,h4").length * 100;
                const score = cloneText.length + richScore - depth * 30;

                // Avoid choosing a huge container that includes older answers.
                if (cloneText.length < 30000 && (!best || score > best.score)) {
                    best = { element: clone, text: cloneText, score, depth };
                }
            }

            node = node.parentElement;
            depth += 1;
        }

        if (!best || !best.text || best.text.length < 20) return null;

        const wrapper = document.createElement("div");
        wrapper.setAttribute("data-ai-prompt-bridge-altw-container", "1");
        wrapper.appendChild(best.element);
        return wrapper;
    }


    function cloneRangeBetweenElements(startBoundaryElement, endBoundaryElement) {
        try {
            if (!startBoundaryElement || !endBoundaryElement) return null;

            const range = document.createRange();
            range.setStartAfter(startBoundaryElement);
            range.setEndBefore(endBoundaryElement);

            const frag = range.cloneContents();
            const wrapper = document.createElement("div");
            wrapper.setAttribute("data-ai-prompt-bridge-altw-range-clone", "1");
            wrapper.appendChild(frag);

            return wrapper;
        } catch (error) {
            console.warn("[AI Prompt Bridge] clone range failed", error);
            return null;
        }
    }

    function findPreviousAssistantToolbarBefore(topLimit) {
        const main = getMainConversationRoot();
        if (!main || topLimit === null || topLimit === undefined) return null;

        const toolbars = [];
        try {
            main.querySelectorAll("div").forEach((node) => {
                if (!isAssistantToolbarElement(node)) return;
                const rect = node.getBoundingClientRect();
                const bottom = rect.bottom + window.scrollY;
                if (bottom < topLimit - 2) {
                    toolbars.push({ element: node, bottom });
                }
            });
        } catch (_) {}

        if (!toolbars.length) return null;
        toolbars.sort((a, b) => a.bottom - b.bottom);
        return toolbars[toolbars.length - 1].element;
    }

    function buildLatestAnswerFromToolbarRangeClone() {
        const toolbar = getLatestAssistantToolbarElement();
        if (!toolbar) return null;

        const toolbarRect = toolbar.getBoundingClientRect();
        const toolbarTop = toolbarRect.top + window.scrollY;

        const userBoundary = getLatestUserBoundaryBefore(toolbarTop);

        // v1.75:
        // Do not use previous assistant toolbar as a fallback start boundary.
        // After F5 / page restore, user bubble detection may be late; using the previous toolbar
        // can clone multiple old answers and produce a huge 7k+ character export.
        // If the latest user boundary is not ready, fail this path and let safer fallbacks run.
        if (!userBoundary?.element) return null;

        let wrapper = cloneRangeBetweenElements(userBoundary.element, toolbar);
        if (!wrapper) return null;

        // Remove any accidentally cloned old messages / user bubbles.
        try {
            wrapper.querySelectorAll('[data-message-author-role="user"]').forEach((node) => node.remove());
        } catch (_) {}

        // Convert ChatGPT fake/plaintext code blocks before generic cleanup removes layout clues.
        convertRenderedCodeBlocksToPre(wrapper);

        removeToolbarAndNoiseFromClone(wrapper);
        removeLeadingUserPromptFromAltW(wrapper);
        removeExportNoiseNodes(wrapper);
        absolutizeImageSources(wrapper);
        cleanOfficeExportElement(wrapper);
        normalizeOfficeLayoutStyles(wrapper);

        const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!text || text.length < 20) return null;

        // Guardrail: Alt+W is latest answer only, not full session.
        // If the cloned range still looks too large and contains multiple old toolbars, reject it.
        const toolbarCount = Array.from(wrapper.querySelectorAll("div")).filter((node) => isAssistantToolbarElement(node)).length;
        if (toolbarCount > 1 || text.length > 12000) return null;

        return wrapper;
    }


    function isVisibleInViewportForAltW(element) {
        if (!element || !element.getBoundingClientRect) return false;
        const rect = element.getBoundingClientRect();
        if (rect.width <= 0 || rect.height <= 0) return false;
        if (rect.bottom <= 0 || rect.top >= window.innerHeight) return false;

        const style = window.getComputedStyle ? window.getComputedStyle(element) : null;
        if (style && (style.display === "none" || style.visibility === "hidden" || style.opacity === "0")) {
            return false;
        }

        return true;
    }

    function getLatestVisibleAssistantToolbarElement() {
        const main = getMainConversationRoot();
        if (!main) return null;

        const composerTop = getComposerTopBoundary();
        const candidates = [];
        const seen = new Set();

        const consider = (element) => {
            if (!element || seen.has(element) || !element.getBoundingClientRect) return;
            seen.add(element);

            if (!isAssistantToolbarElement(element)) return;
            if (!isVisibleInViewportForAltW(element)) return;
            if (isInsideExportNoise(element)) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            const bottom = rect.bottom + window.scrollY;

            if (top >= composerTop - 2) return;

            candidates.push({
                element,
                top,
                bottom,
                viewportTop: rect.top,
                viewportBottom: rect.bottom
            });
        };

        try {
            main.querySelectorAll("div").forEach((div) => {
                consider(div);
                if (div.parentElement) consider(div.parentElement);
            });
        } catch (_) {}

        if (!candidates.length) return null;

        // Pick the visible assistant toolbar closest to the composer / bottom of viewport.
        candidates.sort((a, b) => a.viewportTop - b.viewportTop || a.top - b.top);
        return candidates[candidates.length - 1].element;
    }

    function getLatestVisibleUserBoundaryBefore(toolbarElement) {
        const main = getMainConversationRoot();
        if (!main || !toolbarElement?.getBoundingClientRect) return null;

        const toolbarRect = toolbarElement.getBoundingClientRect();
        const toolbarTopAbs = toolbarRect.top + window.scrollY;

        const mainRect = main.getBoundingClientRect();
        const mainLeft = mainRect.left;
        const mainWidth = Math.max(mainRect.width, 1);

        const candidates = [];
        const seen = new Set();

        const consider = (element, sourceScore = 0) => {
            if (!element || seen.has(element) || !element.getBoundingClientRect) return;
            seen.add(element);

            if (isInsideExportNoise(element)) return;
            if (element.closest?.('[data-message-author-role="assistant"]')) return;
            if (!isVisibleInViewportForAltW(element)) return;

            const text = cleanExportMultiline(element.innerText || element.textContent || "");
            if (!text || text.length < 2 || text.length > 4000) return;
            if (isNoisyAutoCopyBlockText(text) || isExportNoiseText?.(text)) return;

            const rect = element.getBoundingClientRect();
            const top = rect.top + window.scrollY;
            const bottom = rect.bottom + window.scrollY;

            if (bottom >= toolbarTopAbs - 2) return;

            const centerX = rect.left + rect.width / 2;
            const rightAligned =
                centerX > mainLeft + mainWidth * 0.56 ||
                rect.left > mainLeft + mainWidth * 0.42 ||
                rect.right > mainLeft + mainWidth * 0.78;

            const compact = rect.width < mainWidth * 0.88;
            const roleHit = element.matches?.('[data-message-author-role="user"]') ||
                element.closest?.('[data-message-author-role="user"]');

            if (!roleHit && !(rightAligned && compact)) return;
            if (element.querySelector?.("pre,code,table,ol,ul,blockquote") && !roleHit) return;

            candidates.push({
                element,
                text,
                top,
                bottom,
                viewportBottom: rect.bottom,
                area: rect.width * rect.height,
                score: (roleHit ? 100000 : sourceScore) + bottom
            });
        };

        try {
            main.querySelectorAll('[data-message-author-role="user"]').forEach((node) => consider(node, 100000));
        } catch (_) {}

        try {
            main.querySelectorAll("div,p,article").forEach((node) => consider(node, 0));
        } catch (_) {}

        if (!candidates.length) return null;

        candidates.sort((a, b) => {
            if (Math.abs(a.bottom - b.bottom) > 4) return a.bottom - b.bottom;
            return (a.area - b.area) || (a.score - b.score);
        });

        const latest = candidates[candidates.length - 1];
        return {
            top: latest.top,
            bottom: latest.bottom,
            text: latest.text,
            element: latest.element
        };
    }

    function buildLatestAnswerFromVisibleToolbarRangeClone() {
        const toolbar = getLatestVisibleAssistantToolbarElement();
        if (!toolbar) return null;

        const userBoundary = getLatestVisibleUserBoundaryBefore(toolbar);
        if (!userBoundary?.element) return null;

        const wrapper = cloneRangeBetweenElements(userBoundary.element, toolbar);
        if (!wrapper) return null;

        wrapper.setAttribute("data-ai-prompt-bridge-altw-visible-range", "1");

        try {
            wrapper.querySelectorAll('[data-message-author-role="user"]').forEach((node) => node.remove());
        } catch (_) {}

        convertRenderedCodeBlocksToPre(wrapper);
        removeToolbarAndNoiseFromClone(wrapper);
        removeLeadingUserPromptFromAltW(wrapper);
        removeExportNoiseNodes(wrapper);
        absolutizeImageSources(wrapper);
        cleanOfficeExportElement(wrapper);
        normalizeOfficeLayoutStyles(wrapper);

        const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!text || text.length < 20) return null;

        // Guardrail: if it still looks like an old/full-session capture, reject this path.
        if (
            text.length > 12000 ||
            text.includes("今天 上午1:53") ||
            text.includes("下一版我已經先做成 v5.2 Stable UI") ||
            text.includes("處理時間為 11s")
        ) {
            return null;
        }

        return wrapper;
    }


    function buildLatestAnswerFromGuardedToolbarContainer() {
        const candidate = buildLatestAnswerFromToolbarContainer();
        if (!candidate) return null;

        try {
            const text = cleanExportMultiline(candidate.innerText || candidate.textContent || "");
            if (!text || text.length < 20) return null;

            // Correct Alt+W for this ChatGPT Project layout is a single answer block.
            // It can be ~1k-5k chars with code blocks, but it must not be full session / composer draft.
            if (isBadAltWExportText(text)) return null;

            const toolbarCount = candidate.querySelectorAll
                ? Array.from(candidate.querySelectorAll("div")).filter((node) => isAssistantToolbarElement(node)).length
                : 0;
            if (toolbarCount > 1) return null;

            const userRoleCount = candidate.querySelectorAll
                ? candidate.querySelectorAll('[data-message-author-role="user"]').length
                : 0;
            if (userRoleCount > 0) return null;

            if (candidate.querySelector?.('[data-testid*="composer"], textarea, input, [contenteditable="true"], form')) {
                return null;
            }

            return candidate;
        } catch (error) {
            console.warn("[AI Prompt Bridge] guarded toolbar container rejected", error);
            return null;
        }
    }


    function sanitizeAltWMarkdownRootForOffice(root) {
        if (!root) return null;

        try {
            const cleanRoot = document.createElement("div");
            cleanRoot.setAttribute("data-ai-prompt-bridge-altw-office-clean", "1");
            cleanRoot.style.fontFamily = '"Microsoft JhengHei", "Noto Sans TC", "Segoe UI", Arial, sans-serif';
            cleanRoot.style.fontSize = "20pt";
            cleanRoot.style.lineHeight = "1.6";
            cleanRoot.style.color = "#111827";
            cleanRoot.style.background = "#ffffff";
            cleanRoot.style.backgroundColor = "#ffffff";

            const baseTextStyle = (node) => {
                node.removeAttribute?.("class");
                node.removeAttribute?.("bgcolor");
                node.style.fontFamily = '"Microsoft JhengHei", "Noto Sans TC", "Segoe UI", Arial, sans-serif';
                node.style.setProperty("font-size", "20pt", "important");
                node.style.lineHeight = "1.6";
                node.style.color = "#111827";
                node.style.background = "transparent";
                node.style.backgroundColor = "transparent";
                node.style.boxShadow = "none";
            };

            const appendTextWithBr = (parent, text) => {
                const raw = String(text || "").replace(/\r\n/g, "\n").replace(/\r/g, "\n").replace(/\n{3,}/g, "\n\n");
                raw.split("\n").forEach((line, index) => {
                    if (index > 0) parent.appendChild(document.createElement("br"));
                    parent.appendChild(document.createTextNode(line));
                });
            };

            const makeParagraph = (text) => {
                const normalized = cleanExportMultiline(text || "");
                if (!normalized) return null;
                const p = document.createElement("p");
                appendTextWithBr(p, normalized);
                baseTextStyle(p);
                p.style.margin = "0 0 10pt";
                return p;
            };

            const makeOfficeCodeBlock = (text) => {
                const table = document.createElement("table");
                table.setAttribute("data-ai-prompt-bridge-codeblock", "1");
                table.setAttribute("cellpadding", "0");
                table.setAttribute("cellspacing", "0");
                table.setAttribute("border", "0");
                table.setAttribute("frame", "void");
                table.setAttribute("rules", "none");
                table.style.borderCollapse = "collapse";
                table.style.borderSpacing = "0";
                table.style.margin = "8pt 0 12pt";
                table.style.width = "100%";
                table.style.background = "#f3f4f6";
                table.style.backgroundColor = "#f3f4f6";
                table.style.border = "0";
                table.style.borderColor = "transparent";
                table.style.borderRadius = "8pt";
                table.style.boxShadow = "none";
                table.style.cssText += ";mso-border-alt:none;mso-padding-alt:0;mso-table-lspace:0pt;mso-table-rspace:0pt;";

                const normalizeCodeLine = (line) => {
                    const value = String(line || "")
                        .replace(/\t/g, "    ")
                        .replace(/ /g, "\u00A0");
                    return value || "\u00A0";
                };

                String(text || "")
                    .replace(/\r\n/g, "\n")
                    .replace(/\r/g, "\n")
                    .replace(/\n{3,}/g, "\n\n")
                    .trim()
                    .split("\n")
                    .forEach((line, index) => {
                        const tr = document.createElement("tr");
                        tr.setAttribute("data-ai-prompt-bridge-codeblock-line", "1");

                        const td = document.createElement("td");
                        td.setAttribute("data-ai-prompt-bridge-codeblock-cell", "1");
                        td.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                        td.style.setProperty("font-size", "20pt", "important");
                        td.style.lineHeight = "1.45";
                        td.style.color = "#111827";
                        td.style.background = "#f3f4f6";
                        td.style.backgroundColor = "#f3f4f6";
                        td.style.border = "0";
                        td.style.borderTop = "0";
                        td.style.borderBottom = "0";
                        td.style.borderLeft = "0";
                        td.style.borderRight = "0";
                        td.style.borderColor = "transparent";
                        td.style.padding = index === 0 ? "10pt 12pt 0" : "0 12pt";
                        td.style.verticalAlign = "top";
                        td.style.cssText += ";mso-border-alt:none;";
                        td.style.whiteSpace = "nowrap";
                        td.style.wordBreak = "normal";
                        td.style.overflowWrap = "normal";
                        td.style.boxShadow = "none";
                        td.textContent = normalizeCodeLine(line);

                        tr.appendChild(td);
                        table.appendChild(tr);
                    });

                const lastCell = table.querySelector("tr:last-child td");
                if (lastCell) {
                    lastCell.style.paddingBottom = "10pt";
                }

                return table;
            };

            const appendCleanNode = (node, parent) => {
                if (!node) return;

                if (node.nodeType === Node.TEXT_NODE) {
                    const value = node.nodeValue || "";
                    if (value.trim()) {
                        parent.appendChild(document.createTextNode(value));
                    }
                    return;
                }

                if (node.nodeType !== Node.ELEMENT_NODE) return;

                const tag = node.tagName;

                if (node.closest?.("button, svg, nav, aside, header, footer, form, textarea, input")) return;

                if (tag === "PRE") {
                    const block = makeOfficeCodeBlock(node.innerText || node.textContent || "");
                    parent.appendChild(block);
                    return;
                }

                if (tag === "CODE") {
                    // Inline code remains plain text / monospace is not worth risking Word highlight leakage.
                    // Code blocks are handled above as Office one-cell tables.
                    const text = cleanExportMultiline(node.innerText || node.textContent || "");
                    if (text) parent.appendChild(document.createTextNode(text));
                    return;
                }

                if (tag === "SPAN" || tag === "MARK") {
                    // Do not keep spans/marks because Word/OneNote preserve their background as highlight.
                    Array.from(node.childNodes).forEach((child) => appendCleanNode(child, parent));
                    return;
                }

                if (/^(P|DIV|SECTION|ARTICLE)$/.test(tag)) {
                    const hasStructuralChild = node.querySelector?.("pre, ul, ol, blockquote, table, h1, h2, h3, h4");
                    if (!hasStructuralChild) {
                        const p = makeParagraph(node.innerText || node.textContent || "");
                        if (p) parent.appendChild(p);
                        return;
                    }

                    Array.from(node.childNodes).forEach((child) => appendCleanNode(child, parent));
                    return;
                }

                if (/^(H1|H2|H3|H4)$/.test(tag)) {
                    const h = document.createElement(tag.toLowerCase());
                    appendTextWithBr(h, cleanExportMultiline(node.innerText || node.textContent || ""));
                    baseTextStyle(h);
                    h.style.fontSize = tag === "H1" ? "24pt" : "22pt";
                    h.style.fontWeight = "700";
                    h.style.margin = "14pt 0 8pt";
                    parent.appendChild(h);
                    return;
                }

                if (tag === "BR") {
                    parent.appendChild(document.createElement("br"));
                    return;
                }

                if (tag === "UL" || tag === "OL") {
                    const list = document.createElement(tag.toLowerCase());
                    baseTextStyle(list);
                    list.style.margin = "6pt 0 10pt 24pt";
                    list.style.paddingLeft = "20pt";
                    Array.from(node.children || []).forEach((child) => appendCleanNode(child, list));
                    parent.appendChild(list);
                    return;
                }

                if (tag === "LI") {
                    const li = document.createElement("li");
                    baseTextStyle(li);
                    li.style.margin = "0 0 6pt";
                    if (node.querySelector?.("pre, ul, ol")) {
                        Array.from(node.childNodes).forEach((child) => appendCleanNode(child, li));
                    } else {
                        appendTextWithBr(li, cleanExportMultiline(node.innerText || node.textContent || ""));
                    }
                    parent.appendChild(li);
                    return;
                }

                if (tag === "BLOCKQUOTE") {
                    const quote = document.createElement("blockquote");
                    baseTextStyle(quote);
                    quote.style.borderLeft = "4pt solid #d1d5db";
                    quote.style.paddingLeft = "10pt";
                    quote.style.margin = "8pt 0 12pt";
                    Array.from(node.childNodes).forEach((child) => appendCleanNode(child, quote));
                    parent.appendChild(quote);
                    return;
                }

                if (tag === "TABLE") {
                    const table = document.createElement("table");
                    table.style.borderCollapse = "collapse";
                    table.style.margin = "8pt 0 12pt";
                    table.style.width = "100%";
                    table.style.background = "transparent";
                    table.style.backgroundColor = "transparent";

                    Array.from(node.rows || []).forEach((row) => {
                        const tr = document.createElement("tr");
                        Array.from(row.cells || []).forEach((cell) => {
                            const outCell = document.createElement(cell.tagName === "TH" ? "th" : "td");
                            appendTextWithBr(outCell, cleanExportMultiline(cell.innerText || cell.textContent || ""));
                            baseTextStyle(outCell);
                            outCell.style.border = "1px solid #d1d5db";
                            outCell.style.padding = "4pt 6pt";
                            outCell.style.background = "transparent";
                            outCell.style.backgroundColor = "transparent";
                            tr.appendChild(outCell);
                        });
                        table.appendChild(tr);
                    });
                    parent.appendChild(table);
                    return;
                }

                if (tag === "STRONG" || tag === "B") {
                    const strong = document.createElement("strong");
                    Array.from(node.childNodes).forEach((child) => appendCleanNode(child, strong));
                    strong.style.fontWeight = "700";
                    strong.style.background = "transparent";
                    strong.style.backgroundColor = "transparent";
                    strong.style.setProperty("font-size", "20pt", "important");
                    parent.appendChild(strong);
                    return;
                }

                if (tag === "EM" || tag === "I") {
                    const em = document.createElement("em");
                    Array.from(node.childNodes).forEach((child) => appendCleanNode(child, em));
                    em.style.fontStyle = "italic";
                    em.style.background = "transparent";
                    em.style.backgroundColor = "transparent";
                    em.style.setProperty("font-size", "20pt", "important");
                    parent.appendChild(em);
                    return;
                }

                Array.from(node.childNodes).forEach((child) => appendCleanNode(child, parent));
            };

            Array.from(root.childNodes).forEach((child) => appendCleanNode(child, cleanRoot));

            // Final cleanup: no ChatGPT classes / marks / spans / bgcolor, but keep our codeblock tables.
            cleanRoot.querySelectorAll("span, mark").forEach((bad) => {
                const fragment = document.createDocumentFragment();
                Array.from(bad.childNodes).forEach((child) => fragment.appendChild(child.cloneNode(true)));
                bad.replaceWith(fragment);
            });

            cleanRoot.querySelectorAll("*").forEach((node) => {
                node.removeAttribute("class");
                node.removeAttribute("bgcolor");
                node.style.setProperty("font-size", "20pt", "important");

                if (!node.closest?.('[data-ai-prompt-bridge-codeblock="1"]')) {
                    node.style.background = "transparent";
                    node.style.backgroundColor = "transparent";
                    node.style.boxShadow = "none";
                }
            });

            cleanRoot.querySelectorAll('[data-ai-prompt-bridge-codeblock="1"]').forEach((table) => {
                table.style.background = "#f3f4f6";
                table.style.backgroundColor = "#f3f4f6";
                table.setAttribute("border", "0");
                table.setAttribute("frame", "void");
                table.setAttribute("rules", "none");
                table.style.border = "0";
                table.style.borderColor = "transparent";
                table.style.borderRadius = "8pt";
                table.style.borderCollapse = "collapse";
                table.style.borderSpacing = "0";
                table.style.margin = "8pt 0 12pt";
                table.style.width = "100%";
                table.style.boxShadow = "none";
                table.style.cssText += ";mso-border-alt:none;mso-padding-alt:0;mso-table-lspace:0pt;mso-table-rspace:0pt;";
            });

            cleanRoot.querySelectorAll('[data-ai-prompt-bridge-codeblock-cell="1"]').forEach((td) => {
                td.style.background = "#f3f4f6";
                td.style.backgroundColor = "#f3f4f6";
                td.style.border = "0";
                td.style.borderTop = "0";
                td.style.borderBottom = "0";
                td.style.borderLeft = "0";
                td.style.borderRight = "0";
                td.style.borderColor = "transparent";
                td.style.cssText += ";mso-border-alt:none;";
                td.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                td.style.setProperty("font-size", "20pt", "important");
                td.style.lineHeight = "1.45";
                td.style.whiteSpace = "nowrap";
                td.style.wordBreak = "normal";
                td.style.overflowWrap = "normal";
            });

            return cleanRoot;
        } catch (error) {
            console.warn("[AI Prompt Bridge] sanitizeAltWMarkdownRootForOffice v1.75 failed", error);
            return null;
        }
    }


    function rebuildAltWPreBlocksForOffice(root) {
        if (!root) return;

        try {
            root.querySelectorAll("pre").forEach((pre) => {
                const text = (pre.innerText || pre.textContent || "").replace(/\n{3,}/g, "\n\n");
                pre.innerHTML = "";

                const code = document.createElement("code");
                code.textContent = text;

                code.style.display = "block";
                code.style.whiteSpace = "pre-wrap";
                code.style.wordBreak = "break-word";
                code.style.overflowWrap = "anywhere";
                code.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                code.style.setProperty("font-size", "20pt", "important");
                code.style.lineHeight = "1.45";
                code.style.background = "transparent";
                code.style.backgroundColor = "transparent";
                code.style.border = "0";
                code.style.padding = "0";
                code.style.margin = "0";
                code.style.boxShadow = "none";

                pre.appendChild(code);

                // OneNote / Word are more stable with one single pre background and
                // no nested syntax-highlight spans/backgrounds.
                pre.style.display = "block";
                pre.style.whiteSpace = "pre-wrap";
                pre.style.wordBreak = "break-word";
                pre.style.overflowWrap = "anywhere";
                pre.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                pre.style.setProperty("font-size", "20pt", "important");
                pre.style.lineHeight = "1.45";
                pre.style.background = "#f3f4f6";
                pre.style.backgroundColor = "#f3f4f6";
                pre.style.border = "1px solid #e5e7eb";
                pre.style.borderRadius = "8pt";
                pre.style.padding = "10pt 12pt";
                pre.style.margin = "10pt 0 14pt";
                pre.style.boxShadow = "none";
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] rebuildAltWPreBlocksForOffice failed", error);
        }
    }


    function normalizeAltWMarkdownRootBackgrounds(root) {
        if (!root) return;

        try {
            root.style.background = "#ffffff";
            root.style.backgroundColor = "#ffffff";
            root.style.boxShadow = "none";

            // First remove all ChatGPT / syntax highlighter backgrounds from every child.
            // Office can preserve CSS backgrounds even when browser shows transparent.
            root.querySelectorAll("*").forEach((node) => {
                if (!node || !node.style) return;
                if (node.closest?.('[data-ai-prompt-bridge-codeblock="1"]')) return;

                node.style.background = "transparent";
                node.style.backgroundColor = "transparent";
                node.style.boxShadow = "none";
                node.style.textDecoration = node.style.textDecoration || "none";
                node.removeAttribute?.("bgcolor");
            });

            // Then rebuild full code blocks as one single gray container.
            // v1.75: skip when sanitizeAltWMarkdownRootForOffice already converted code
            // blocks into Office one-cell tables.
            if (!root.querySelector?.('[data-ai-prompt-bridge-codeblock="1"]')) {
                rebuildAltWPreBlocksForOffice(root);
            }

            // Inline code outside pre: monospace only, no fill/highlight.
            root.querySelectorAll("code").forEach((code) => {
                if (code.closest?.("pre")) return;
                code.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                code.style.setProperty("font-size", "20pt", "important");
                code.style.background = "transparent";
                code.style.backgroundColor = "transparent";
                code.style.padding = "0";
                code.style.border = "0";
                code.style.boxShadow = "none";
            });

            root.querySelectorAll("p, div, span, li, ol, ul, blockquote").forEach((node) => {
                if (!node || !node.style) return;
                if (node.closest?.("pre")) return;
                node.style.background = "transparent";
                node.style.backgroundColor = "transparent";
                node.style.boxShadow = "none";
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] normalizeAltWMarkdownRootBackgrounds failed", error);
        }
    }


    function normalizeAltWMarkdownRootOfficeFont(root) {
        if (!root) return;

        try {
            root.style.fontFamily = '"Microsoft JhengHei", "Noto Sans TC", "Segoe UI", Arial, sans-serif';
            root.style.fontSize = "20pt";
            root.style.lineHeight = "1.45";
            root.style.color = "#111827";

            const all = root.querySelectorAll("*");
            all.forEach((node) => {
                if (!node || !node.style) return;

                node.style.fontFamily = '"Microsoft JhengHei", "Noto Sans TC", "Segoe UI", Arial, sans-serif';
                node.style.fontSize = "20pt";
                node.style.lineHeight = "1.45";
                node.style.color = node.style.color || "#111827";

                if (/^(H1|H2|H3|H4)$/.test(node.tagName)) {
                    node.style.fontSize = node.tagName === "H1" ? "24pt" : "22pt";
                    node.style.fontWeight = "700";
                    node.style.margin = "14pt 0 8pt";
                }

                if (node.tagName === "PRE" || node.tagName === "CODE") {
                    node.style.fontFamily = 'Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace';
                    node.style.setProperty("font-size", "20pt", "important");
                    node.style.lineHeight = "1.45";
                    node.style.whiteSpace = "pre-wrap";
                }

                if (node.tagName === "P") {
                    node.style.margin = "0 0 10pt";
                }

                if (node.tagName === "LI") {
                    node.style.margin = "0 0 6pt";
                }
            });

            root.querySelectorAll("pre").forEach((pre) => {
                pre.style.background = "#f3f4f6";
                pre.style.border = "1px solid #e5e7eb";
                pre.style.borderRadius = "8pt";
                pre.style.padding = "10pt";
                pre.style.margin = "8pt 0 12pt";
                pre.style.whiteSpace = "pre-wrap";
            });

            root.querySelectorAll("ol, ul").forEach((list) => {
                list.style.margin = "6pt 0 10pt 24pt";
                list.style.paddingLeft = "20pt";
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] normalizeAltWMarkdownRootOfficeFont failed", error);
        }
    }


    function buildLatestAnswerFromVisibleMarkdownRootForAltW() {
        const main = getMainConversationRoot();
        if (!main) return null;

        const composerTop = getComposerTopBoundary();
        const selectors = [
            '[class*="MarkdownRoot"]',
            '.markdown',
            '.prose',
            '[data-message-author-role="assistant"] [class*="MarkdownRoot"]',
            '[data-message-author-role="assistant"] .markdown',
            '[data-message-author-role="assistant"] .prose'
        ];

        const candidates = [];
        const seen = new Set();

        selectors.forEach((selector) => {
            try {
                main.querySelectorAll(selector).forEach((element) => {
                    if (!element || seen.has(element) || !element.getBoundingClientRect) return;
                    seen.add(element);

                    if (isInsideExportNoise(element)) return;
                    if (element.closest?.('[data-message-author-role="user"]')) return;
                    if (element.closest?.('[data-testid*="composer"], textarea, input, [contenteditable="true"], form')) return;

                    const rect = element.getBoundingClientRect();
                    if (rect.width <= 0 || rect.height <= 0) return;

                    const absoluteTop = rect.top + window.scrollY;
                    const absoluteBottom = rect.bottom + window.scrollY;

                    // Partial visibility is required. This keeps the currently loaded / active answer
                    // and excludes old virtualized turns whose root exists but is off-screen.
                    if (rect.bottom <= 0 || rect.top >= window.innerHeight) return;
                    if (absoluteTop >= composerTop - 2) return;

                    const text = cleanExportMultiline(element.innerText || element.textContent || "");
                    if (!text || text.length < 20 || text.length > 12000) return;
                    if (isBadAltWExportText(text)) return;

                    // Avoid page/session roots. A true answer MarkdownRoot has rich children,
                    // not multiple assistant toolbars or user turns.
                    const toolbarCount = Array.from(element.querySelectorAll?.("div") || [])
                        .filter((node) => isAssistantToolbarElement(node)).length;
                    if (toolbarCount > 0) return;

                    if (element.querySelector?.('[data-message-author-role="user"]')) return;
                    if (element.querySelector?.('[data-testid*="composer"], textarea, input, [contenteditable="true"], form')) return;

                    const richCount = element.querySelectorAll?.("p,pre,code,ol,ul,blockquote,table,h1,h2,h3,h4").length || 0;
                    const codeCount = element.querySelectorAll?.("pre,code,[class*='CodeBlock'],[class*='CodeContent']").length || 0;

                    candidates.push({
                        element,
                        text,
                        top: rect.top,
                        bottom: rect.bottom,
                        absoluteTop,
                        absoluteBottom,
                        richCount,
                        codeCount,
                        score: rect.bottom + Math.min(text.length, 5000) + richCount * 80 + codeCount * 300
                    });
                });
            } catch (error) {
                console.warn("[AI Prompt Bridge] visible MarkdownRoot selector failed", selector, error);
            }
        });

        if (!candidates.length) return null;

        // Prefer the latest visible answer root closest to the composer, not the largest outer container.
        candidates.sort((a, b) => {
            if (Math.abs(a.bottom - b.bottom) > 6) return a.bottom - b.bottom;
            return a.score - b.score;
        });

        const best = candidates[candidates.length - 1];

        const wrapper = document.createElement("div");
        wrapper.setAttribute("data-ai-prompt-bridge-altw-markdown-root", "1");
        wrapper.setAttribute("data-ai-prompt-bridge-markdown-root-chars", String(best.text.length));

        const clone = cleanRichClone(best.element);
        convertRenderedCodeBlocksToPre(clone);
        removeToolbarAndNoiseFromClone(clone);
        removeExportNoiseNodes(clone);
        absolutizeImageSources(clone);
        cleanOfficeExportElement(clone);
        normalizeOfficeLayoutStyles(clone);

        const officeClean = sanitizeAltWMarkdownRootForOffice(clone);
        wrapper.appendChild(officeClean || clone);
        normalizeAltWMarkdownRootOfficeFont(wrapper);
        normalizeAltWMarkdownRootBackgrounds(wrapper);

        const finalText = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
        if (!finalText || finalText.length < 20) return null;
        if (isBadAltWExportText(finalText)) return null;

        return wrapper;
    }


    function getLatestStructuredAssistantAnswerElement() {
        try {
            // v1.75:
            // Do NOT start from visible MarkdownRoot. On long answers / restored pages it can be
            // only the visible bottom fragment (~196 chars). Prefer whole-answer range/container
            // strategies first, and use visible MarkdownRoot only as the final fallback.
            const candidates = [
                // v1.75 hard rule: authoritative whole assistant turn first.
                // Never let visible MarkdownRoot / viewport fragments win on first copy.
                getLatestOfficialAssistantElementWholeTurn,
                getLatestOfficialAssistantElement,
                buildLatestAnswerFromGuardedToolbarContainer,
                buildLatestAnswerFromToolbarRangeClone,
                buildLatestAnswerFromToolbarRange,
                buildLatestAnswerFromStrictRange
            ];

            for (const getCandidate of candidates) {
                const candidate = getCandidate();
                if (!candidate) continue;
                const text = cleanExportMultiline(candidate.innerText || candidate.textContent || "");
                if (!text || text.length < 20) continue;
                if (isBadAltWExportText(text)) continue;
                return candidate;
            }

            // Structured transcript fallback.
            if (typeof collectStructuredDomTranscriptBlocks === "function") {
                const assistantBlocks = collectStructuredDomTranscriptBlocks()
                    .filter((block) => {
                        if (!block || block.role !== "assistant" || !block.node) return false;
                        const text = cleanExportMultiline(block.node.innerText || block.node.textContent || block.text || "");
                        return text && text.length >= 20;
                    });

                if (assistantBlocks.length) {
                    const latest = assistantBlocks[assistantBlocks.length - 1];
                    const wrapper = document.createElement("div");
                    wrapper.setAttribute("data-ai-prompt-bridge-altw-structured", "1");

                    const clone = latest.node.cloneNode(true);
                    convertRenderedCodeBlocksToPre(clone);
                    absolutizeImageSources(clone);
                    cleanOfficeExportElement(clone);
                    normalizeOfficeLayoutStyles(clone);
                    wrapper.appendChild(clone);

                    const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
                    if (text && text.length >= 20 && !isBadAltWExportText(text)) return wrapper;
                }
            }

            // v1.75: visible MarkdownRoot fallback is intentionally disabled for Alt+W.
            // It can capture only the current viewport fragment on first copy, e.g. 196 chars.
            return null;
        } catch (error) {
            console.warn("[AI Prompt Bridge] latest assistant extraction failed", error);
            return null;
        }
    }


    function getLatestAssistantAnswerContainer() {
        const site = getSiteName();

        // v1.75: For ChatGPT, Alt+W should be the latest assistant message block,
        // not the lowest visible fragment/code block. Reuse Alt+N's structured DOM grouping.
        if (site === "ChatGPT") {
            const structured = getLatestStructuredAssistantAnswerElement();
            if (structured) return structured;
        }
        const selectorsBySite = {
            ChatGPT: [
                '[data-message-author-role="assistant"]',
                '[data-testid*="assistant"]',
                '[data-testid*="conversation-turn"]',
                "article",
                ".markdown",
                ".prose",
                "pre",
                "p"
            ],
            Gemini: [
                "model-response",
                "message-content",
                ".message-content",
                "render-viewer",
                "[data-response-index]"
            ],
            Claude: [
                '[data-testid*="assistant-message"]',
                '[data-testid*="message"]',
                ".font-claude-message",
                ".prose"
            ],
            DeepSeek: [
                ".ds-markdown",
                ".markdown",
                ".prose",
                "[class*='message']"
            ],
            Perplexity: [
                "article",
                ".prose",
                "[class*='answer']"
            ]
        };

        const selectors = selectorsBySite[site] || [
            '[data-message-author-role="assistant"]',
            ".markdown",
            ".prose",
            "article"
        ];

        const candidates = [];
        const seen = new Set();

        selectors.forEach((selector) => {
            try {
                document.querySelectorAll(selector).forEach((element) => {
                    if (seen.has(element)) return;
                    seen.add(element);
                    if (!isVisibleElement(element) || isBridgeOrNonContentElement(element)) return;

                    const turn = findAssistantTurnContainerFromChild(element);
                    const root = getBestAssistantContentRoot(turn || element) || element;
                    const score = scoreLatestAssistantCandidate(root);
                    if (score < 0) return;

                    const text = cleanExportMultiline(root.innerText || root.textContent || "");
                    candidates.push({
                        element: root,
                        score,
                        textLength: text.length,
                        bottom: (turn || element).getBoundingClientRect?.().bottom || 0
                    });
                });
            } catch (error) {
                console.warn("[AI Prompt Bridge] latest assistant selector failed", selector, error);
            }
        });

        if (candidates.length === 0) return null;

        candidates.sort((a, b) => (a.score + a.bottom + Math.min(a.textLength, 20000)) - (b.score + b.bottom + Math.min(b.textLength, 20000)));
        let chosen = candidates[candidates.length - 1].element;

        if (isTooSmallLatestAnswerElement(chosen)) {
            const parentTurn = findAssistantTurnContainerFromChild(chosen);
            const betterRoot = getBestAssistantContentRoot(parentTurn);
            if (betterRoot) chosen = betterRoot;
        }

        return chosen;
    }


    function buildFullSingleAnswerElement(container) {
        if (!container) return null;

        let source = container;

        if (
            source.getAttribute?.("data-ai-prompt-bridge-altw-structured") === "1" ||
            source.getAttribute?.("data-ai-prompt-bridge-altw-toolbar-range") === "1" ||
            source.getAttribute?.("data-ai-prompt-bridge-altw-container") === "1" ||
            source.getAttribute?.("data-ai-prompt-bridge-altw-range-clone") === "1" ||
            source.getAttribute?.("data-ai-prompt-bridge-altw-visible-range") === "1" ||
            source.getAttribute?.("data-ai-prompt-bridge-altw-markdown-root") === "1"
        ) {
            const clone = cleanRichClone(source);
            removeLeadingUserPromptFromAltW(clone);
            removeExportNoiseNodes(clone);
            absolutizeImageSources(clone);
            cleanOfficeExportElement(clone);
            normalizeOfficeLayoutStyles(clone);

            const text = cleanExportMultiline(clone.innerText || clone.textContent || "");
            const hasImage = Boolean(clone.querySelector?.("img"));
            if (text.length < 2 && !hasImage) return null;

            clone.setAttribute("data-ai-prompt-bridge-single-answer", "1");
            return clone;
        }

        if (isTooSmallLatestAnswerElement(source)) {
            const turn = findAssistantTurnContainerFromChild(source);
            const root = getBestAssistantContentRoot(turn);
            if (root) source = root;
        }

        // Preserve complete assistant containers instead of picking their last Markdown child.
        // A turn may contain several markdown roots, interactive cards, or response parts.
        const contentRoot = source.matches?.('[data-message-author-role="assistant"], article, [data-testid*="conversation-turn"]')
            ? source : getPrimaryContentRoot(source);
        const clone = cleanRichClone(contentRoot);
        removeLeadingUserPromptFromAltW(clone);
        removeExportNoiseNodes(clone);
        absolutizeImageSources(clone);
        cleanOfficeExportElement(clone);

        const text = cleanExportMultiline(clone.innerText || clone.textContent || "");
        const hasImage = Boolean(clone.querySelector?.("img"));
        if (text.length < 2 && !hasImage) return null;

        clone.setAttribute("data-ai-prompt-bridge-single-answer", "1");
        return clone;
    }

    function prepareAltWShortcutEnvironment() {
        // v1.75 hard rule: Alt+W / Alt+Shift+W are latest-answer shortcuts.
        // They must never copy composer text, accidental browser selection,
        // or a visible viewport fragment.
        try {
            const active = document.activeElement;
            if (active && (
                active.matches?.("textarea,input,[contenteditable='true']") ||
                active.closest?.("textarea,input,[contenteditable='true'],[data-testid*='composer'],form")
            )) {
                active.blur();
            }
        } catch (_) {}

        try {
            const selection = window.getSelection?.();
            if (selection && selection.rangeCount) selection.removeAllRanges();
        } catch (_) {}
    }

    function getAltWTargetTextLength(element) {
        return cleanExportMultiline(element?.innerText || element?.textContent || "").length;
    }

    function getAltWRichCopyTarget() {
        // v1.75 permanent rule:
        // 1. No selection fallback.
        // 2. No composer fallback.
        // 3. No visible MarkdownRoot fallback.
        // 4. Prefer official whole assistant turn, then whole-answer range builders.
        // This prevents the recurring first-copy 196-char bug.
        prepareAltWShortcutEnvironment();

        const candidates = [];
        const seenTexts = new Set();

        const addCandidate = (element, source) => {
            if (!element) return;
            const full = buildFullSingleAnswerElement(element);
            if (!full) return;
            const text = cleanExportMultiline(full.innerText || full.textContent || "");
            if (!text || text.length < 20) return;
            if (isBadAltWExportText(text)) return;
            if (seenTexts.has(text.slice(0, 500))) return;
            seenTexts.add(text.slice(0, 500));
            candidates.push({ element: full, source, textLength: text.length });
        };

        try { addCandidate(getLatestOfficialAssistantElementWholeTurn(), "official-whole-turn"); } catch (error) { console.warn("[AI Prompt Bridge] official whole turn target failed", error); }
        try { addCandidate(getLatestOfficialAssistantElement(), "official-content-root"); } catch (error) { console.warn("[AI Prompt Bridge] official content target failed", error); }
        try { addCandidate(buildLatestAnswerFromGuardedToolbarContainer(), "toolbar-container"); } catch (error) { console.warn("[AI Prompt Bridge] toolbar container target failed", error); }
        try { addCandidate(buildLatestAnswerFromToolbarRangeClone(), "toolbar-range-clone"); } catch (error) { console.warn("[AI Prompt Bridge] toolbar range clone target failed", error); }
        try { addCandidate(buildLatestAnswerFromToolbarRange(), "toolbar-range"); } catch (error) { console.warn("[AI Prompt Bridge] toolbar range target failed", error); }
        try { addCandidate(buildLatestAnswerFromStrictRange(), "strict-range"); } catch (error) { console.warn("[AI Prompt Bridge] strict range target failed", error); }
        try { addCandidate(getLatestAssistantAnswerContainer(), "latest-container"); } catch (error) { console.warn("[AI Prompt Bridge] latest container target failed", error); }

        if (!candidates.length) return null;

        // Prefer the complete official exchange; a later markdown node can be only its tail.
        // Still compare against other targets to detect inconsistent captures.
        candidates.sort((a, b) => a.textLength - b.textLength);
        const official = candidates.find((item) => item.source === 'official-whole-turn');
        const longest = candidates[candidates.length - 1];
        // The official role node can itself be a short trailing chunk. Compare every
        // independent extractor and choose the longest valid *single-turn* candidate.
        const best = !isLikelyWholeSessionElement(longest.element) ? longest : (official || longest);
        // If another strategy sees substantially more content than the official turn,
        // the DOM is inconsistent: do not report a successful incomplete copy.
        if (official && longest.textLength > official.textLength * 1.25 && longest.textLength - official.textLength > 250) {
            console.warn('[AI Prompt Bridge] short official role node; using longer single-turn candidate if valid', { official: official.textLength, alternative: longest.textLength });
            if (isLikelyWholeSessionElement(longest.element)) return null;
        }

        // Guard against the known first-copy fragment regression.
        // If only a tiny candidate exists, do not silently copy it as success.
        if (best.textLength < 250 && candidates.length === 1 && best.source !== "official-whole-turn" && best.source !== "official-content-root") {
            console.warn("[AI Prompt Bridge] Alt+W tiny target rejected", best);
            return null;
        }

        best.element.setAttribute("data-ai-prompt-bridge-altw-source", best.source);
        best.element.setAttribute("data-ai-prompt-bridge-altw-length", String(best.textLength));
        return { element: best.element, source: best.source, textLength: best.textLength };
    }

    // v1.79: Avoid arbitrary character thresholds. A genuinely short answer is valid.
    // Verify the latest assistant turn by DOM role boundaries instead of a length guess.
    function isLatestChatGPTAnswerReady() {
        if (!/(^|\.)chatgpt\.com$|(^|\.)chat\.openai\.com$/.test(location.hostname)) return true;
        return !document.querySelector('[data-testid="stop-button"],button[aria-label*="Stop generating"],button[aria-label*="停止產生"]');
    }

    function getVerifiedLatestAssistantTurn() {
        const roleNodes = Array.from(document.querySelectorAll('[data-message-author-role]'));
        let lastUser = -1;
        for (let i = 0; i < roleNodes.length; i++) {
            if (roleNodes[i].getAttribute('data-message-author-role') === 'user') lastUser = i;
        }
        const nodes = roleNodes.slice(lastUser + 1).filter((e) =>
            e.getAttribute('data-message-author-role') === 'assistant' &&
            !e.closest?.(`#${PANEL_ID},#${BUBBLE_ID}`));
        if (!nodes.length) return null;
        const out = document.createElement('div');
        out.setAttribute('data-ai-prompt-bridge-altw-structured','1');
        out.setAttribute('data-ai-prompt-bridge-single-answer','1');
        out.setAttribute('data-ai-prompt-bridge-altw-turn-parts',String(nodes.length));
        for (const node of nodes) {
            const copy = cleanRichClone(node);
            removeExportNoiseNodes(copy);
            const text = cleanExportMultiline(copy.innerText || copy.textContent || '');
            if (text || copy.querySelector?.('img')) out.appendChild(copy);
        }
        const combined = cleanExportMultiline(out.innerText || out.textContent || '');
        if (!combined && !out.querySelector('img')) return null;
        // Do not treat multiple assistant response parts as a full session.
        return {element: out, source:'official-whole-turn', textLength:combined.length};
    }

    // v1.80: ChatGPT no longer guarantees data-message-author-role on every UI.
    // Do not silently disable all of the existing range/toolbar/container extractors.
    // If role markers exist, prefer the exact latest turn. Otherwise use the
    // already-established independent single-answer strategies.
    function getAltWFallbackWithoutRoleMarkers() {
        const result = getAltWRichCopyTarget();
        if (!result || !result.element) return null;
        // Never accept a full-session root or a composer/selection surrogate.
        if (isLikelyWholeSessionElement(result.element)) return null;
        if (result.element.querySelector?.('textarea,input,[contenteditable="true"],[data-testid*="composer"]')) return null;
        const value = cleanExportMultiline(result.element.innerText || result.element.textContent || '');
        if (!value || isBadAltWExportText(value)) return null;
        return result;
    }

    // v1.82: Preserve rich reply editors (Writing Blocks) while excluding the composer.
    // Never drop contenteditable text from inside an already identified assistant turn.
    function cloneAltWAssistantPart(node) {
        const clone = node.cloneNode(true);
        clone.querySelectorAll('[data-testid*="composer"],form,textarea,input').forEach(el => el.remove());
        // Editable parts embedded in a response are actual reply content, not user input.
        clone.querySelectorAll('[contenteditable]').forEach(el => el.removeAttribute('contenteditable'));
        removeExportNoiseNodes(clone);
        return clone;
    }

    // Collect *all* response parts after the latest user turn, not just the last
    // turn wrapper or the last Markdown/table. A DIL response can span siblings.
    function getAltWWholeConversationTurn() {
        const main = document.querySelector('main,[role="main"]') || document.body;
        const turns = Array.from(main.querySelectorAll(
            '[data-testid^="conversation-turn-"],[data-testid*="conversation-turn"]'))
            .filter(n => !n.parentElement?.closest('[data-testid^="conversation-turn-"],[data-testid*="conversation-turn"]'))
            .filter(n => !n.closest(`#${PANEL_ID},#${BUBBLE_ID}`));
        const roleOf = (node) => {
            const explicit = node.getAttribute('data-message-author-role');
            if (explicit === 'user' || explicit === 'assistant') return explicit;
            const user = node.querySelector('[data-message-author-role="user"]');
            const assistant = node.querySelector('[data-message-author-role="assistant"]');
            if (user && !assistant) return 'user';
            if (assistant && !user) return 'assistant';
            // ChatGPT sometimes names roles in data-testid instead.
            if (node.querySelector('[data-testid*="user-message"]')) return 'user';
            if (node.querySelector('[data-testid*="assistant-message"]')) return 'assistant';
            return 'unknown';
        };
        const roleTurnIndex = turns.reduce((last, n, i) => roleOf(n) === 'user' ? i : last, -1);
        let parts = [];
        if (roleTurnIndex >= 0) {
            parts = turns.slice(roleTurnIndex + 1).filter(n => roleOf(n) === 'assistant');
            // Unlabeled content may be a continuation of the same last answer.
            const trailing = turns.slice(roleTurnIndex + 1);
            for (const n of trailing) {
                if (roleOf(n) !== 'unknown') continue;
                if (n.querySelector('form,textarea,[data-testid*="composer"]')) continue;
                if (n.querySelector('.markdown,.prose,table,[data-testid*="writing"]')) parts.push(n);
            }
        }
        if (!parts.length) {
            const roleNodes = Array.from(main.querySelectorAll('[data-message-author-role]'));
            const lastUser = roleNodes.reduce((last,n,i) => n.getAttribute('data-message-author-role') === 'user' ? i : last,-1);
            parts = roleNodes.slice(lastUser + 1).filter(n => n.getAttribute('data-message-author-role') === 'assistant');
        }
        if (!parts.length) return null;
        // When a container contains another selected part, retain just the parent.
        const unique = Array.from(new Set(parts)).filter(n => !parts.some(p => p !== n && p.contains(n)));
        unique.sort((a,b) => (a.compareDocumentPosition(b) & Node.DOCUMENT_POSITION_FOLLOWING) ? -1 : 1);
        const wrapper = document.createElement('div');
        wrapper.setAttribute('data-ai-prompt-bridge-single-answer','1');
        wrapper.setAttribute('data-ai-prompt-bridge-altw-structured','1');
        wrapper.setAttribute('data-ai-prompt-bridge-altw-turn-parts',String(unique.length));
        for (const n of unique) {
            const clone = cloneAltWAssistantPart(n);
            if (cleanExportMultiline(clone.textContent || '').length || clone.querySelector('img')) wrapper.appendChild(clone);
        }
        const text = cleanExportMultiline(wrapper.textContent || '');
        if (!text) return null;
        return {element:wrapper,source:'whole-conversation-turn',textLength:text.length};
    }

    // Detect a known false-success pattern without relying on arbitrary minimum lengths.
    // If the visible last answer includes an earlier header/opening paragraph that the
    // extraction missed, abort instead of claiming a successful partial copy.
    function isAltWMissingEarlierVisibleAnswer(candidate) {
        if (!candidate || !candidate.element) return false;
        const selectedText = cleanExportMultiline(candidate.element.textContent || '');
        if (!selectedText) return false;
        const whole = getAltWWholeConversationTurn();
        if (whole && whole.textLength > selectedText.length + 120 &&
            !selectedText.includes(cleanExportMultiline(whole.element.textContent || '').slice(0,70))) return true;
        // Purpose-built regression for multi-part Marcus answer; generic check uses
        // visible first paragraph only and does not impose a fixed word count.
        const visibleOpening = '針對 Marcus 今天第一堂課的狀況';
        if (document.body.innerText?.includes(visibleOpening) &&
            selectedText.includes('課表 C') && !selectedText.includes(visibleOpening)) return true;
        return false;
    }

    // v1.83: Observed Opera/ChatGPT DIL DOM: the entire reply is a DilResponseRoot,
    // with no data-message-author-role, conversation-turn, or .markdown nodes.
    function getLatestDilAssistantAnswer() {
        const main = document.querySelector('main') || document.body;
        const roots = Array.from(main.querySelectorAll('[class*="DilResponseRoot"]'))
            .filter(n => !n.closest?.(`#${PANEL_ID},#${BUBBLE_ID}`))
            .filter(n => !Array.from(n.parentElement?.closest?.('[class*="DilResponseRoot"]') ? [1] : []).length);
        if (!roots.length) return null;
        // DIL reply roots are in conversation order. A plain fragment may be inside
        // a root, but must never become an independent candidate.
        const root = roots[roots.length - 1];
        const before = cleanExportMultiline(root.innerText || root.textContent || '');
        if (!before) return null;
        const clone = root.cloneNode(true);
        // Preserve answer-owned editable Writing Blocks while removing editability.
        clone.querySelectorAll('[contenteditable]').forEach(n => n.removeAttribute('contenteditable'));
        // Do not run getPrimaryContentRoot() here: it can choose only the final block.
        clone.setAttribute('data-ai-prompt-bridge-single-answer', '1');
        clone.setAttribute('data-ai-prompt-bridge-dil-whole', '1');
        clone.setAttribute('data-ai-prompt-bridge-altw-structured', '1');
        console.info('[AI Prompt Bridge] DIL whole response selected', {
            roots:roots.length, sourceChars:before.length, directChildren:root.children.length
        });
        return {element:clone, source:'dil-whole-response', textLength:before.length,
                sourceRoot:root, sourceText:before};
    }

    // v1.86: Compare meaningful answer blocks, not a flattened Office text serialization.
    // A DIL response may include controls, links and rich widgets whose source innerText
    // differs from plain clipboard text even when its actual answer is still present.
    function validateDilCopyCompleteness(target, exported, cleanedDomText = '') {
        if (target?.source !== 'dil-whole-response') return true;
        const source = target.sourceRoot;
        if (!source) return false;
        const simplify = (s) => String(s || '').replace(/[\s\u00a0\u200b\u200c\u200d]/g, '');
        const serialized = simplify(exported);
        const dom = simplify(cleanedDomText);
        if (!serialized || !dom) return false;
        // Actual answer blocks are more reliable than comparing the first 24 characters
        // of the complete renderer (which can contain UI and non-prose widget labels).
        const tags = 'h1,h2,h3,h4,h5,h6,p,li,blockquote,td,th,pre';
        const all = Array.from(source.querySelectorAll(tags))
            .filter(el => !el.closest('button,nav,aside,form,[data-testid*="composer"]'))
            .map(el => simplify(el.innerText || el.textContent || ''))
            .filter(t => t.length >= 10);
        const unique = all.filter((t,i) => all.indexOf(t) === i)
            .filter(t => !all.some(other => other !== t && other.length > t.length && other.includes(t)));
        const required = unique.length ? unique : [simplify(source.innerText || source.textContent || '')];
        // Test distinctive beginning and ending of each prose block, allowing the Office
        // serializer to insert link URLs and whitespace between pieces of text.
        const retained = required.filter(t => {
            const needle = t.slice(0, Math.min(15,t.length));
            const tail = t.slice(-Math.min(15,t.length));
            return (serialized.includes(needle) && serialized.includes(tail)) ||
                   (dom.includes(needle) && dom.includes(tail));
        });
        const ratio = retained.length / required.length;
        const firstOK = retained.includes(required[0]);
        const lastOK = retained.includes(required[required.length - 1]);
        // The DOM-based check catches missing substantive blocks; no fixed minimum
        // answer length and no conversation-specific keyword checks.
        const ok = firstOK && lastOK && ratio >= 0.85;
        console.info('[AI Prompt Bridge] v1.86 DIL integrity', {
            sourceBlocks:required.length, retainedBlocks:retained.length,
            retentionRatio:Number(ratio.toFixed(3)), firstOK, lastOK,
            plainChars:serialized.length, cleanDomChars:dom.length, result:ok
        });
        if (!ok) console.warn('[AI Prompt Bridge] DIL missing answer blocks',
            required.filter(t => !retained.includes(t)).slice(0,8).map(t => t.slice(0,60)));
        return ok;
    }

    async function getAltWRichCopyTargetStable(modeLabel = 'Alt+W') {
        prepareAltWShortcutEnvironment();
        const chatgptHost = /(^|\.)chatgpt\.com$|(^|\.)chat\.openai\.com$/.test(location.hostname);
        if (!chatgptHost) {
            if (getSiteName() === 'Gemini') {
                const unified = getUnifiedLatestAnswer();
                if (unified) return unified;
            }
            return getAltWRichCopyTarget();
        }

        if (!isLatestChatGPTAnswerReady()) return null;
        return getBoundedLatestChatGPTAnswer(modeLabel === 'Alt+W');
    }

    function getSelectionHtml() {
        try {
            const selection = window.getSelection();
            if (!selection || selection.rangeCount === 0 || String(selection).trim().length === 0) {
                return null;
            }

            const container = document.createElement("div");
            for (let i = 0; i < selection.rangeCount; i += 1) {
                container.appendChild(selection.getRangeAt(i).cloneContents());
            }

            if (!normalizeText(container.innerText || container.textContent || "")) {
                return null;
            }

            return container;
        } catch (error) {
            console.warn("[AI Prompt Bridge] selection html failed", error);
            return null;
        }
    }

    function getLatestAnswerElement() {
        const site = getSiteName();
        let selectors = [];

        if (site === "ChatGPT") {
            selectors = [
                '[data-message-author-role="assistant"] .markdown',
                '[data-message-author-role="assistant"] .prose',
                '[data-message-author-role="assistant"]',
                '[data-testid*="assistant"] .markdown',
                '[data-testid*="assistant"] .prose',
                ".agent-turn .markdown",
                ".markdown",
                ".prose"
            ];
        } else if (site === "Gemini") {
            selectors = [
                "message-content",
                ".message-content",
                "model-response",
                "render-viewer",
                "[data-response-index]",
                ".markdown",
                ".prose"
            ];
        } else if (site === "Claude") {
            selectors = [
                '[data-testid*="message"] .prose',
                '[data-testid*="message"]',
                ".font-claude-message",
                ".prose",
                ".markdown"
            ];
        } else if (site === "DeepSeek") {
            selectors = [
                ".ds-markdown",
                ".markdown",
                ".prose",
                "[class*='markdown']"
            ];
        } else if (site === "Perplexity") {
            selectors = [
                ".prose",
                "[class*='answer']",
                "[class*='markdown']"
            ];
        } else {
            selectors = [
                ".markdown",
                ".prose",
                "[class*='markdown']"
            ];
        }

        const candidates = [];
        const seen = new Set();

        selectors.forEach((selector) => {
            try {
                document.querySelectorAll(selector).forEach((element) => {
                    if (seen.has(element)) return;
                    seen.add(element);

                    if (!isVisibleElement(element) || isBridgeOrNonContentElement(element)) return;
                    if (isLikelyWholeSessionElement(element)) return;

                    const text = normalizeText(element.innerText || element.textContent || "");
                    if (text.length > 20 && text.length <= 8000) {
                        const rect = element.getBoundingClientRect();
                        candidates.push({
                            element,
                            textLength: text.length,
                            bottom: rect.bottom,
                            isAssistant: element.matches?.('[data-message-author-role="assistant"]') ? 1 : 0,
                            isMarkdown: element.matches?.(".markdown,.prose") ? 1 : 0
                        });
                    }
                });
            } catch (error) {
                console.warn("[AI Prompt Bridge] selector failed", selector, error);
            }
        });

        if (candidates.length > 0) {
            candidates.sort((a, b) => {
                const scoreA =
                    a.isAssistant * 100000 +
                    a.isMarkdown * 50000 +
                    a.bottom +
                    Math.min(a.textLength, 2000) -
                    (a.textLength > 4000 ? 20000 : 0);
                const scoreB =
                    b.isAssistant * 100000 +
                    b.isMarkdown * 50000 +
                    b.bottom +
                    Math.min(b.textLength, 2000) -
                    (b.textLength > 4000 ? 20000 : 0);
                return scoreA - scoreB;
            });
            return candidates[candidates.length - 1].element;
        }

        const fallback = getVisibleContentFallbackElement();
        if (fallback) {
            console.warn("[AI Prompt Bridge] latest answer selectors missed; using single visible answer fallback");
            return fallback;
        }

        const textFallback = getVisibleSingleAnswerTextFallbackElement();
        if (textFallback) {
            console.warn("[AI Prompt Bridge] latest answer selectors missed; using visible text-block fallback");
            return textFallback;
        }

        return null;
    }


    function absolutizeImageSources(root) {
        try {
            root.querySelectorAll("img").forEach((img, index) => {
                const src = img.getAttribute("src") || img.src || "";
                if (!src) return;

                try {
                    img.setAttribute("src", new URL(src, location.href).href);
                } catch (_) {
                    img.setAttribute("src", src);
                }

                img.setAttribute("alt", img.getAttribute("alt") || `AI image ${index + 1}`);
                img.setAttribute("style", [
                    "max-width:100%",
                    "height:auto",
                    "display:block",
                    "margin:10px 0",
                    "border:0"
                ].join(";"));
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] image source normalization failed", error);
        }
        return root;
    }

    function getRoleLabel(role) {
        if (role === "user") return "User";
        if (role === "assistant") return "Assistant";
        return role || "Message";
    }

    function paragraphizeText(text) {
        const raw = safeText(text).replace(/\r\n/g, "\n");
        const lines = raw.split("\n");
        const paragraphs = [];
        let buffer = [];

        const flush = () => {
            const joined = buffer.join(" ").replace(/\s+/g, " ").trim();
            if (joined) paragraphs.push(joined);
            buffer = [];
        };

        lines.forEach((line) => {
            const clean = cleanExportLine(line);
            if (!clean || isNoisyAutoCopyBlockText(clean)) {
                flush();
                return;
            }

            // Preserve explicit structure.
            if (
                /^#{1,6}\s+/.test(clean) ||
                /^[-*•◦○]\s+/.test(clean) ||
                /^\d+[.)]\s+/.test(clean) ||
                /^>/.test(clean)
            ) {
                flush();
                paragraphs.push(clean);
                return;
            }

            // Treat short title-like lines as standalone to keep ChatGPT-like layout.
            if (clean.length <= 40 && !/[。！？.!?]$/.test(clean) && buffer.length === 0) {
                paragraphs.push(clean);
                return;
            }

            buffer.push(clean);
        });

        flush();
        return paragraphs;
    }

    function appendTextBlockWithOfficeStyle(parent, line) {
        const clean = cleanExportText(line);
        if (!clean || isNoisyAutoCopyBlockText(clean)) return;

        let el = null;

        if (/^#{1,6}\s+/.test(clean)) {
            const level = Math.min(4, (clean.match(/^#+/) || ["##"])[0].length);
            el = document.createElement(`h${level}`);
            el.textContent = clean.replace(/^#{1,6}\s+/, "");
        } else if (/^>/.test(clean)) {
            el = document.createElement("blockquote");
            el.textContent = clean.replace(/^>\s?/, "");
            el.style.borderLeft = "4px solid #d1d5db";
            el.style.paddingLeft = "12px";
            el.style.margin = "8px 0";
        } else {
            el = document.createElement("p");
            el.textContent = clean;
        }

        parent.appendChild(el);
    }

    function cleanOfficeExportElement(root) {
        if (!root || !root.querySelectorAll) return root;

        const killSelectors = [
            "button",
            "svg",
            "textarea",
            "input",
            "select",
            "form",
            "nav",
            "aside",
            "header",
            "footer",
            "[contenteditable='true']",
            "[data-testid*='composer']",
            "[aria-label*='Message']",
            "[aria-label*='訊息']",
            `#${PANEL_ID}`,
            `#${BUBBLE_ID}`,
            "#ai-prompt-bridge-startup-probe"
        ];

        killSelectors.forEach((selector) => {
            try {
                root.querySelectorAll(selector).forEach((node) => node.remove());
            } catch (_) {}
        });

        // Remove empty/noisy text-only blocks.
        root.querySelectorAll("p,div,span,li,h1,h2,h3,h4,h5,h6,blockquote,pre,code").forEach((node) => {
            const text = cleanExportText(node.innerText || node.textContent || "");
            const hasMeaningfulMedia = Boolean(node.querySelector?.("img,table"));
            if (!text && !hasMeaningfulMedia) {
                node.remove();
                return;
            }
            if (isNoisyAutoCopyBlockText(text) && !hasMeaningfulMedia) {
                node.remove();
            }
        });

        applyOneNoteInlineStyles(root);
        return root;
    }


    function normalizeOfficeLayoutStyles(root) {
        if (!root || !root.querySelectorAll) return root;

        root.style.maxWidth = "980px";
        root.style.whiteSpace = "normal";
        root.style.wordBreak = "break-word";
        root.style.overflowWrap = "anywhere";
        root.style.fontFamily = "'Microsoft JhengHei','Segoe UI',Arial,sans-serif";
        root.style.fontSize = "20pt";
        root.style.lineHeight = "1.55";
        root.style.color = "#111111";

        root.querySelectorAll("p,li,blockquote,td,th").forEach((node) => {
            node.style.fontSize = "20pt";
            node.style.lineHeight = "1.55";
            node.style.whiteSpace = "normal";
            node.style.wordBreak = "break-word";
            node.style.overflowWrap = "anywhere";
            node.style.marginTop = node.style.marginTop || "0";
            node.style.marginBottom = node.style.marginBottom || "8px";
        });

        root.querySelectorAll("h1,h2,h3,h4,h5,h6").forEach((node) => {
            node.style.lineHeight = "1.35";
            node.style.marginTop = node.style.marginTop || "14px";
            node.style.marginBottom = node.style.marginBottom || "8px";
            node.style.whiteSpace = "normal";
            node.style.wordBreak = "break-word";
            node.style.overflowWrap = "anywhere";
        });

        root.querySelectorAll("pre,code").forEach((node) => {
            node.style.whiteSpace = "pre-wrap";
            node.style.wordBreak = "break-word";
            node.style.overflowWrap = "anywhere";
            node.style.fontFamily = "Consolas, 'Cascadia Mono', 'Courier New', monospace";
            node.style.fontSize = "20pt";
            node.style.lineHeight = "1.45";
            if (node.tagName === "PRE") {
                node.style.display = "block";
                node.style.backgroundColor = "#f8fafc";
                node.style.border = "1px solid #e5e7eb";
                node.style.borderRadius = "6px";
                node.style.padding = "10px 12px";
                node.style.margin = "10px 0";
            }
        });

        root.querySelectorAll("table").forEach((node) => {
            node.style.borderCollapse = "collapse";
            node.style.width = "auto";
            node.style.maxWidth = "980px";
            node.style.whiteSpace = "normal";
        });

        root.querySelectorAll("img").forEach((node) => {
            node.style.maxWidth = "920px";
            node.style.height = "auto";
        });

        return root;
    }

    function buildRichMessageSection(block, index) {
        const role = block?.role || "message";
        const section = document.createElement("section");
        section.setAttribute("data-ai-prompt-bridge-message", String(index + 1));
        section.setAttribute(
            "style",
            "margin:0 0 18px 0;padding:0 0 14px 0;border-bottom:1px solid #e5e7eb;max-width:980px;white-space:normal;word-break:break-word;overflow-wrap:anywhere;"
        );

        if (block?.node) {
            const clone = cleanRichClone(block.node);
            absolutizeImageSources(clone);
            cleanOfficeExportElement(clone);
            normalizeOfficeLayoutStyles(clone);

            const text = cleanExportText(clone.innerText || clone.textContent || "");
            const hasImage = Boolean(clone.querySelector?.("img"));
            if (text || hasImage) {
                section.appendChild(clone);
                return section;
            }
        }

        const bodyText = cleanExportText(block?.text || "");
        if (!bodyText || isNoisyAutoCopyBlockText(bodyText)) {
            return null;
        }

        const body = textToRichBlock(bodyText);
        normalizeOfficeLayoutStyles(body);
        section.appendChild(body);
        return section;
    }


    function textToRichBlock(text) {
        const body = document.createElement("div");
        const paragraphs = paragraphizeText(text);
        let list = null;
        let orderedList = null;

        const flushLists = () => {
            if (list) {
                body.appendChild(list);
                list = null;
            }
            if (orderedList) {
                body.appendChild(orderedList);
                orderedList = null;
            }
        };

        paragraphs.forEach((line) => {
            const clean = cleanExportText(line);
            if (!clean || isNoisyAutoCopyBlockText(clean)) {
                flushLists();
                return;
            }

            if (/^#{1,6}\s+/.test(clean)) {
                flushLists();
                appendTextBlockWithOfficeStyle(body, clean);
                return;
            }

            if (/^[-*•◦○]\s+/.test(clean)) {
                orderedList = null;
                if (!list) list = document.createElement("ul");
                const li = document.createElement("li");
                li.textContent = clean.replace(/^[-*•◦○]\s+/, "");
                list.appendChild(li);
                return;
            }

            if (/^\d+[.)]\s+/.test(clean)) {
                list = null;
                if (!orderedList) orderedList = document.createElement("ol");
                const li = document.createElement("li");
                li.textContent = clean.replace(/^\d+[.)]\s+/, "");
                orderedList.appendChild(li);
                return;
            }

            flushLists();

            if (clean.startsWith("[Image:")) {
                const p = document.createElement("p");
                p.textContent = clean;
                p.style.fontStyle = "italic";
                body.appendChild(p);
                return;
            }

            appendTextBlockWithOfficeStyle(body, clean);
        });

        flushLists();
        cleanOfficeExportElement(body);
        return body;
    }

    function normalizeChatTranscriptMarkers(rawText) {
        let text = safeText(rawText).replace(/\r\n/g, "\n");

        // Add line breaks around compact ChatGPT transcript markers.
        text = text
            .replace(/(正在載入較早的訊息…|正在載入較早的訊息\.\.\.)/g, "\n")
            .replace(/(\d{4}年\d{1,2}月\d{1,2}日\s*(?:上午|下午)\s*\d{1,2}:\d{2})/g, "\n$1\n")
            .replace(/(\d{1,2}月\d{1,2}日週[一二三四五六日天]\s*(?:上午|下午)\d{1,2}:\d{2})/g, "\n$1\n")
            .replace(/你說：/g, "\n__ROLE_USER__\n")
            .replace(/ChatGPT\s*說：/g, "\n__ROLE_ASSISTANT__\n")
            .replace(/Gemini\s*說：/g, "\n__ROLE_ASSISTANT__\n")
            .replace(/Claude\s*說：/g, "\n__ROLE_ASSISTANT__\n")
            .replace(/DeepSeek\s*說：/g, "\n__ROLE_ASSISTANT__\n");

        return text;
    }

    function parseRoleBlocksFromText(rawText) {
        const text = normalizeChatTranscriptMarkers(rawText);
        const lines = text.split("\n").map((line) => line.trim());
        const blocks = [];
        let currentRole = null;
        let buffer = [];

        const flush = () => {
            const body = cleanExportMultiline(buffer.join("\n"));
            if (currentRole && body && body.length >= 2 && !isNoisyAutoCopyBlockText(body)) {
                blocks.push({ role: currentRole, text: body });
            }
            buffer = [];
        };

        lines.forEach((line) => {
            if (!line) return;

            if (line === "__ROLE_USER__") {
                flush();
                currentRole = "user";
                return;
            }

            if (line === "__ROLE_ASSISTANT__") {
                flush();
                currentRole = "assistant";
                return;
            }

            const cleaned = cleanExportLine(line);
            if (!cleaned || isNoisyAutoCopyBlockText(cleaned)) {
                return;
            }

            if (!currentRole) {
                return;
            }

            buffer.push(cleaned);
        });

        flush();

        const deduped = [];
        const seen = new Set();
        blocks.forEach((block) => {
            const key = `${block.role}:${block.text.slice(0, 500)}`;
            if (seen.has(key)) return;
            seen.add(key);
            deduped.push(block);
        });

        return deduped;
    }

    function getMessageContentRoot(node) {
        if (!node || !node.querySelectorAll) return node || null;

        // For ChatGPT assistant messages, the useful answer body is usually inside markdown/prose.
        const richSelectors = [
            ".markdown",
            ".prose",
            "[class*='markdown']",
            "[class*='prose']",
            "[data-message-author-role='assistant'] .markdown",
            "[data-message-author-role='assistant'] .prose"
        ];

        const richCandidates = [];
        richSelectors.forEach((selector) => {
            try {
                node.querySelectorAll(selector).forEach((candidate) => {
                    const text = cleanExportMultiline(candidate.innerText || candidate.textContent || "");
                    const hasMedia = Boolean(candidate.querySelector("img,table,pre,code,ul,ol,blockquote"));
                    if ((text && text.length >= 2) || hasMedia) {
                        richCandidates.push({ candidate, score: text.length + (hasMedia ? 500 : 0) });
                    }
                });
            } catch (_) {}
        });

        if (richCandidates.length) {
            richCandidates.sort((a, b) => a.score - b.score);
            return richCandidates[richCandidates.length - 1].candidate;
        }

        // For user bubbles, there may be no markdown/prose. Prefer the smallest meaningful visible text container.
        const contentSelectors = [
            "[data-testid*='message']",
            "[class*='message-content']",
            "[class*='text-message']",
            "[class*='content']",
            "p",
            "div"
        ];

        const containers = [];
        contentSelectors.forEach((selector) => {
            try {
                node.querySelectorAll(selector).forEach((candidate) => {
                    if (candidate.closest?.("button,nav,aside,header,footer,form,textarea,input,select")) return;
                    const text = cleanExportMultiline(candidate.innerText || candidate.textContent || "");
                    if (!text || text.length < 2) return;
                    if (isNoisyAutoCopyBlockText(text)) return;
                    const rect = candidate.getBoundingClientRect?.();
                    const area = rect ? Math.max(1, rect.width * rect.height) : 1;
                    containers.push({ candidate, text, area, len: text.length });
                });
            } catch (_) {}
        });

        if (containers.length) {
            // Prefer a compact container for user text; avoid giant ancestors.
            containers.sort((a, b) => {
                const aScore = a.len * 10 - Math.min(a.area, 500000) / 1000;
                const bScore = b.len * 10 - Math.min(b.area, 500000) / 1000;
                return bScore - aScore;
            });
            return containers[0].candidate;
        }

        return node;
    }


    function getSessionBlocksFromDom() {
        const blocks = [];
        const seen = new Set();

        try {
            const roleNodes = Array.from(document.querySelectorAll('[data-message-author-role]'));
            roleNodes.forEach((node) => {
                const role = node.getAttribute("data-message-author-role") || "message";
                if (!["user", "assistant", "tool"].includes(role)) return;

                const root = getMessageContentRoot(node) || getPrimaryContentRoot(node);
                const text = cleanExportText(root.innerText || root.textContent || "");
                const hasImage = Boolean(root.querySelector?.("img"));
                if ((!text || text.length < 2) && !hasImage) return;

                const key = `${role}:${text.slice(0, 500)}`;
                if (seen.has(key)) return;
                seen.add(key);

                blocks.push({ role, text, node: root });
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] role-node session extraction failed", error);
        }

        if (blocks.length >= 2) {
            return blocks;
        }

        // v1.75: Newer ChatGPT layouts may not expose stable data-message-author-role.
        // Use rich DOM message candidates before falling back to plain text.
        const domCandidates = collectDomMessageCandidates();
        if (domCandidates.length >= 1) {
            return domCandidates;
        }

        return blocks;
    }

    function getFullSessionBlocks() {
        const domBlocks = getSessionBlocksFromDom();
        if (domBlocks.length >= 1) return domBlocks;

        const main = document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
        const raw = safeText(main?.innerText || document.body.innerText || "");
        const parsed = parseRoleBlocksFromText(raw);

        if (parsed.length >= 1) return parsed;

        const rawSession = getCurrentSessionText();
        return parseRoleBlocksFromText(rawSession);
    }

    function roleBlocksToRawBlocks(blocks) {
        return blocks
            .map((block) => {
                const role = block.role || "message";
                const text = cleanExportText(block.text || "");
                if (!text) return "";
                return `## ${role}\n${text}`;
            })
            .filter(Boolean);
    }


    function splitRawSessionIntoBlocks(rawText) {
        const parsed = parseRoleBlocksFromText(rawText);
        if (parsed.length >= 1) {
            return roleBlocksToRawBlocks(parsed);
        }

        const text = safeText(rawText).replace(/\r\n/g, "\n").trim();
        if (!text) return [];

        const byRule = text
            .split(/\n\s*---\s*\n/g)
            .map((x) => cleanExportText(x.trim()))
            .filter((block) => {
                if (!block) return false;
                if (/^##\s+\w+\s*$/i.test(block)) return false;
                if (isNoisyAutoCopyBlockText(block)) return false;
                return block.length >= 2;
            });

        return byRule.length ? byRule : [cleanExportText(text)].filter(Boolean);
    }

    function createTranscriptBlockFromText(rawBlock, index) {
        let role = "message";
        let bodyText = cleanExportText(rawBlock.trim());

        const roleMatch = bodyText.match(/^##\s+([A-Za-z\u4e00-\u9fff_-]+)\s*\n([\s\S]*)$/);
        if (roleMatch) {
            role = roleMatch[1].toLowerCase();
            bodyText = cleanExportText(roleMatch[2].trim());
        }

        if (!bodyText || isNoisyAutoCopyBlockText(bodyText)) {
            return null;
        }

        const section = document.createElement("section");
        section.setAttribute("data-ai-prompt-bridge-message", String(index + 1));
        section.setAttribute("style", "margin:14px 0 18px 0;padding:8px 0 12px 0;border-bottom:1px solid #e5e7eb;max-width:980px;white-space:normal;");

        const heading = document.createElement("h3");
        heading.textContent = getRoleLabel(role);
        heading.setAttribute("style", "font-weight:700;margin:8px 0 10px;color:#6b7280;font-size:12pt;line-height:1.35;");
        section.appendChild(heading);

        const body = textToRichBlock(bodyText);
        if (!cleanExportText(body.innerText || body.textContent || "")) {
            return null;
        }
        applyOneNoteInlineStyles(body);
        section.appendChild(body);

        return section;
    }


    function createTranscriptBlock(role, sourceNode, index) {
        const section = document.createElement("section");
        section.setAttribute("data-ai-prompt-bridge-message", String(index + 1));
        section.setAttribute("style", "margin:14px 0;padding:10px 0;border-bottom:1px solid #e5e7eb;");

        const heading = document.createElement("h2");
        heading.textContent = `${index + 1}. ${getRoleLabel(role)}`;
        heading.setAttribute("style", "font-weight:700;margin:10px 0 8px;color:#111111;");
        section.appendChild(heading);

        const body = cleanRichClone(sourceNode);
        absolutizeImageSources(body);
        applyOneNoteInlineStyles(body);
        section.appendChild(body);

        return section;
    }

    function collectChatGPTTranscriptNodes() {
        const nodes = [];
        document.querySelectorAll('[data-message-author-role]').forEach((node) => {
            const role = node.getAttribute("data-message-author-role") || "";
            if (!["user", "assistant", "tool"].includes(role)) return;

            const root = getPrimaryContentRoot(node);
            const text = cleanExportText(root.innerText || root.textContent || "");
            const hasImage = root.querySelector("img");
            if (text.length < 2 && !hasImage) return;

            nodes.push({ role, node: root });
        });
        return nodes;
    }

    function collectGenericTranscriptNodes() {
        const site = getSiteName();
        const selectorsBySite = {
            Gemini: [
                "user-query",
                "message-content",
                ".message-content",
                "model-response",
                "render-viewer"
            ],
            Claude: [
                '[data-testid*="user-message"]',
                '[data-testid*="assistant-message"]',
                '[data-testid*="message"]',
                ".prose"
            ],
            DeepSeek: [
                ".ds-markdown",
                ".markdown",
                "[class*='message']"
            ],
            Perplexity: [
                ".prose",
                "[class*='answer']",
                "[class*='query']"
            ]
        };

        const selectors = selectorsBySite[site] || [
            ".markdown",
            ".prose",
            "[class*='message']",
            "article"
        ];

        const nodes = [];
        const seen = new Set();

        selectors.forEach((selector) => {
            try {
                document.querySelectorAll(selector).forEach((node) => {
                    if (seen.has(node)) return;
                    const text = normalizeText(node.innerText || node.textContent || "");
                    const hasImage = node.querySelector("img");
                    if (text.length < 10 && !hasImage) return;

                    seen.add(node);
                    nodes.push({ role: "message", node });
                });
            } catch (error) {
                console.warn("[AI Prompt Bridge] transcript selector failed", selector, error);
            }
        });

        return nodes;
    }

    function getOfficialRoleDomBlocks() {
        const blocks = [];

        try {
            Array.from(document.querySelectorAll('[data-message-author-role]')).forEach((node, index) => {
                const role = node.getAttribute("data-message-author-role") || "message";
                if (!["user", "assistant", "tool"].includes(role)) return;

                const root = getMessageContentRoot(node) || getPrimaryContentRoot(node) || node;
                const text = cleanExportMultiline(root.innerText || root.textContent || "");
                const hasImage = Boolean(root.querySelector?.("img"));
                if ((!text || text.length < 2) && !hasImage) return;

                blocks.push({ role, node: root, text, order: index });
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] official role DOM extraction failed", error);
        }

        // Only remove exact adjacent duplicates caused by mirrored DOM, not different roles.
        const filtered = [];
        blocks.forEach((block) => {
            const prev = filtered[filtered.length - 1];
            if (prev && prev.role === block.role && prev.text === block.text) return;
            filtered.push(block);
        });

        return filtered;
    }

    function getRawMainTranscriptText() {
        const main = document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
        return safeText(main?.innerText || document.body.innerText || "");
    }


    function getFullSessionRichDomBlocks() {
        const blocks = [];
        const seen = new Set();

        const pushBlock = (role, node, order) => {
            if (!node) return;

            const root = getMessageContentRoot(node) || getPrimaryContentRoot(node) || node;
            const text = cleanExportText(root.innerText || root.textContent || "");
            const hasImage = Boolean(root.querySelector?.("img"));
            if ((!text || text.length < 2) && !hasImage) return;

            const key = `${role}:${text.slice(0, 600)}`;
            if (seen.has(key)) return;
            seen.add(key);

            blocks.push({ role, node: root, text, order });
        };

        try {
            // Best path: official ChatGPT roles. This preserves user questions and assistant answers.
            Array.from(document.querySelectorAll('[data-message-author-role]')).forEach((node, index) => {
                const role = node.getAttribute("data-message-author-role") || "message";
                if (!["user", "assistant", "tool"].includes(role)) return;
                pushBlock(role, node, index);
            });

            if (blocks.length >= 2) {
                blocks.sort((a, b) => a.order - b.order);
                return blocks;
            }

            // Fallback: conversation turns / articles. Infer role but still keep both sides.
            const candidates = [];
            const selectors = [
                "article",
                "[data-testid*='conversation-turn']",
                "[data-testid*='message']",
                "[class*='conversation-turn']",
                "[class*='group\\/conversation-turn']"
            ];

            const seenElements = new Set();
            selectors.forEach((selector) => {
                try {
                    document.querySelectorAll(selector).forEach((element) => {
                        if (seenElements.has(element)) return;
                        seenElements.add(element);
                        if (!isGoodMessageDomCandidate(element)) return;

                        const rect = element.getBoundingClientRect();
                        const text = cleanExportText(element.innerText || element.textContent || "");
                        if (!text && !element.querySelector("img")) return;

                        candidates.push({
                            element,
                            text,
                            top: rect.top + window.scrollY
                        });
                    });
                } catch (error) {
                    console.warn("[AI Prompt Bridge] full session DOM selector failed", selector, error);
                }
            });

            candidates.sort((a, b) => a.top - b.top);

            candidates.forEach((item, index) => {
                const role = inferMessageRoleFromElement(item.element, index);
                pushBlock(role, item.element, item.top);
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] full session rich DOM extraction failed", error);
        }

        blocks.sort((a, b) => a.order - b.order);
        return blocks;
    }

    function buildChatLikeMessageSection(block, index) {
        const role = block?.role || "message";
        const section = document.createElement("section");
        section.setAttribute("data-ai-prompt-bridge-message", String(index + 1));
        section.setAttribute(
            "style",
            "margin:0 0 22px 0;padding:0;max-width:980px;white-space:normal;word-break:break-word;overflow-wrap:anywhere;clear:both;"
        );

        let clone = null;

        if (role === "user") {
            // User prompt should be clean and complete. Do not clone broad user wrapper UI.
            clone = document.createElement("div");
            const userText = cleanExportMultiline(block?.text || block?.node?.innerText || block?.node?.textContent || "");
            paragraphizeText(userText).forEach((line) => {
                const p = document.createElement("p");
                p.textContent = line;
                p.style.margin = "0 0 6px 0";
                clone.appendChild(p);
            });
        } else {
            clone = block?.node ? cleanRichClone(block.node) : textToRichBlock(block?.text || "");
            absolutizeImageSources(clone);
            cleanOfficeExportElement(clone);
            normalizeOfficeLayoutStyles(clone);
        }

        const text = cleanExportMultiline(clone.innerText || clone.textContent || "");
        const hasImage = Boolean(clone.querySelector?.("img"));
        if (!text && !hasImage) return null;

        if (role === "user") {
            const bubbleRow = document.createElement("div");
            bubbleRow.setAttribute(
                "style",
                "width:100%;text-align:right;margin:10px 0 18px 0;clear:both;"
            );

            const bubble = document.createElement("div");
            bubble.setAttribute(
                "style",
                [
                    "display:inline-block",
                    "text-align:left",
                    "max-width:760px",
                    "background:#eef6ff",
                    "border-radius:18px",
                    "padding:10px 16px",
                    "font-family:'Microsoft JhengHei','Segoe UI',Arial,sans-serif",
                    "font-size:20pt",
                    "line-height:1.55",
                    "color:#111111",
                    "white-space:normal",
                    "word-break:break-word",
                    "overflow-wrap:anywhere"
                ].join(";")
            );
            bubble.appendChild(clone);
            bubbleRow.appendChild(bubble);
            section.appendChild(bubbleRow);
            return section;
        }

        const body = document.createElement("div");
        body.setAttribute(
            "style",
            [
                "margin:10px 0 20px 0",
                "max-width:900px",
                "font-family:'Microsoft JhengHei','Segoe UI',Arial,sans-serif",
                "font-size:20pt",
                "line-height:1.55",
                "color:#111111",
                "white-space:normal",
                "word-break:break-word",
                "overflow-wrap:anywhere"
            ].join(";")
        );
        body.appendChild(clone);
        section.appendChild(body);
        return section;
    }

    function isLayoutVisibleEnough(element) {
        if (!element || !element.getBoundingClientRect) return false;
        const rect = element.getBoundingClientRect();
        if (rect.width <= 0 || rect.height <= 0) return false;
        const style = window.getComputedStyle ? window.getComputedStyle(element) : null;
        if (style && (style.display === "none" || style.visibility === "hidden")) return false;
        return true;
    }

    function isInsideExportNoise(element) {
        if (!element || !element.closest) return true;
        return Boolean(
            element.closest(`#${PANEL_ID}`) ||
            element.closest(`#${BUBBLE_ID}`) ||
            element.closest("#ai-prompt-bridge-startup-probe") ||
            element.closest("button,svg,textarea,input,select,form,nav,aside,header,footer,[contenteditable='true']") ||
            element.closest('[data-testid*="composer"]')
        );
    }

    function isUserBubbleLike(element) {
        if (!element || !element.getBoundingClientRect) return false;

        const rect = element.getBoundingClientRect();
        const viewportWidth = window.innerWidth || document.documentElement.clientWidth || 1200;

        if (rect.left < viewportWidth * 0.32) {
            return false;
        }

        let node = element;
        let depth = 0;
        while (node && node !== document.body && depth < 8) {
            try {
                const style = window.getComputedStyle(node);
                const bg = style?.backgroundColor || "";
                const radius = parseFloat(style?.borderRadius || "0");

                // ChatGPT user bubble is usually a light blue / tinted rounded bubble.
                if (
                    radius >= 8 &&
                    (
                        /rgb\(\s*219\s*,\s*234\s*,\s*254\s*\)/.test(bg) ||
                        /rgb\(\s*239\s*,\s*246\s*,\s*255\s*\)/.test(bg) ||
                        /rgb\(\s*224\s*,\s*242\s*,\s*254\s*\)/.test(bg) ||
                        /rgba?\(\s*\d+\s*,\s*\d+\s*,\s*\d+/.test(bg)
                    )
                ) {
                    // Avoid white/transparent assistant body.
                    if (!/rgba?\(\s*255\s*,\s*255\s*,\s*255/.test(bg) && !/rgba?\(\s*0\s*,\s*0\s*,\s*0\s*,\s*0\s*\)/.test(bg)) {
                        return true;
                    }
                }
            } catch (_) {}
            node = node.parentElement;
            depth += 1;
        }

        // Fallback: short right-side bubble-like text.
        const text = cleanExportMultiline(element.innerText || element.textContent || "");
        return rect.left > viewportWidth * 0.45 && text.length > 1 && text.length < 1200;
    }

    function inferRoleFromBlockElement(element) {
        const roleNode = element.closest?.("[data-message-author-role]");
        const role = roleNode?.getAttribute?.("data-message-author-role");
        if (role === "user" || role === "assistant" || role === "tool") return role;

        return isUserBubbleLike(element) ? "user" : "assistant";
    }

    function shouldSkipNestedStructuredBlock(element, selectedSet) {
        const listParent = element.parentElement?.closest?.("ol,ul");
        if ((element.tagName === "LI") && listParent && selectedSet.has(listParent)) {
            return true;
        }

        // If a parent blockquote/pre/table is selected, skip inner children.
        const parentBlock = element.parentElement?.closest?.("blockquote,pre,table");
        if (parentBlock && selectedSet.has(parentBlock)) {
            return true;
        }

        return false;
    }

    function collectStructuredDomTranscriptBlocks() {
        const main = document.querySelector("main") || document.querySelector('[role="main"]') || document.body;
        if (!main) return [];

        const selector = [
            "h1", "h2", "h3", "h4",
            "p",
            "ol", "ul",
            "blockquote",
            "table",
            "pre"
        ].join(",");

        const rawElements = Array.from(main.querySelectorAll(selector))
            .filter((element) => {
                if (!isLayoutVisibleEnough(element)) return false;
                if (isInsideExportNoise(element)) return false;

                const text = cleanExportMultiline(element.innerText || element.textContent || "");
                const hasMedia = Boolean(element.querySelector("img,table,pre,code"));
                if ((!text || text.length < 2) && !hasMedia) return false;
                if (isNoisyAutoCopyBlockText(text)) return false;

                return true;
            });

        const selectedSet = new Set(rawElements);
        const elements = rawElements
            .filter((element) => !shouldSkipNestedStructuredBlock(element, selectedSet))
            .map((element) => {
                const rect = element.getBoundingClientRect();
                return {
                    element,
                    role: inferRoleFromBlockElement(element),
                    text: cleanExportMultiline(element.innerText || element.textContent || ""),
                    top: rect.top + window.scrollY,
                    left: rect.left,
                    height: rect.height
                };
            })
            .sort((a, b) => a.top - b.top || a.left - b.left);

        if (!elements.length) return [];

        const blocks = [];
        let current = null;
        let lastTop = null;

        const flush = () => {
            if (!current || !current.items.length) {
                current = null;
                return;
            }

            const wrapper = document.createElement("div");
            current.items.forEach((item) => {
                const cloned = cleanRichClone(item.element);
                absolutizeImageSources(cloned);
                cleanOfficeExportElement(cloned);
                normalizeOfficeLayoutStyles(cloned);
                wrapper.appendChild(cloned);
            });

            const text = cleanExportMultiline(wrapper.innerText || wrapper.textContent || "");
            if (text || wrapper.querySelector("img,table,pre,code")) {
                blocks.push({
                    role: current.role,
                    node: wrapper,
                    text,
                    order: current.order
                });
            }
            current = null;
        };

        elements.forEach((item, index) => {
            const roleChanged = current && current.role !== item.role;

            // v1.75:
            // Do not split assistant answers by visual gap. ChatGPT answers often contain
            // code blocks, paragraphs, and explanations separated by large vertical spacing.
            // Splitting by gap caused Alt+W to copy only the last 118 chars.
            if (!current || roleChanged || item.role === "user") {
                flush();
                current = {
                    role: item.role,
                    items: [item],
                    order: item.top
                };
            } else {
                current.items.push(item);
            }

            lastTop = item.top + item.height;
        });

        flush();

        // Remove exact duplicate neighboring blocks only.
        const filtered = [];
        blocks.forEach((block) => {
            const prev = filtered[filtered.length - 1];
            if (prev && prev.role === block.role && prev.text === block.text) return;
            filtered.push(block);
        });

        return filtered;
    }


    function buildFullSessionTranscriptElement() {
        const transcript = document.createElement("div");
        transcript.setAttribute("data-ai-prompt-bridge-transcript", "1");
        transcript.setAttribute(
            "style",
            "font-family:'Microsoft JhengHei','Segoe UI',Arial,sans-serif;font-size:20pt;line-height:1.55;color:#111111;max-width:980px;white-space:normal;word-break:break-word;overflow-wrap:anywhere;"
        );

        // v1.75:
        // Alt+N must behave like "Alt+W for every loaded message".
        // 1) Official role DOM if available.
        // 2) Structured DOM blocks preserving p/ol/ul/blockquote/table/pre if role DOM is unavailable.
        // 3) Raw text parser only as the last fallback.
        const unified = buildUnifiedSessionTranscript();
        if (unified) return unified.transcript;
        let blocks = getOfficialRoleDomBlocks();

        if (blocks.length < 2) {
            const structured = collectStructuredDomTranscriptBlocks();
            if (structured.length >= 2) {
                blocks = structured;
            }
        }

        if (blocks.length < 1) {
            const parsed = parseRoleBlocksFromText(getRawMainTranscriptText());
            if (parsed.length >= 1) {
                blocks = parsed;
            }
        }

        let realIndex = 0;
        blocks.forEach((block) => {
            const section = buildChatLikeMessageSection(block, realIndex);
            if (section) {
                transcript.appendChild(section);
                realIndex += 1;
            }
        });

        return transcript;
    }

    function richElementToPlainText(root, office = false) {
        const lines = [];
        const walk = (node) => {
            if (!node) return;
            if (node.nodeType === Node.TEXT_NODE) {
                const text = cleanExportText(node.textContent || "");
                if (text) lines.push(text);
                return;
            }
            if (node.nodeType !== Node.ELEMENT_NODE) return;

            const tag = node.tagName ? node.tagName.toLowerCase() : "";
            if (office && tag === 'pre') {
                lines.push('\n\n'+node.textContent+'\n\n');
                return;
            }
            if (office && tag === 'br') { lines.push('\n'); return; }
            if (tag === "img") {
                const alt = node.getAttribute("alt") || "image";
                if (node.dataset.apbRoundPng) { lines.push('[流程圖] '+alt); return; }
                const src = node.getAttribute("src") || "";
                lines.push(`[Image: ${alt}${src ? " | " + src : ""}]`);
                return;
            }

            if (tag === "table") {
                // The HTML clipboard keeps an editable table. The plain text
                // flavor must retain columns rather than flatten every cell.
                const tableLines = [...node.querySelectorAll('tr')].map(row =>
                    [...row.querySelectorAll('th,td')]
                        .map(cell => cleanExportText(cell.textContent || '').replace(/\s+/g,' ').trim())
                        .join('\t'));
                lines.push('\n' + tableLines.join('\n') + '\n');
                return;
            }
            if (tag === "a") {
                const text = normalizeText(node.innerText || node.textContent || "");
                const href = node.getAttribute("href") || "";
                if (text || href) {
                    lines.push(`${text || "Link"}${href ? " (" + href + ")" : ""}`);
                }
                return;
            }

            node.childNodes.forEach(walk);
            if (["p", "div", "section", "li", "h1", "h2", "h3", "h4", "h5", "h6", "tr"].includes(tag)) {
                lines.push(office ? (tag==='p'?'\n\n':'\n') : "\\n");
            }
        };

        walk(root);
        if (office) {
            let output='';
            for (const piece of lines) {
                if (!piece) continue;
                if (output.endsWith('\n') && piece.startsWith('\n')) {
                    output=output.trimEnd()+'\n\n'+piece.replace(/^\n+/,'');
                } else {
                    if (output && !output.endsWith('\n') && !piece.startsWith('\n')) output+=' ';
                    output+=piece;
                }
            }
            return output.trim();
        }
        return normalizeText(lines.join(" "));
    }

    function numberedRounds(blocks) {
        const rounds = [];
        for (const block of blocks) {
            if (block.role === 'user') rounds.push([block]);
            if (block.role === 'assistant' && rounds.length) rounds[rounds.length - 1].push(block);
        }
        return rounds;
    }

    // Per-document snapshots. Never persist chat history or hold live page anchors.
    const pickerCache = new Map();
    let pickerJob = null;
    function closePickerJob() {
        const job = pickerJob;
        if (!job) return;
        pickerJob = null;
        clearInterval(job.timer);
        job.dialog?.close();
        job.dialog?.remove();
    }
    function checkPickerPage() {
        if (pickerJob && (location.href !== pickerJob.url || !pickerJob.main.isConnected)) closePickerJob();
    }
    window.navigation?.addEventListener('currententrychange', checkPickerPage);
    window.addEventListener('popstate', checkPickerPage);
    window.addEventListener('pagehide', () => { closePickerJob(); pickerCache.clear(); });
    function pickerSnapshot(round) {
        return round.map(({role,text,node}) => ({role,text,node:node.cloneNode(true)}));
    }
    async function scanChatGPTRounds(scope, job) {
        const flowCache = new WeakMap();
        const read = () => numberedRounds(collectChatGPTBoundedTurns(false, scope, true, null, false, flowCache));
        const initial = read();
        const anchor = initial[0]?.[0].node || scope.querySelector('[data-turn-key],article') || scope;
        let scroller = anchor.parentElement;
        while (scroller && !(scroller.scrollHeight > scroller.clientHeight + 2 &&
            /auto|scroll|overlay/.test(getComputedStyle(scroller).overflowY))) scroller = scroller.parentElement;
        scroller ||= document.scrollingElement;
        if (!scroller?.clientHeight || scroller.scrollHeight <= scroller.clientHeight + 2) return initial;

        const originalTop = scroller.scrollTop;
        const ordered = new Map();
        const pause = ms => new Promise(resolve => setTimeout(resolve, ms));
        const atTarget = () => job === pickerJob && location.href === job.url && scope.isConnected;
        async function waitVisible(ms) {
            await pause(ms);
            while (atTarget() && document.hidden) await pause(200);
            return atTarget();
        }
        const move = y => scroller.scrollTo({top:y, behavior:'instant'});
        function capture(batch) {
            for (const round of batch) {
                const user = round[0].node;
                const marker = user.closest('[data-turn-key],[data-message-id],[data-chatgpt-search-message-ids]') ||
                    user.querySelector('[data-message-id],[data-chatgpt-search-message-ids]');
                const key = marker?.getAttribute('data-chatgpt-search-message-ids') ||
                    marker?.getAttribute('data-message-id') || marker?.getAttribute('data-turn-key') ||
                    user.closest('[data-testid^="conversation-turn-"]')?.getAttribute('data-testid') || user;
                const prev = ordered.get(key);
                if (!prev || round.length > prev.length ||
                    (round.length === prev.length && round.at(-1).text.length > prev.at(-1).text.length)) {
                    ordered.set(key, pickerSnapshot(round));
                }
            }
        }
        toast('Alt+J 正在讀取對話歷史，完成後會回到原位置。');
        try {
            // Reaching the top can prepend older pages and move the scroll anchor.
            let height = -1;
            for (let attempt = 0; attempt < 24 && atTarget(); attempt++) {
                move(0);
                if (!await waitVisible(550)) return [];
                if (scroller.scrollTop <= 1 && height === scroller.scrollHeight) break;
                height = scroller.scrollHeight;
            }
            while (atTarget()) {
                capture(read());
                const remaining = scroller.scrollHeight - scroller.clientHeight - scroller.scrollTop;
                if (remaining <= 2) {
                    if (!await waitVisible(350)) return [];
                    if (!atTarget()) return [];
                    capture(read());
                    if (scroller.scrollHeight - scroller.clientHeight - scroller.scrollTop <= 2) break;
                }
                const before = scroller.scrollTop;
                move(before + Math.max(1, Math.floor(scroller.clientHeight * 0.85)));
                if (!await waitVisible(130)) return [];
                if (scroller.scrollTop <= before + 0.5 && scroller.scrollHeight-scroller.clientHeight-scroller.scrollTop>2)
                    throw new Error('scroll stalled');
            }
            if (!atTarget()) return [];
            return ordered.size ? [...ordered.values()] : initial;
        } finally {
            if (atTarget()) move(originalTop);
        }
    }

    async function showRoundPicker(refresh = false) {
        checkPickerPage();
        if (pickerJob || document.hidden) return;
        const id = 'ai-prompt-bridge-round-picker';
        const originalUrl = location.href;
        const site = getSiteName();
        let scope = latestChatGPTThread();
        if (site === 'ChatGPT' && !scope) {
            const mains = [...document.querySelectorAll('main,[role="main"]')].filter(isActiveChatGPTContainer);
            const outer = mains.filter(main => !mains.some(other => other !== main && other.contains(main)));
            if (outer.length === 1) scope = outer[0];
        }
        if (!scope) return toast('請等待對話載入後再按 Alt+J。');
        const main = scope.closest('main,[role="main"]') || scope;
        const job = pickerJob = {url:originalUrl,main};
        job.timer = setInterval(checkPickerPage, 250);
        const current = () => pickerJob === job && location.href === originalUrl && main.isConnected;
        try {
            await openPicker();
        } catch (error) {
            console.warn('[AI Prompt Bridge] Alt+J',error);
            if (current()) toast('Alt+J 掃描失敗，請稍後重試。');
        } finally {
            if (pickerJob === job && !job.dialog?.open) closePickerJob();
        }
        async function openPicker() {
            let blocks = [];
            let scanned, entry;
            const chat = site === 'ChatGPT';
            const key = chat && /\/c\/[^/]+/.test(location.pathname) ? originalUrl : null;
            const old = key && pickerCache.get(key);
            const reuse = old && refresh !== true;
            if (chat) {
                if (reuse) {
                    entry = old;
                    scanned = entry.rounds;
                } else {
                    if (!isLatestChatGPTAnswerReady()) return toast('回答生成中，請完成後再掃描。');
                    scanned = await scanChatGPTRounds(main, job);
                    if (!current() || document.hidden) return;
                    if (!isLatestChatGPTAnswerReady()) return toast('生成中，這次掃描未儲存。');
                    entry = {time:new Date().toLocaleTimeString(),top:old?.top || 0,last:0};
                    if (key && scanned.length) {
                        entry.rounds = scanned.map(r => r[0].anchor ? pickerSnapshot(r) : r);
                        scanned = entry.rounds;
                        entry.size = scanned.reduce((n,r)=>n+r.reduce((v,b)=>v+b.node.outerHTML.length,0),0);
                    }
                }
                if (key && scanned.length) {
                    pickerCache.delete(key);
                    pickerCache.set(key,entry);
                    while (pickerCache.size > 4 || (pickerCache.size > 1 &&
                        [...pickerCache.values()].reduce((n,v)=>n+v.size,0)>12000000))
                        pickerCache.delete(pickerCache.keys().next().value);
                }
            } else if (scope && site === 'Gemini') {
                blocks = getUnifiedConversationBlocks(scope);
            } else if (scope) {
                const users = '[data-message-author-role="user"],[data-testid="user-message"]';
                const answers = '[data-message-author-role="assistant"],[data-testid="assistant-message"],.font-claude-message';
                const roles = users + ',' + answers;
                blocks = [...scope.querySelectorAll(roles)]
                    .filter(node => !node.parentElement.closest(roles) && isActiveChatGPTContainer(node))
                    .map(node => ({node, role:node.matches(users) ? 'user' : 'assistant', text:node.innerText.trim()}));
            }
            const rounds = scanned || numberedRounds(blocks);
            if (!rounds.length) {
                alert('目前頁面無法辨識問答回合。請先開啟對話並載入訊息。');
                return;
            }
            const dialog = document.createElement('dialog');
            job.dialog = dialog;
            dialog.id = id;
            dialog.style.cssText = 'width:min(620px,88vw);max-height:80vh;margin:auto;padding:18px;border:1px solid #aaa;border-radius:10px;background:white;color:#222;font:15px/1.5 system-ui;';
            const heading = document.createElement('strong');
            heading.id = id + '-title';
            heading.textContent = '選擇問答回合（已載入 ' + rounds.length + ' 輪）';
            dialog.setAttribute('aria-labelledby', heading.id);
            const list = document.createElement('ol');
            list.style.cssText = 'max-height:48vh;overflow:auto;padding-left:3em;list-style:decimal;margin:10px 0;';
            const form = document.createElement('form');
            form.style.cssText = 'display:flex;gap:10px;align-items:center;flex-wrap:wrap;';
            const input = document.createElement('input');
            input.type = 'text';
            input.inputMode = 'numeric';
            input.placeholder = '輸入編號，按 Enter 複製';
            input.setAttribute('aria-label', '問答回合編號');
            input.style.cssText = 'width:15em;padding:5px;border:1px solid #aaa;';
            const status = document.createElement('div');
            status.setAttribute('role', 'status');
            let copying = false;
            async function select(number) {
                if (copying) return;
                if (!current() || !dialog.open || document.hidden) {
                    dialog.close();
                    alert('目前對話已切換，請重新按 Alt+J。');
                    return;
                }
                const round = rounds[number-1];
                if (!round || round.length < 2) {
                    status.textContent = round ? '這一輪尚無可辨識的回答。' : '請輸入 1 到 ' + rounds.length + ' 的整數。';
                    input.select();
                    return;
                }
                copying = true;
                if (entry) entry.top = list.scrollTop;
                try {
                    if (await copyFullSessionRichTextForOffice('第 ' + number + ' 輪', round, current) && current()) {
                        if (entry) entry.last = number;
                        dialog.close();
                    }
                } catch (_) {
                    status.textContent = '剪貼簿寫入失敗，請再試一次。';
                } finally { copying = false; }
            }
            const preview = block => (block.text || '').replace(/\s+/g,' ').trim().slice(0,88) || '圖片或附件';
            rounds.forEach((round, index) => {
                const li = document.createElement('li');
                const button = document.createElement('button');
                button.type = 'button';
                button.style.cssText = 'text-align:left;white-space:pre-line;padding:6px;color:inherit;background:transparent;width:100%;border:0;border-bottom:1px solid #ddd;';
                button.textContent = '問　' + preview(round[0]) + '\n答　' + (round[1] ? preview(round[1]) : '尚無回答');
                if (entry?.last === index+1) {
                    button.style.background = '#dcfce7';
                    button.textContent = '上次複製 · ' + button.textContent;
                }
                button.addEventListener('click', () => select(index+1));
                const details = document.createElement('details');
                const summary = document.createElement('summary');
                summary.textContent = '預覽第 ' + (index + 1) + ' 輪全文';
                summary.style.cssText = 'cursor:pointer;color:#24539a;padding:4px 0;';
                details.append(summary);
                details.addEventListener('toggle', () => {
                    if (!details.open || details.children.length > 1) return;
                    for (const block of round) {
                        const label = document.createElement('strong');
                        label.textContent = block.role === 'user' ? '問題' : '回答';
                        const body = document.createElement('div');
                        body.style.cssText = 'white-space:pre-wrap;overflow-wrap:anywhere;font-size:14px;line-height:1.6;margin:2px 0 12px;';
                        body.textContent = block.text || '圖片或附件';
                        details.append(label, body);
                    }
                });
                li.append(button, details);
                list.append(li);
            });
            const submit = document.createElement('button');
            submit.type = 'submit';
            submit.textContent = '複製';
            const close = document.createElement('button');
            close.type = 'button';
            close.textContent = '取消';
            close.onclick = () => dialog.close();
            form.onsubmit = event => {
                event.preventDefault();
                const digits = input.value.trim();
                select(/^\d+$/.test(digits) ? Number(digits) : 0);
            };
            form.append(input, submit, close);
            dialog.append(heading);
            if (chat) {
                const notice = document.createElement('div');
                notice.style.cssText = 'color:#475569;font-size:13px;margin-top:6px';
                notice.textContent = (reuse ? '快取' : '掃描') + ' · ' + entry.time +
                    (entry.last ? ' · 上次複製第 ' + entry.last + ' 輪' : '') +
                    '。新增或修改問答後，請重新掃描。';
                const again = document.createElement('button');
                again.type = 'button';
                again.textContent = '重新掃描';
                again.style.cssText = 'background:#0f766e;color:white;padding:5px 10px;border-radius:5px;cursor:pointer';
                again.onclick = () => {
                    if (!current() || copying) return;
                    entry.top = list.scrollTop;
                    closePickerJob();
                    showRoundPicker(true);
                };
                form.append(again);
                dialog.append(notice);
                list.addEventListener('scroll', () => { if (dialog.open) entry.top = list.scrollTop; });
            }
            dialog.append(list, form, status);
            dialog.addEventListener('close', () => {
                if (pickerJob === job) closePickerJob();
                else dialog.remove();
            }, {once:true});
            document.body.append(dialog);
            dialog.showModal();
            input.focus({preventScroll:true});
            if (entry) list.scrollTop = entry.top;
        }
    }

    function sessionLink(value) {
        let url;
        try { url = new URL(value); } catch (_) { return null; }
        if (url.protocol !== 'https:' || url.port || url.username || url.password) return null;
        const routes = {
            'chatgpt.com': /^\/(?:g\/[^/]+\/)?c\/[\w-]+\/?$/,
            'chat.openai.com': /^\/c\/[\w-]+\/?$/,
            'gemini.google.com': /^\/(?:u\/\d+\/)?app\/[\w-]+\/?$/,
            'claude.ai': /^\/chat\/[\w-]+\/?$/,
            'chat.deepseek.com': /^\/a\/chat\/s\/[\w-]+\/?$/,
            'www.perplexity.ai': /^\/search\/[\w.-]+\/?$/,
            'chat.qwen.ai': /^\/c\/[\w-]+\/?$/
        };
        if (!Object.hasOwn(routes, url.hostname) || !routes[url.hostname].test(url.pathname)) return null;
        url.hash = '';
        url.pathname = url.pathname.replace(/\/$/, '');
        return url;
    }

    function sessionLabel() {
        const current = sessionLink(location.href);
        const site = getSiteName();
        const selected = [...document.querySelectorAll('nav a[href],aside a[href],a[aria-current="page"]')]
            .find(link => current && link.origin === current.origin &&
                link.pathname.replace(/\/$/, '') === current.pathname && link.innerText?.trim());
        const title = (selected?.innerText || document.title || '').replace(/\s+/g, ' ').trim();
        const id = current?.pathname.split('/').pop();
        return [site, title && title !== site ? title.slice(0, 100) : '', id].filter(Boolean).join(' ｜ ');
    }

    function chooseSession() {
        const input = window.prompt('貼上要匯出的對話網址（ChatGPT、Gemini、Claude、DeepSeek、Perplexity 或 Qwen）', sessionLink(location.href)?.href || '');
        if (input === null) return;
        const target = sessionLink(input.trim());
        if (!target) {
            alert('請貼上已開啟的個別對話網址。首頁、分享頁或其他網址無法指定對話。');
            return;
        }
        if (sessionLink(location.href)?.href === target.href) {
            return copyFullSessionRichTextForOffice('指定對話');
        }
        target.hash = new URLSearchParams({apbExport: target.origin + target.pathname + target.search}).toString();
        window.open(target.href, '_blank', 'noopener');
    }

    function showRequestedSessionExport() {
        const requested = new URLSearchParams(location.hash.slice(1)).get('apbExport');
        if (!requested || sessionLink(location.href)?.href !== requested) return;
        const button = createButton('複製這個指定對話到 OneNote', async () => {
            if (sessionLink(location.href)?.href !== requested) {
                button.remove();
                alert('目前分頁已切換對話，請重新指定。');
                return;
            }
            if (await copyFullSessionRichTextForOffice('指定對話')) button.remove();
        }, '#0f766e');
        button.style.cssText += 'position:fixed;top:12px;right:16px;width:auto;z-index:2147483647;';
        document.body.appendChild(button);
        history.replaceState(history.state, '', location.pathname + location.search);
    }

    async function copyFullSessionRichTextForOffice(triggerName = "Alt+N", round = null, stillCurrent = null) {
        const label = sessionLabel();
        // Full-session export MUST ignore current selection.
        // Alt+W is the only selection/single-answer rich copy shortcut.
        try {
            const selection = window.getSelection?.();
            if (selection && selection.rangeCount > 0) {
                selection.removeAllRanges();
            }
        } catch (_) {}

        let transcript;
        if (round) {
            transcript = buildUnifiedSessionTranscript(round).transcript;
        } else if (['ChatGPT','Gemini'].includes(getSiteName())) {
            const check = diagnoseUnifiedSession(latestChatGPTThread(),true);
            if (!check.valid) {
                alert(`Alt+N 無法確認已載入完整對話（User ${check.status.users} / AI ${check.status.assistants}）。未改動剪貼簿。請查看 Console 的 v1.85 session verification；目前仍不能從不存在的 DOM 還原舊訊息。`);
                return;
            }
            transcript = buildUnifiedSessionTranscript(check.blocks).transcript;
        } else {
            transcript = buildFullSessionTranscriptElement();
        }
        const sourceUrl=location.href;
        const valid=()=>location.href===sourceUrl && !document.hidden && (!stillCurrent || stillCurrent());
        const flows=await renderRoundFlows(transcript,valid);
        if (!flows || !valid()) return false;
        if (flows.failed && (!confirm(triggerName+' 有 '+flows.failed+' 張流程圖無法轉圖。要保留分隔文字並繼續複製嗎？') || !valid())) return false;
        const flowNote=flows.count ? '（已嵌入 '+flows.count+' 張流程圖）' : '';
        // Do not run cleanOfficeExportElement() on the whole transcript here.
        // Each message clone is already cleaned; transcript-level cleanup strips the user bubble/background styles.
        normalizeOfficeLayoutStyles(transcript);

        const messageCount = transcript.querySelectorAll("[data-ai-prompt-bridge-message]").length;
        const textContent = richElementToPlainText(transcript, !!(flows.count || flows.failed));

        if ((!round && (!textContent || textContent.length < 20)) || (round && !textContent && !transcript.querySelector("img"))) {
            alert("抓到的 session 內容太短。請先往上捲動載入舊訊息，再按 Alt+N。");
            return;
        }

        if (messageCount <= 1) {
            console.warn("[AI Prompt Bridge] full-session export captured only one message. The page may not have loaded older messages yet.");
        }

        // v1.75: Do not add AI Session Export / Source / URL metadata to OneNote/Word.
        // The user wants clean content only.
        preserveOneNoteCodeAndQuotes(transcript);
        applyOfficeReadingSize(transcript);
        const htmlContent = normalizeRichHtml(transcript.innerHTML);
        const plainText = textContent;

        try {
            if (typeof ClipboardItem !== "undefined" && navigator.clipboard?.write) {
                await navigator.clipboard.write([
                    new ClipboardItem({
                        "text/html": new Blob([htmlContent], { type: "text/html" }),
                        "text/plain": new Blob([plainText], { type: "text/plain" })
                    })
                ]);

                const countLabel = messageCount ? `${messageCount} 則 / ` : "";
                const warn = messageCount <= 1 ? "（只抓到 1 則，請先往上捲動載入舊訊息）" : "";
                toast(`${triggerName}${flowNote} 已複製「${label}」到 OneNote / Word：${countLabel}${textContent.length} 字${warn}`, undefined, 6500);
                return true;
            }
        } catch (error) {
            console.warn("[AI Prompt Bridge] full-session rich clipboard failed, fallback to plain text", error);
        }

        if (!valid()) return false;
        if (flows.count && (!confirm('圖文剪貼簿無法寫入，要改用純文字嗎？流程圖只保留文字標籤。') || !valid())) return false;
        copyText(plainText, `${triggerName} 已複製「${label}」純文字（${messageCount || "?"} 則 / ${textContent.length} 字）`, 6500);
        return true;
    }

    function isUtilityButtonText(text) {
        const t = normalizeText(text).toLowerCase();
        if (!t) return true;

        const utilityPatterns = [
            "copy",
            "copied",
            "複製",
            "send",
            "送出",
            "edit",
            "編輯",
            "share",
            "分享",
            "more",
            "更多",
            "thumb",
            "like",
            "dislike",
            "regenerate",
            "重新產生",
            "read aloud",
            "朗讀",
            "model",
            "close",
            "關閉"
        ];

        return utilityPatterns.some((pattern) => t === pattern || t.includes(pattern));
    }

    function preserveMeaningfulButtons(clone) {
        try {
            clone.querySelectorAll("button").forEach((button) => {
                const label = normalizeText([
                    button.innerText,
                    button.getAttribute("aria-label"),
                    button.getAttribute("title")
                ].filter(Boolean).join(" "));

                const links = Array.from(button.querySelectorAll("a[href]"));
                const images = Array.from(button.querySelectorAll("img"));

                const hasUsefulText = label.length >= 2 && !isUtilityButtonText(label);
                const hasUsefulContent = links.length > 0 || images.length > 0;

                if (!hasUsefulText && !hasUsefulContent) return;

                const replacement = document.createElement("div");
                replacement.setAttribute("data-ai-prompt-bridge-preserved-button", "1");
                replacement.setAttribute("style", "margin:6px 0;");

                if (links.length > 0) {
                    links.forEach((link) => replacement.appendChild(link.cloneNode(true)));
                }

                if (images.length > 0) {
                    images.forEach((img) => replacement.appendChild(img.cloneNode(true)));
                }

                if (hasUsefulText) {
                    const p = document.createElement("p");
                    p.textContent = label;
                    replacement.appendChild(p);
                }

                button.replaceWith(replacement);
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] preserve meaningful buttons failed", error);
        }
        return clone;
    }

    function extractRenderedCodeTextWithBreaks(root) {
        const blockTags = new Set([
            "DIV", "P", "LI", "TR", "SECTION", "ARTICLE", "HEADER", "FOOTER",
            "PRE", "CODE"
        ]);

        const lines = [];
        let current = "";

        const pushCurrent = () => {
            const line = current.replace(/\s+$/g, "");
            if (line.trim()) lines.push(line);
            current = "";
        };

        const walk = (node) => {
            if (!node) return;

            if (node.nodeType === Node.TEXT_NODE) {
                current += node.nodeValue || "";
                return;
            }

            if (node.nodeType !== Node.ELEMENT_NODE) return;

            const tag = node.tagName;
            if (tag === "BR") {
                pushCurrent();
                return;
            }

            if (node.matches?.("button,svg")) {
                return;
            }

            const beforeLine = blockTags.has(tag) && current.trim();
            if (beforeLine) pushCurrent();

            Array.from(node.childNodes || []).forEach(walk);

            if (blockTags.has(tag)) {
                pushCurrent();
            }
        };

        walk(root);

        const joined = lines.join("\n").trim();
        return joined || safeText(root?.innerText || root?.textContent || "");
    }

    function isExportNoiseText(text) {
        const t = cleanExportMultiline(text || "").trim();
        if (!t) return true;

        const exactNoise = new Set([
            "新增至專案來源",
            "回應",
            "回應欠佳",
            "複製",
            "編輯",
            "分享",
            "朗讀",
            "重新產生",
            "重試",
            "資料來源",
            "ChatGPT 可能會出錯。請查證重要資訊。",
            "檢視版本",
            "另外"
        ]);

        if (exactNoise.has(t)) return true;

        return (
            /^今天\s*(上午|下午)?\s*\d{1,2}:\d{2}$/.test(t) ||
            /^昨天\s*(上午|下午)?\s*\d{1,2}:\d{2}$/.test(t) ||
            /^\d{4}年\d{1,2}月\d{1,2}日/.test(t) ||
            /^已思考\s*\d+\s*秒/.test(t) ||
            /^處理時間為\s*\d+s?$/.test(t) ||
            /^第\s*\d+\s*版$/.test(t)
        );
    }

    function removeExportNoiseNodes(root) {
        try {
            if (!root || !root.querySelectorAll) return root;

            const selectors = [
                "button",
                "[role='button']",
                "svg",
                "[aria-label*='複製']",
                "[aria-label*='Copy']",
                "[aria-label*='回應']",
                "[aria-label*='thumb']",
                "[data-testid*='copy']",
                "[data-testid*='composer']",
                "textarea",
                "input",
                "form"
            ].join(",");

            root.querySelectorAll(selectors).forEach((node) => node.remove());

            Array.from(root.querySelectorAll("p,div,span,small")).forEach((node) => {
                if (!node || !node.parentElement) return;
                if (node.querySelector?.("p,li,ol,ul,blockquote,table,pre,code,img")) return;

                const t = cleanExportMultiline(node.innerText || node.textContent || "");
                if (isExportNoiseText(t)) node.remove();
            });

            const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT, null);
            const textNodes = [];
            while (walker.nextNode()) textNodes.push(walker.currentNode);

            textNodes.forEach((node) => {
                const t = cleanExportMultiline(node.nodeValue || "");
                if (isExportNoiseText(t)) {
                    node.nodeValue = "";
                }
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] remove export noise failed", error);
        }

        return root;
    }

    function removeLeadingUserPromptFromAltW(root) {
        try {
            if (!root || !root.querySelectorAll) return root;

            const children = Array.from(root.children || []);
            for (const child of children.slice(0, 8)) {
                const t = cleanExportMultiline(child.innerText || child.textContent || "");
                if (!t) {
                    child.remove();
                    continue;
                }

                if (
                    isExportNoiseText(t) ||
                    child.matches?.('[data-message-author-role="user"]') ||
                    child.closest?.('[data-message-author-role="user"]') ||
                    (
                        t.length < 200 &&
                        !child.querySelector?.("pre,code,table,ul,ol,blockquote") &&
                        (
                            /coomer\s*是怎/i.test(t) ||
                            /怎讀取非訂閱內容/.test(t) ||
                            /檢視版本/.test(t)
                        )
                    )
                ) {
                    child.remove();
                } else {
                    break;
                }
            }
        } catch (error) {
            console.warn("[AI Prompt Bridge] remove leading user prompt failed", error);
        }

        return root;
    }


    function normalizeExportCodeText(rawText) {
        // Preserve the source's actual line breaks.  An arrow is inline prose
        // unless the rendered block already contains a real line boundary.
        // Earlier releases inserted newlines around every arrow, breaking
        // "長 → 短，不要 50 → 100 → 200 → 400" in OneNote.
        let normalized = safeText(rawText)
            .replace(/\r\n?/g, "\n")
            .replace(/\u00a0/g, " ");

        const lines = normalized
            .split("\n")
            .map((line) => line.trimEnd())
            .filter((line) => {
                const trimmed = line.trim();
                if (!trimmed) return false;
                if (/^(純文字|plaintext|text|bash|powershell|python|javascript|json|yaml|markdown)$/i.test(trimmed)) return false;
                if (/^(複製|copy|copied|已複製|編輯|edit|檢視版本|新增至專案來源|回應|回應欠佳|另外)$/i.test(trimmed)) return false;
                return true;
            });

        return lines.join("\n").trim();
    }

    function looksLikeRenderedCodeBlock(element) {
        if (!element || !element.querySelectorAll) return false;

        const text = safeText(element.innerText || element.textContent || "");
        if (!text || text.length < 12) return false;

        const lower = text.toLowerCase();
        const hasLanguageLabel =
            /(^|\n|\s)(純文字|plaintext|text|bash|powershell|python|javascript|json|yaml|markdown)(\s|\n|$)/i.test(text);

        // Arrows and copy buttons alone are not code-block evidence: a
        // normal ChatGPT paragraph may contain several arrows, and the
        // outer response also contains copy controls.
        const hasCodeSignals =
            /(?:^|\n)\s*(?:[$#>]\s|[A-Za-z_][\w-]*\s*[=:]\s*\S)/m.test(text) ||
            /(?:^|\n)\s*(?:git|python|pip|npm|import|function)\s+\S/m.test(text) ||
            /[├└]──|(?:^|\n)\s*[│|]\s*[├└]/u.test(text) ||
            /\S[ \t]{3,}\S/.test(text) ||
            /[{};]/.test(text);

        // Require a clearly labelled code block and actual code structure.
        // The label must be local rather than somewhere in a long answer.
        const hasCopyButton = Boolean(element.querySelector(
            "button[aria-label*='Copy'],button[aria-label*='複製'],[data-testid*='copy']"
        ));
        const compact = text.length <= 3500 && text.split("\n").length <= 110;
        return compact && hasLanguageLabel && (hasCodeSignals || hasCopyButton);
    }

    function convertRenderedCodeBlocksToPre(root) {
        try {
            if (!root || !root.querySelectorAll) return root;

            const candidates = Array.from(root.querySelectorAll("div"))
                .filter((node) => !node.querySelector('pre,table,ul,ol,h1,h2,h3,h4,h5,h6') && looksLikeRenderedCodeBlock(node))
                .sort((a, b) => {
                    // Convert smaller/nested blocks first; skip parents that contain converted children.
                    const aDepth = getElementDepth(a);
                    const bDepth = getElementDepth(b);
                    return bDepth - aDepth;
                });

            const converted = new Set();

            candidates.forEach((node) => {
                if (Array.from(converted).some((child) => node.contains(child))) return;

                const codeText = normalizeExportCodeText(extractRenderedCodeTextWithBreaks(node));
                if (!codeText || codeText.length < 8) return;

                const pre = document.createElement("pre");
                const code = document.createElement("code");
                code.textContent = codeText;

                pre.setAttribute("data-ai-prompt-bridge-codeblock", "1");
                pre.setAttribute(
                    "style",
                    [
                        "white-space:pre-wrap",
                        "font-family:Consolas,'Cascadia Mono','Courier New',monospace",
                        "font-size:20pt",
                        "line-height:1.45",
                        "background:#f8fafc",
                        "border:1px solid #e5e7eb",
                        "border-radius:6px",
                        "padding:10px 12px",
                        "margin:10px 0",
                        "color:#111111"
                    ].join(";")
                );
                code.setAttribute(
                    "style",
                    "white-space:pre-wrap;font-family:Consolas,'Cascadia Mono','Courier New',monospace;font-size:20pt;line-height:1.45;background:transparent;color:#111111;"
                );

                pre.appendChild(code);
                node.replaceWith(pre);
                converted.add(pre);
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] convert rendered code blocks failed", error);
        }

        return root;
    }

    function getElementDepth(element) {
        let depth = 0;
        let node = element;
        while (node && node.parentElement) {
            depth += 1;
            node = node.parentElement;
        }
        return depth;
    }


    function cleanRichClone(inputElement) {
        const clone = inputElement.cloneNode(true);
        convertRenderedCodeBlocksToPre(clone);
        removeExportNoiseNodes(clone);
        preserveMeaningfulButtons(clone);

        const removeSelectors = [
            "button",
            "svg",
            "script",
            "style",
            "noscript",
            "textarea",
            "input",
            "select",
            "nav",
            "header",
            "footer",
            "[contenteditable='true']",
            "[data-testid*='copy']",
            "[aria-label*='Copy']",
            "[aria-label*='複製']",
            ".copy-button",
            ".code-copy-button",
            ".sr-only"
        ];

        removeSelectors.forEach((selector) => {
            clone.querySelectorAll(selector).forEach((el) => el.remove());
        });

        clone.querySelectorAll("*").forEach((el) => {
            el.removeAttribute("class");
            el.removeAttribute("data-testid");
            el.removeAttribute("aria-label");
            el.removeAttribute("role");

            // Keep styles that are added by AI Prompt Bridge itself for images / preserved blocks.
            if (
                !el.hasAttribute("data-ai-prompt-bridge-preserved-button") &&
                !el.hasAttribute("data-ai-prompt-bridge-codeblock") &&
                !el.closest?.("[data-ai-prompt-bridge-codeblock]") &&
                el.tagName !== "IMG"
            ) {
                el.removeAttribute("style");
            }

            if (el.tagName === "A") {
                const href = el.getAttribute("href");
                if (href && href.startsWith("/")) {
                    try {
                        el.setAttribute("href", new URL(href, location.origin).href);
                    } catch (_) {}
                }
            }
        });

        absolutizeImageSources(clone);
        return clone;
    }

    function escapeHtml(value) {
        return safeText(value)
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;");
    }


    function applyOneNoteInlineStyles(root) {
        try {
            if (!root || !root.querySelectorAll) return root;

            root.setAttribute("style", [
                "font-family:'Microsoft JhengHei','Segoe UI',Calibri,'Noto Sans TC',Arial,sans-serif",
                "font-size:20pt",
                "line-height:1.6",
                "color:#111111",
                "background:#ffffff"
            ].join(";"));

            // Body text gets enlarged for OneNote readability.
            root.querySelectorAll("p, li, td, th, div, span").forEach((el) => {
                if (el.closest?.("pre,[data-ai-prompt-bridge-codeblock]")) return;
                el.style.fontSize = "20pt";
                el.style.lineHeight = "1.6";
                el.style.color = "#111111";
                el.style.backgroundColor = "transparent";
            });

            // Preserve heading sizes from the source page as much as possible.
            // Only normalize color / spacing; do not force H1/H2/H3/H4 to 30/26/23/21pt.
            root.querySelectorAll("h1, h2, h3, h4, h5, h6").forEach((el) => {
                el.style.color = "#111111";
                el.style.fontWeight = el.style.fontWeight || "700";
                el.style.backgroundColor = "transparent";
                el.style.lineHeight = el.style.lineHeight || "1.35";
            });

            // Code remains smaller than body text for readability and layout.
            root.querySelectorAll("pre, code, pre *, code *").forEach((el) => {
                el.style.whiteSpace = "pre-wrap";
                el.style.wordBreak = "break-word";
                el.style.overflowWrap = "anywhere";
                el.style.fontFamily = "Consolas,'Cascadia Mono','Courier New','Microsoft JhengHei','Noto Sans TC',monospace";
                el.style.setProperty("font-size", "20pt", "important");
                el.style.lineHeight = "1.45";
                if (el.tagName === "PRE") {
                    el.style.backgroundColor = "#f8fafc";
                    el.style.border = "1px solid #e5e7eb";
                    el.style.borderRadius = "6px";
                    el.style.padding = "10px 12px";
                    el.style.margin = "10px 0";
                }
            });

            root.querySelectorAll("table").forEach((el) => {
                el.style.borderCollapse = "collapse";
                el.style.width = "100%";
            });

            root.querySelectorAll("th, td").forEach((el) => {
                el.style.border = "1px solid #d1d5db";
                el.style.padding = "8px 10px";
                el.style.verticalAlign = "top";
            });
        } catch (error) {
            console.warn("[AI Prompt Bridge] apply inline OneNote styles failed", error);
        }
        return root;
    }


    function preserveOneNoteCodeAndQuotes(root) {
        for (const source of root.querySelectorAll('[data-code-block-source="true"] code, pre')) {
            if (!root.contains(source)) continue;
            const code = source.cloneNode(true);
            code.querySelectorAll('br').forEach(br => br.replaceWith('\n'));
            const raw = (code.textContent || '').replace(/\r\n?/g, '\n').replace(/\n$/, '');
            const lines = raw.split('\n');
            // A standalone arrow on a source line identifies a vertical
            // flow diagram. Keep ordinary code and inline arrows as-is.
            if (lines.length < 2 || !lines.some(line => /^\s*[↓↑]\s*$/.test(line))) continue;

            const block = document.createElement('div');
            block.setAttribute('data-ai-prompt-bridge-code-lines', '1');
            block.style.cssText = 'background-color:#eeeeee;padding:7pt 9pt;margin:8pt 0 12pt;';
            for (const line of lines) {
                const row = document.createElement('p');
                row.style.cssText = 'margin:0;line-height:1.45;font-family:Consolas,monospace;font-size:20pt;';
                let column = 0;
                let value = '';
                for (const char of line) {
                    const width = char === '\t' ? 4 - column % 4 : 1;
                    value += char === ' ' || char === '\t' ? '\u00a0'.repeat(width) : char;
                    column += width;
                }
                row.textContent = value || '\u00a0';
                block.appendChild(row);
            }
            (source.closest('[data-code-block-source="true"]') || source).replaceWith(block);
        }

        for (const quote of root.querySelectorAll('blockquote')) {
            const table = document.createElement('table');
            table.setAttribute('role', 'presentation');
            table.setAttribute('data-ai-prompt-bridge-quote', '1');
            table.style.cssText = 'border-collapse:collapse;width:auto;margin:6pt 0 10pt;';
            const row = table.insertRow();
            const rail = row.insertCell();
            rail.setAttribute('aria-hidden', 'true');
            rail.setAttribute('bgcolor', '#d1d5db');
            rail.setAttribute('width', '5');
            rail.style.cssText = 'width:5px;padding:0;border:0;background-color:#d1d5db;';
            rail.textContent = '\u00a0';
            const content = row.insertCell();
            content.style.cssText = 'padding:0 0 0 12pt;border:0;vertical-align:top;';
            while (quote.firstChild) content.appendChild(quote.firstChild);
            quote.style.cssText = 'margin:0;padding:0;border:0;';
            quote.appendChild(table);
        }
    }


    function applyOfficeReadingSize(root) {
        for (const element of root.querySelectorAll('*')) {
            element.style?.setProperty('font-size', '16pt', 'important');
        }
    }

    function normalizeRichHtml(html) {
        const body = safeText(html).trim();

        return `<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style>
body,
.ai-prompt-bridge-onenote-export {
  font-family: "Microsoft JhengHei", "Segoe UI", Calibri, "Noto Sans TC", Arial, sans-serif;
  font-size: 16pt !important;
  color: #111111;
  background: #ffffff;
  line-height: 1.6;
}
.ai-prompt-bridge-onenote-export p,
.ai-prompt-bridge-onenote-export li,
.ai-prompt-bridge-onenote-export td,
.ai-prompt-bridge-onenote-export th,
.ai-prompt-bridge-onenote-export div,
.ai-prompt-bridge-onenote-export span {
  font-size: 16pt !important;
  line-height: 1.6;
  background: transparent;
}
.ai-prompt-bridge-onenote-export pre,
.ai-prompt-bridge-onenote-export pre *,
.ai-prompt-bridge-onenote-export code {
  white-space: pre-wrap;
  font-family: Consolas, "Cascadia Mono", "Courier New", monospace;
  font-size: 16pt !important;
  line-height: 1.45;
}
.ai-prompt-bridge-onenote-export h1,
.ai-prompt-bridge-onenote-export h2,
.ai-prompt-bridge-onenote-export h3,
.ai-prompt-bridge-onenote-export h4,
.ai-prompt-bridge-onenote-export h5,
.ai-prompt-bridge-onenote-export h6 {
  color: #111111;
  font-weight: 700;
  line-height: 1.35;
  margin: 14px 0 8px;
}
.ai-prompt-bridge-onenote-export p {
  margin: 8px 0;
}
.ai-prompt-bridge-onenote-export ul,
.ai-prompt-bridge-onenote-export ol {
  margin: 8px 0 8px 28px;
  padding-left: 18px;
}
.ai-prompt-bridge-onenote-export li {
  margin: 5px 0;
}
.ai-prompt-bridge-onenote-export table {
  border-collapse: collapse;
  width: 100%;
  margin: 12px 0;
}
.ai-prompt-bridge-onenote-export th,
.ai-prompt-bridge-onenote-export td {
  border: 1px solid #d1d5db;
  padding: 8px 10px;
  vertical-align: top;
}
.ai-prompt-bridge-onenote-export th {
  background: #f3f4f6;
  font-weight: 700;
}
.ai-prompt-bridge-onenote-export [data-ai-prompt-bridge-codeblock="1"],
.ai-prompt-bridge-onenote-export [data-ai-prompt-bridge-codeblock="1"] * {
  font-family: Consolas, "Microsoft JhengHei", "Noto Sans TC", monospace;
  font-size: 16pt !important;
  line-height: 1.45;
}
.ai-prompt-bridge-onenote-export [data-ai-prompt-bridge-codeblock="1"] {
  background: #f3f4f6 !important;
  background-color: #f3f4f6 !important;
  border: 0 !important;
  border-color: transparent !important;
  border-radius: 8pt;
  border-collapse: collapse;
  border-spacing: 0;
  margin: 8pt 0 12pt;
  box-shadow: none !important;
  mso-border-alt: none;
  mso-table-lspace: 0pt;
  mso-table-rspace: 0pt;
}
.ai-prompt-bridge-onenote-export [data-ai-prompt-bridge-codeblock-line="1"] {
  border: 0 !important;
  border-color: transparent !important;
  mso-border-alt: none;
}
.ai-prompt-bridge-onenote-export [data-ai-prompt-bridge-codeblock-cell="1"] {
  background: #f3f4f6 !important;
  background-color: #f3f4f6 !important;
  border: 0 !important;
  border-top: 0 !important;
  border-bottom: 0 !important;
  border-left: 0 !important;
  border-right: 0 !important;
  border-color: transparent !important;
  white-space: nowrap !important;
  word-break: normal !important;
  overflow-wrap: normal !important;
  box-shadow: none !important;
  mso-border-alt: none;
}
.ai-prompt-bridge-onenote-export pre {
  white-space: pre-wrap;
  background: #f8fafc;
  border: 1px solid #e5e7eb;
  padding: 10px;
  border-radius: 6px;
  font-size: 16pt !important;
  line-height: 1.45;
}
.ai-prompt-bridge-onenote-export code {
  font-family: Consolas, "Courier New", monospace;
  background: transparent !important;
  background-color: transparent !important;
  padding: 0;
  font-size: 16pt !important;
  box-shadow: none !important;
}
.ai-prompt-bridge-onenote-export pre code {
  font-size: 16pt !important;
  background: transparent;
  padding: 0;
}
.ai-prompt-bridge-onenote-export blockquote {
  border-left: 4px solid #d1d5db;
  margin: 10px 0;
  padding-left: 12px;
  color: #374151;
}
.ai-prompt-bridge-onenote-export hr {
  border: 0;
  border-top: 1px solid #d1d5db;
  margin: 16px 0;
}
</style>
</head>
<body>
<div class="ai-prompt-bridge-onenote-export" style="font-family:'Microsoft JhengHei','Segoe UI',Calibri,'Noto Sans TC',Arial,sans-serif;font-size:16pt;line-height:1.6;color:#111111;background:#ffffff;">
${body}
</div>
</body>
</html>`;
    }


    function normalizeVisualSnapshotHtml(html) {
        const body = safeText(html).trim();

        return `<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style>
body,
.ai-prompt-bridge-visual-snapshot {
  font-family: "Söhne", "Segoe UI", "Microsoft JhengHei", "Noto Sans TC", Arial, sans-serif;
  color: #0f172a;
  background: #ffffff;
}
.ai-prompt-bridge-visual-snapshot {
  max-width: 900px;
  line-height: 1.65;
}
.ai-prompt-bridge-visual-snapshot pre {
  white-space: pre-wrap;
}
.ai-prompt-bridge-visual-snapshot code {
  font-family: "Söhne Mono", Consolas, "Cascadia Mono", monospace;
}
</style>
</head>
<body>
<div class="ai-prompt-bridge-visual-snapshot">
${body}
</div>
</body>
</html>`;
    }

    function applyReadableOneNoteStyles(root) {
        if (!root) return;
        try {
            const baseFont = '"Microsoft JhengHei", "Noto Sans TC", "Segoe UI", Arial, sans-serif';
            root.style.fontFamily = baseFont;
            root.style.setProperty("font-size", "18pt", "important");
            root.style.lineHeight = "1.55";
            root.style.color = "#111111";
            root.style.backgroundColor = "#ffffff";

            root.querySelectorAll("*").forEach((node) => {
                if (!node.style) return;
                const inBlock = !!node.closest?.('pre, [data-ai-prompt-bridge-codeblock="1"]');
                const inlineCode = !inBlock && node.tagName === "CODE";
                node.style.boxShadow = "none";
                node.style.removeProperty("mso-highlight");
                node.style.removeProperty("mso-shading");
                if (!inBlock) {
                    // Do not allow syntax/selection/background from the source DOM to leak
                    // into normal paragraphs, list items, or nested spans.
                    node.removeAttribute("bgcolor");
                    node.style.setProperty("background-color", "transparent", "important");
                    node.style.setProperty("background-image", "none", "important");
                    node.style.fontFamily = inlineCode ? 'Consolas, "Microsoft JhengHei", monospace' : baseFont;
                    node.style.setProperty("font-size", "18pt", "important");
                    node.style.lineHeight = "1.55";
                    node.style.color = "#111111";
                } else {
                    node.style.fontFamily = 'Consolas, "Microsoft JhengHei", monospace';
                    node.style.setProperty("font-size", "16pt", "important");
                    node.style.lineHeight = "1.4";
                    if (node.tagName === "PRE" || node.hasAttribute('data-ai-prompt-bridge-codeblock')) {
                        node.style.backgroundColor = "#f3f4f6";
                        node.style.border = "0";
                    } else if (!node.hasAttribute('data-ai-prompt-bridge-codeblock-cell')) {
                        node.style.backgroundColor = "transparent";
                    }
                }
            });
            [["h1","24pt"],["h2","22pt"],["h3, h4","20pt"]].forEach(([selector,size]) => {
                root.querySelectorAll(selector).forEach(h => {
                    h.style.setProperty("font-size",size,"important");
                    h.style.fontWeight = "700";
                    h.style.margin = "12pt 0 8pt";
                });
            });
            root.querySelectorAll("p").forEach(p => {p.style.margin = "6pt 0 10pt";});
            root.querySelectorAll("ul,ol").forEach(list => {list.style.margin="6pt 0 10pt";list.style.paddingLeft="26pt";});
            root.querySelectorAll("li").forEach(li => {li.style.margin="3pt 0";});
            root.querySelectorAll("blockquote").forEach(el => {
                el.style.borderLeft="3pt solid #d1d5db";
                el.style.paddingLeft="10pt";
                el.style.margin="8pt 0";
            });
            // Preserve actual Markdown tables; code-block tables keep their original row layout.
            root.querySelectorAll('table:not([data-ai-prompt-bridge-codeblock="1"])').forEach(table => {
                if (table.closest('[data-ai-prompt-bridge-codeblock="1"]')) return;
                table.style.borderCollapse="collapse";
                table.style.width="100%";
            });
            root.querySelectorAll('th,td').forEach(cell => {
                if (cell.closest('[data-ai-prompt-bridge-codeblock="1"]')) return;
                cell.style.padding="5pt 7pt";
                cell.style.border="0";
                cell.style.borderBottom="1px solid #e5e7eb";
            });
            root.querySelectorAll('[data-ai-prompt-bridge-codeblock="1"]').forEach(el => {
                el.style.backgroundColor="#f3f4f6";
                el.style.border="0";
                el.style.borderCollapse="collapse";
                el.style.borderSpacing="0";
            });
            root.querySelectorAll('[data-ai-prompt-bridge-codeblock-cell="1"]').forEach(cell => {
                cell.style.backgroundColor="#f3f4f6";
                cell.style.border="0";
                cell.style.setProperty("font-size","11pt","important");
            });
        } catch (error) { console.warn("[AI Prompt Bridge] readable style failed", error); }
    }

    function removeVisualSnapshotNoise(root) {
        if (!root) return;

        try {
            root.querySelectorAll("button, svg, nav, aside, header, footer, form, textarea, input").forEach((node) => {
                const text = normalizeText(node.innerText || node.textContent || "");
                if (!text || isUtilityButtonText(text) || node.tagName !== "BUTTON") {
                    node.remove();
                }
            });

            root.querySelectorAll('[contenteditable="true"], [data-testid*="composer"]').forEach((node) => node.remove());
        } catch (error) {
            console.warn("[AI Prompt Bridge] removeVisualSnapshotNoise failed", error);
        }
    }

    function inlineComputedStylesForSnapshot(source, clone) {
        if (!source || !clone || source.nodeType !== Node.ELEMENT_NODE || clone.nodeType !== Node.ELEMENT_NODE) return;

        const keepProps = [
            "display", "box-sizing", "width", "max-width", "min-width",
            "margin", "margin-top", "margin-right", "margin-bottom", "margin-left",
            "padding", "padding-top", "padding-right", "padding-bottom", "padding-left",
            "border", "border-top", "border-right", "border-bottom", "border-left",
            "border-radius", "background", "background-color", "color",
            "font-family", "font-size", "font-weight", "font-style", "line-height",
            "letter-spacing", "white-space", "word-break", "overflow-wrap",
            "text-align", "vertical-align", "list-style-type", "list-style-position",
            "border-collapse", "border-spacing", "box-shadow"
        ];

        try {
            const computed = window.getComputedStyle(source);
            keepProps.forEach((prop) => {
                const value = computed.getPropertyValue(prop);
                if (value) clone.style.setProperty(prop, value);
            });

            // Avoid copying huge layout widths from the ChatGPT page into OneNote.
            if (clone.style.position === "fixed" || clone.style.position === "sticky") {
                clone.style.position = "static";
            }
            clone.style.maxWidth = clone.style.maxWidth || "900px";

            const srcChildren = Array.from(source.children || []);
            const cloneChildren = Array.from(clone.children || []);
            cloneChildren.forEach((child, index) => inlineComputedStylesForSnapshot(srcChildren[index], child));
        } catch (error) {
            console.warn("[AI Prompt Bridge] inlineComputedStylesForSnapshot failed", error);
        }
    }

    async function copyVisualSnapshotForOneNote() {
        const target = await getAltWRichCopyTargetStable("Alt+Shift+W");

        if (!target || !target.element) {
            alert("Alt+Shift+W 尚未找到可確認屬於最新回合的完整回答；未改動剪貼簿。請檢查 Console 的 [AI Prompt Bridge] 診斷訊息。");
            return;
        }
        if (!target.boundedTurn && isAltWMissingEarlierVisibleAnswer(target)) {
            alert("Alt+Shift+W 偵測到最新回答前段遺漏，已取消複製以避免漏段。");
            return;
        }

        if (target.source !== "selection" && target.source !== "dil-whole-response" && isLikelyWholeSessionElement(target.element)) {
            alert("Alt+Shift+W 只複製單段視覺快照。偵測到候選內容像完整 session，已停止複製。完整 session 請用 Alt+N。");
            return;
        }

        const clone = target.element.cloneNode(true);
        removeVisualSnapshotNoise(clone);
        absolutizeImageSources(clone);
        inlineComputedStylesForSnapshot(target.element, clone);

        const textContent = richElementToPlainText(clone);
        if (!validateDilCopyCompleteness(target, textContent, clone.textContent || "")) {
            alert("Alt+Shift+W：視覺複製內容不完整，已取消複製。");
            return;
        }
        if (!textContent || textContent.length < 2) {
            alert("Alt+Shift+W 抓到的內容是空的，已阻止複製。");
            return;
        }

        if (target.source !== "official-whole-turn" && target.source !== "official-content-root" && target.source !== "unified-answer" && target.source !== "dil-whole-response" && textContent.length < 250) {
            alert(`Alt+Shift+W 偵測到疑似片段輸出（${textContent.length} 字），已阻止複製，避免覆蓋剪貼簿。`);
            return;
        }

        const htmlContent = normalizeVisualSnapshotHtml(clone.outerHTML || clone.innerHTML || `<pre>${escapeHtml(textContent)}</pre>`);

        try {
            if (typeof ClipboardItem !== "undefined" && navigator.clipboard?.write) {
                await navigator.clipboard.write([
                    new ClipboardItem({
                        "text/html": new Blob([htmlContent], { type: "text/html" }),
                        "text/plain": new Blob([textContent], { type: "text/plain" })
                    })
                ]);
                toast(`Alt+Shift+W 已複製 ChatGPT 視覺版快照：${textContent.length} 字`);
                return;
            }
        } catch (error) {
            console.warn("[AI Prompt Bridge] visual snapshot clipboard failed, fallback to plain text", error);
        }

        await copyText(textContent, `Alt+Shift+W 已降級複製純文字（${textContent.length} 字）`);
    }

    // v1.91: A PRE is not proof that its contents are source code. Earlier
    // versions converted every PRE into an Office TABLE, which turned ordinary
    // sentences into grid-lined rows. Convert only verified tree/CLI layouts.
    // Use line DIVs with NBSP indentation, not a TABLE; Office may draw gridlines
    // even when border=0. Leave unrelated PRE blocks completely untouched.
    // Only the editable single-answer export takes this path. Flatten token
    // spans before noise filtering can delete whitespace-only text nodes.
    function prepareAltWCode(root) {
        const rows = '.cm-line,.view-line,.line,[data-line],[data-line-number]';
        function read(node) {
            if (node.nodeType === 3) return node.data;
            if (node.nodeType !== 1 || node.matches('button,svg,style,script,.cm-gutters,.line-numbers-rows')) return '';
            if (node.matches('br')) return '\n';
            let result='', afterRow=false;
            for (const child of node.childNodes) {
                const row=child.matches?.('div,p,li,tr,'+rows);
                let value=read(child);
                if (afterRow && child.nodeType===3 && /^\s*\n\s*$/.test(value)) continue;
                if (row && value==='\n' && child.querySelector('br:only-child')) value='';
                if (afterRow || (row && result && !result.endsWith('\n'))) result+='\n';
                result+=value;
                afterRow=!!row;
            }
            return result;
        }
        for (const block of root.querySelectorAll('pre,[data-code-block-source="true"],.cm-content,code,div[class*="language-"]')) {
            if (!root.contains(block) || block.querySelector('table,ul,ol,h1,h2,h3,h4,h5,h6')) continue;
            if (block.matches('code') && !block.matches('[class*="language-"]') &&
                !block.querySelector(rows+',br,div') && !block.textContent.includes('\n')) continue;
            const inner=block.querySelector('.cm-content,.view-lines') || block;
            const raw=read(inner).replace(/\r\n?/g,'\n');
            if (!raw.trim()) continue;
            const pre=document.createElement('pre');
            pre.textContent=raw;
            block.replaceWith(pre);
        }
    }

    function preserveAltWCodeBlocksForOneNote(root) {
        if (!root?.querySelectorAll) return 0;
        let converted = 0;
        for (const pre of Array.from(root.querySelectorAll('pre'))) {
            if (!root.contains(pre) || pre.closest('table,li') ||
                pre.querySelector('table,p,li,ul,ol,h1,h2,h3,h4,h5,h6')) continue;
            const lines = pre.textContent.replace(/\r\n?/g,'\n').split('\n');
            if (lines.length < 2) continue;
            const block = document.createElement('div');
            block.setAttribute('data-ai-prompt-bridge-fixed-lines', '1');
            block.setAttribute('data-ai-prompt-bridge-code-lines','1');
            block.style.cssText = 'display:block;background:#eeeeee;padding:7pt 9pt;'+
                'margin:8pt 0 12pt;font:11pt/1.4 Consolas,"Cascadia Mono",'+
                '"Courier New",monospace;color:#171717;border:0;';
            for (const line of lines) {
                const row = document.createElement('span');
                if (block.childNodes.length) block.appendChild(document.createElement('br'));
                row.setAttribute('data-ai-prompt-bridge-fixed-line','1');
                row.style.cssText='white-space:pre-wrap;'+
                    'font:11pt/1.4 Consolas,"Cascadia Mono","Courier New",monospace;';
                // Expand tabs to tab stops. NBSP preserves ASCII-tree whitespace.
                let value = '', col = 0;
                for (const char of line) {
                    if (char === '\t') {
                        const n = 4 - col % 4; value += ' '.repeat(n); col += n;
                    } else { value += char; col++; }
                }
                row.textContent = value.replace(/ /g, '\u00a0');
                block.appendChild(row);
            }
            pre.replaceWith(block);
            converted++;
        }
        return converted;
    }

    // v1.89: Some DIL code-looking blocks are rendered as nested div/span rather
    // than PRE.  Detect only containers with multiple directory-tree branches.
    // Convert them to PRE before the tested v1.88 per-line Office table path.
    function promoteAltWRenderedTreeBlocks(root) {
        if (!root?.querySelectorAll) return 0;
        const candidates = Array.from(root.querySelectorAll('div,section,article'))
            .filter(n => !n.closest('pre,table,[data-ai-prompt-bridge-codeblock="1"]'))
            .sort((a,b) => getElementDepth(b) - getElementDepth(a));
        let count = 0;
        for (const node of candidates) {
            if (!root.contains(node) || node.querySelector('pre,table,[data-ai-prompt-bridge-codeblock="1"]')) continue;
            const raw = extractRenderedCodeTextWithBreaks(node).replace(/\r\n?/g,'\n');
            if (raw.length < 30 || raw.length > 4500) continue;
            const lines = raw.split('\n');
            const branches = lines.filter(line => /^\s*[│| ]*[├└][─━]{1,}/u.test(line));
            if (branches.length < 2 || lines.length > 110) continue;
            // Never flatten an outer DIL answer or a parent spanning prose and cards.
            const nonEmpty = lines.filter(x => x.trim());
            if (nonEmpty.length > branches.length + 14) continue;
            const pre = document.createElement('pre');
            pre.setAttribute('data-ai-prompt-bridge-codeblock','1');
            pre.setAttribute('data-ai-prompt-bridge-tree','1');
            pre.textContent = raw.replace(/^\n+|\n+$/g,'');
            node.replaceWith(pre);
            count++;
        }
        return count;
    }

    // v1.89: DIL card titles are often DIV/SPAN nodes, not H3.  Promote only
    // exact compact Phase headings, leaving all descriptions inside their cards.
    // Section borders and spacing survive OneNote better than CSS class rules.
    function preserveAltWPhaseSections(root) {
        if (!root?.querySelectorAll) return 0;
        const phaseRe = /^Phase\s+([1-9]\d?)\s*[:：\-–]?\s*\S+/i;
        const headings = Array.from(root.querySelectorAll('div,span,p,strong,b,h1,h2,h3,h4,h5,h6'))
            .filter(n => root.contains(n) && !n.closest('pre,table,[data-ai-prompt-bridge-codeblock="1"]'))
            .filter(n => {
                const t = (n.textContent || '').trim();
                if (t.length < 12 || t.length > 140 || !phaseRe.test(t) || /\n/.test(t)) return false;
                return !Array.from(n.children).some(c => phaseRe.test((c.textContent || '').trim()));
            });
        let count = 0;
        const decorated = new Set();
        for (const original of headings) {
            if (!root.contains(original)) continue;
            const label = (original.textContent || '').trim();
            const match = label.match(phaseRe);
            if (!match) continue;
            // Find the smallest existing card encompassing a title and its description,
            // without grabbing another Phase or another unrelated section.
            let card = original.parentElement, chosen = null;
            for (let level=0; card && card !== root && level < 6; level++, card=card.parentElement) {
                const all = card.textContent || '';
                const phaseCount = (all.match(/Phase\s+[1-9]\d?\s*[:：\-–]?/gi) || []).length;
                if (phaseCount !== 1 || all.length > 1700) break;
                if (all.length >= label.length + 35 && card.children.length >= 2) chosen = card;
            }
            if (!chosen || decorated.has(chosen)) continue;
            decorated.add(chosen);
            chosen.setAttribute('data-ai-prompt-bridge-phase-section','1');
            chosen.style.setProperty('display','block','important');
            chosen.style.setProperty('margin','12pt 0 14pt','important');
            chosen.style.setProperty('padding','9pt 0 12pt','important');
            chosen.style.setProperty('border-bottom','1px solid #d1d5db','important');
            // Retain heading's inline descendants (if any) and text nodes, but
            // use a proper block-level heading to prevent OneNote inline flattening.
            let heading = original;
            if (!/^H[1-6]$/.test(original.tagName)) {
                heading = document.createElement('h3');
                while (original.firstChild) heading.appendChild(original.firstChild);
                original.replaceWith(heading);
            }
            heading.setAttribute('data-ai-prompt-bridge-phase-title','1');
            heading.style.cssText = 'display:block;font-family:"Microsoft JhengHei","Segoe UI",Arial,sans-serif;font-size:18pt;font-weight:700;line-height:1.4;margin:0 0 7pt 0;color:#111111;';
            count++;
        }
        return count;
    }

    // v1.90: DIL sometimes represents inline prose fragments as nested DIVs.
    // Office interprets those DIVs as separate paragraphs (e.g. every arrow
    // in "long -> short, not 50 -> 100 -> 200 -> 400" becomes its own line).
    // Flatten ONLY small, arrow-linked prose runs.  Never touch real sections,
    // lists, headings, tables, code/pre, or explicit BR paragraph breaks.
    function preserveAltWInlineArrowProse(root) {
        if (!root?.querySelectorAll) return 0;
        const blocked = 'pre,code,table,ul,ol,h1,h2,h3,h4,h5,h6,hr,br';
        const candidates = Array.from(root.querySelectorAll('p,li,blockquote,div,section'))
            .sort((a,b) => getElementDepth(b) - getElementDepth(a));
        let fixed = 0;
        for (const candidate of candidates) {
            if (!root.contains(candidate) ||
                candidate.closest('pre,code,table,[data-ai-prompt-bridge-codeblock="1"],'+
                    '[data-ai-prompt-bridge-phase-section="1"]')) continue;
            if (candidate.querySelector(blocked) || candidate.querySelector('li,blockquote')) continue;
            const raw = (candidate.textContent || '').trim();
            const arrows = (raw.match(/[→➜➝⇒]/g) || []).length;
            if (arrows < 2 || raw.length < 12 || raw.length > 450) continue;

            // A prose run must have multiple short inline-like fragments, not
            // a surrounding DIL response container with separate paragraphs.
            const fragments = Array.from(candidate.children || []);
            if (fragments.length < 2 || fragments.length > 24) continue;
            if (!fragments.every(child =>
                ['DIV','SPAN','SECTION','STRONG','B','EM','I','A','SMALL'].includes(child.tagName) &&
                !child.querySelector(blocked + ',p,li,blockquote,article')
            )) continue;

            // Replace rendered block wrappers with real SPAN elements: setting
            // display:inline on DIV alone does not survive OneNote HTML import.
            const wrappers = Array.from(candidate.querySelectorAll('div,section'))
                .filter(n => !n.querySelector(blocked + ',p,li,blockquote,article'))
                .sort((a,b) => getElementDepth(b) - getElementDepth(a));
            if (!wrappers.length) continue;
            for (const wrapper of wrappers) {
                if (!candidate.contains(wrapper)) continue;
                const span = document.createElement('span');
                span.style.cssText = 'display:inline;font:inherit;color:inherit;'+
                    'white-space:normal;vertical-align:baseline;margin:0;padding:0;';
                while (wrapper.firstChild) span.appendChild(wrapper.firstChild);
                wrapper.replaceWith(span);
            }

            // Keep semantic LI/P/BLOCKQUOTE intact. Only upgrade a nonsemantic
            // DIV/SECTION holding the prose into a single true paragraph.
            if (candidate.tagName === 'DIV' || candidate.tagName === 'SECTION') {
                const paragraph = document.createElement('p');
                paragraph.style.cssText = 'display:block;margin:6pt 0 10pt;'+
                    'line-height:1.55;white-space:normal;';
                while (candidate.firstChild) paragraph.appendChild(candidate.firstChild);
                candidate.replaceWith(paragraph);
            }
            fixed++;
        }
        return fixed;
    }

    // Only inspect export DOM after conversion; never weaken the pre-existing
    // DIL completeness check.  If significant content disappears, do not copy.
    function validateAltWStructuredConversion(before, root) {
        const canonical = s => String(s || '').replace(/[\s\u00a0\u200b]+/g,'');
        const a = canonical(before);
        const b = canonical(root?.textContent || '');
        return !!a && !!b && b.length >= a.length * 0.95 &&
            b.includes(a.slice(0,Math.min(32,a.length))) &&
            b.includes(a.slice(-Math.min(32,a.length)));
    }

    function writeSingleAnswerViaCopyEvent(html, text) {
        let written = false;
        const onCopy = event => {
            if (!event.clipboardData) return;
            event.preventDefault();
            event.stopImmediatePropagation();
            event.clipboardData.setData("text/plain", text);
            event.clipboardData.setData("text/html", html);
            written = true;
        };
        window.addEventListener("copy", onCopy, true);
        try {
            return document.execCommand("copy") && written;
        } finally {
            window.removeEventListener("copy", onCopy, true);
        }
    }

    // v1.95.3: Prefer COMPLETE self-contained diagram containers over their
    // innermost cards. Disqualify large mixed assistant/section containers.
    // One answer can contain independent architecture, charts and numbered cards.
    function findLatestAnswerVisualDiagrams(target) {
        if (getSiteName() !== 'ChatGPT') return [];
        const main=latestChatGPTThread() || document.querySelector('main,[role="main"]');
        if (!main) return [];
        const users=getChatGPTUserBubbles(main,[],true);
        const lastUser=users[users.length-1];
        if (!lastUser) return [];
        const answerText=(target?.sourceText || target?.element?.textContent || '').replace(/\s+/g,'');
        const candidates=[];
        const containsAnswer=(el)=> {
            const compact=(el.innerText || el.textContent || '').replace(/\s+/g,'');
            if (compact.length<18 || compact.length>5000) return false;
            return answerText.includes(compact.slice(0,Math.min(24,compact.length))) &&
                   answerText.includes(compact.slice(-Math.min(18,compact.length)));
        };
        for (const el of main.querySelectorAll('figure,section,div,[role="img"]')) {
            // The answer root is not a graphic, even if it contains one.
            if (el.matches('.markdown,.prose,[class*="DilResponseRoot"],[data-message-author-role="assistant"]')) continue;
            if (el.closest('button,nav,aside,form,[role="textbox"],#'+PANEL_ID+',#'+BUBBLE_ID)) continue;
            if (!(lastUser.compareDocumentPosition(el) & Node.DOCUMENT_POSITION_FOLLOWING)) continue;
            if (el.contains(lastUser) || !containsAnswer(el)) continue;
            const rect=el.getBoundingClientRect();
            // v1.95.9: an interactive checklist may be taller than ordinary charts.
            const checkboxCount=el.querySelectorAll('input[type="checkbox"],[role="checkbox"],[aria-checked]').length;
            const headingChecklist=/Checklist|檢查清單|待辦清單/i.test((el.textContent||'').slice(0,240));
            const checklistCandidate=checkboxCount>=4 || (headingChecklist && el.querySelectorAll('svg').length>=4);
            if (rect.width<220 || rect.height<105 || rect.width>1600 ||
                rect.height>(checklistCandidate?3400:1600)) continue;
            if (el.querySelector('iframe,canvas,video')) continue;
            // v1.96.0: structured tables are editable content, NEVER a raster
            // snapshot. An ancestor containing a real data table must not be
            // selected as an architecture/chart and swallow its table cells.
            if ([...el.querySelectorAll('table')].some(t => t.querySelectorAll('tr').length >= 2)) continue;
            // Interactive calculators contain controls and sometimes remote
            // icons. The old SVG+border heuristic mislabeled them architecture
            // and then rejected them due to external image assets. Preserve
            // their text/HTML instead of claiming they were a failed diagram.
            if (el.querySelector('input[type="range"],input[type="number"],[role="slider"],select')) continue;
            const descendants=[...el.querySelectorAll('*')];
            const svgs=el.querySelectorAll('svg').length;
            // Q1–Q4 timeline: identify distinct quarter labels, not repetitions
            // from ancestor textContent. A layout-only wrapper must contain at
            // least three quarter labels and several visually bounded cards.
            const quarters=new Set();
            for (const mark of el.querySelectorAll('*')) {
                if (mark.children.length > 2) continue;
                const label=(mark.innerText || mark.textContent || '').trim();
                if (/^Q[1-4]$/i.test(label)) quarters.add(label.toUpperCase());
            }
            // v1.96.1: these are 3 *two-column large color panels*, not
            // skinny progress bars. The old 3..20px bar test misses them.
            // Recognize only the specific intact three-split pacing component
            // so normal prose, tables and other card layouts stay editable.
            const sourceWords=(el.textContent||'');
            const pacingLabels=/Pacing Strategy|三種配速策略/i.test(sourceWords) &&
                /Positive Split|正分段/i.test(sourceWords) &&
                /Even Split|均速/i.test(sourceWords) &&
                /Negative Split|負分段/i.test(sourceWords);
            const pacingTiles=[];
            if(pacingLabels) for(const child of descendants){
                if(child.closest('button,nav,aside,form,svg')) continue;
                const r=child.getBoundingClientRect(), st=getComputedStyle(child);
                const bg=st.backgroundColor;
                if(r.width>=65 && r.height>=27 && r.height<=130 &&
                    r.width/r.height>=1.7 && bg &&
                    bg!=='transparent' && bg!=='rgba(0, 0, 0, 0)' &&
                    !/^rgb\(255, 255, 255\)$/.test(bg))
                    pacingTiles.push({r,bg});
            }
            let pacingPairs=0;
            if(pacingTiles.length>=6){
                const rows=[];
                for(const t of pacingTiles){
                    let row=rows.find(row=>Math.abs(row[0].r.top-t.r.top)<12);
                    if(!row){row=[];rows.push(row)}
                    row.push(t);
                }
                pacingPairs=rows.filter(row=>row.length>=2 &&
                    row.some(a=>row.some(b=>a!==b && a.r.right<=b.r.left+12))).length;
            }
            let decorated=0, bars=0, numbers=0;
            for (const child of descendants) {
                if (child.closest('svg,button,nav,aside,form')) continue;
                const r=child.getBoundingClientRect();
                if (r.width<1 || r.height<1) continue;
                const cs=getComputedStyle(child);
                const bg=cs.backgroundColor;
                const filled=bg && bg!=='transparent' && bg!=='rgba(0, 0, 0, 0)';
                const border=parseFloat(cs.borderTopWidth)>0 && cs.borderTopStyle!=='none';
                if (r.width>=70 && r.height>=35 && (border || (filled && parseFloat(cs.borderRadius)>0))) decorated++;
                if (r.width>=45 && r.height>=3 && r.height<=20 && r.width/r.height>=5 && filled) bars++;
                if ((child.children.length===0 || child.querySelectorAll('*').length<=1) &&
                    /^0?[1-9]$|^0[1-9]$/.test((child.textContent||'').trim())) numbers++;
            }
            // v1.95.8: vertically stacked flow cards joined by standalone down
            // arrows must not be classified as a multi-column architecture.
            // Check leaf-level arrows to avoid counting a large ancestor twice.
            const arrows = [...el.querySelectorAll('*')].filter(n =>
                n.children.length === 0 && /^[\s↓⬇⇩⇣]+$/.test(n.textContent || '') &&
                /[↓⬇⇩⇣]/.test(n.textContent || '')).length;
            // Keep filled comparison bars (e.g. three pacing strategies)
            // distinct from multi-card architecture even if icons exist.
            const linkedCards=decorated>=4 && !el.querySelector('pre,h1,h2,h3,h4,h5,h6,table') &&
                el.querySelectorAll('svg path,svg line,svg polyline').length>=3 &&
                [...el.querySelectorAll('svg')].some(svg=>{
                    const r=svg.getBoundingClientRect();
                    return r.height>=60 && r.width>=100 && !svg.querySelector('text,foreignObject');
                });
            const kind=(pacingPairs>=3 && quarters.size<3 && checkboxCount===0) ? 'pacing' :
                (checklistCandidate && (headingChecklist || checkboxCount>=6) &&
                bars<6 && quarters.size<3) ? 'checklist' :
                ((arrows>=2 || linkedCards) && decorated>=3 && bars<6 && quarters.size<3) ? 'flow' :
                (bars>=4 && numbers<3 && quarters.size<3 && arrows<2) ? 'bars' :
                (svgs>=2 && decorated>=3 && bars<4 && numbers<3) ? 'architecture' :
                (bars>=6 && svgs<2 && numbers<3 ? 'bars' :
                (quarters.size>=3 && decorated>=3 && bars<6 && svgs<2 ? 'roadmap' :
                (numbers>=3 && bars<6 && svgs<2 && descendants.length>=12 ? 'numbered' : null)));
            if (!kind) continue;
            // Preserve diagnostics for a genuine graphic containing a remote
            // image; the individual failed snapshot must not block other parts.
            // Fingerprint the *exportable* diagram content, not its action
            // buttons. Office cleanup removes those controls; including their
            // labels in this fingerprint made an otherwise valid PNG impossible
            // to replace and misleadingly reported a failed graphic.
            const copy=el.cloneNode(true);
            copy.querySelectorAll('button,nav,aside,form,script,style,'+
                '[data-testid*="copy-turn-action"],[data-testid*="composer"]').forEach(n=>n.remove());
            const fingerprint=(copy.textContent||'').replace(/\s+/g,'');
            candidates.push({node:el,kind,rect,area:rect.width*rect.height,
                text:fingerprint,checklistTitle:headingChecklist,
                score:kind==='architecture' ? svgs*3+decorated : kind==='bars'?bars:kind==='roadmap'?quarters.size:numbers});
        }
        const selected=[];
        // Architectures: prefer the OUTERMOST eligible container to retain the
        // heading card, connectors, middle cards and footer within one PNG.
        // Charts/numbered cards: prefer a complete chart/card-group over its
        // nested visual fragments, but never absorb a different graphic type.
        for (const kind of ['pacing','checklist','flow','architecture','bars','numbered','roadmap']) {
            const group=candidates.filter(c=>c.kind===kind).sort((a,b)=>
                kind==='pacing' ? a.area-b.area :
                kind==='checklist' ? ((b.checklistTitle?1:0)-(a.checklistTitle?1:0) || a.area-b.area) :
                (kind==='roadmap' || kind==='flow') ? a.area-b.area : b.area-a.area);
            for (const c of group) {
                if (selected.some(x=>c.node.contains(x.node) || x.node.contains(c.node))) continue;
                // Roadmap: choose the tightest single wrapper holding Q1–Q4;
                // avoid including the surrounding article heading or prose.
                // Other graphics retain their existing broad-container rule.
                if (!['roadmap','checklist','pacing'].includes(kind) && group.some(x=>x!==c && x.node.contains(c.node))) continue;
                selected.push(c);
            }
        }
        selected.sort((a,b)=>(a.node.compareDocumentPosition(b.node)&Node.DOCUMENT_POSITION_FOLLOWING)?-1:1);
        return selected.slice(0,12);
    }

    // Paint DOM layout into a clean canvas. SVG foreignObject snapshots taint
    // Chromium canvases; draw boxes, text and self-contained SVG icons separately.
    async function renderedDiagramPng(diagram) {
        const source=diagram.node;
        if (diagram.iframeCount || source.querySelector('iframe,canvas,video'))
            throw new Error('Diagram includes embedded iframe/canvas/video requiring privileged browser screenshot');
        if (source.querySelector('img:not([src^="data:"])'))
            throw new Error('Diagram includes external images; refusing incomplete snapshot');
        const rect=source.getBoundingClientRect();
        const width=Math.ceil(rect.width), height=Math.ceil(rect.height);
        if (width<1 || height<1 || width*height>5000000)
            throw new Error('Diagram dimensions exceed rasterization limit');
        const scale=Math.min(2,2400/width);
        const canvas=document.createElement('canvas');
        canvas.width=Math.round(width*scale); canvas.height=Math.round(height*scale);
        const ctx=canvas.getContext('2d');
        if (!ctx) throw new Error('Canvas context unavailable');
        ctx.scale(scale,scale);
        ctx.fillStyle='#fff';ctx.fillRect(0,0,width,height);
        const rgba=(v)=> v && v!=='transparent' && v!=='rgba(0, 0, 0, 0)' && v!=='none';
        const relative=(r)=>({x:r.left-rect.left,y:r.top-rect.top,w:r.width,h:r.height});
        const roundPath=(x,y,w,h,r)=>{
            ctx.beginPath();
            const radius=Math.min(Math.max(0,r),w/2,h/2);
            if (ctx.roundRect) ctx.roundRect(x,y,w,h,radius);
            else ctx.rect(x,y,w,h);
        };
        const elements=[source,...source.querySelectorAll('*')];
        // v1.95.5: Zero-thickness CSS elements are valid connector lines:
        // width:0 + border-left draws a vertical connector; height:0 +
        // border-top draws a horizontal connector. Do not skip such elements.
        // Paint filled surfaces first and strokes afterwards so a later card
        // background cannot accidentally erase a connector.
        const drawEdges=(style,b,allowBox=true)=>{
            const sides=['Top','Right','Bottom','Left'].map(side=>({
                side,w:parseFloat(style['border'+side+'Width'])||0,
                color:style['border'+side+'Color'],kind:style['border'+side+'Style']
            })).filter(e=>e.w>0 && e.kind!=='none' && e.kind!=='hidden' && rgba(e.color));
            if (!sides.length) return;
            const radius=parseFloat(style.borderTopLeftRadius)||0;
            if (allowBox && b.w>0 && b.h>0 && sides.length===4 &&
                sides.every(e=>e.w===sides[0].w && e.color===sides[0].color)) {
                const bw=sides[0].w;
                ctx.strokeStyle=sides[0].color;ctx.lineWidth=bw;
                roundPath(b.x+bw/2,b.y+bw/2,Math.max(0,b.w-bw),Math.max(0,b.h-bw),radius);
                ctx.stroke();
                return;
            }
            for(const {side,w,color} of sides){
                // A zero-width / zero-height box is still allowed here.
                const coords=side==='Top'?[b.x,b.y,b.x+b.w,b.y]:
                    side==='Bottom'?[b.x,b.y+b.h,b.x+b.w,b.y+b.h]:
                    side==='Left'?[b.x,b.y,b.x,b.y+b.h]:
                                    [b.x+b.w,b.y,b.x+b.w,b.y+b.h];
                if(coords[0]===coords[2] && coords[1]===coords[3]) continue;
                ctx.beginPath();ctx.strokeStyle=color;ctx.lineWidth=w;
                ctx.moveTo(coords[0],coords[1]);ctx.lineTo(coords[2],coords[3]);ctx.stroke();
            }
        };
        const drawn=[];
        for(const el of elements){
            if(el.closest('button,nav,aside,form,script')) continue;
            if(el!==source && el.closest('svg')) continue;
            if(['svg','path','line','rect'].includes(el.tagName.toLowerCase())) continue;
            const cs=getComputedStyle(el),b=relative(el.getBoundingClientRect());
            if(cs.visibility==='hidden' || cs.display==='none' || b.w<0 || b.h<0) continue;
            drawn.push({el,cs,b});
            if(b.w>0 && b.h>0 && rgba(cs.backgroundColor)){
                ctx.fillStyle=cs.backgroundColor;
                roundPath(b.x,b.y,b.w,b.h,parseFloat(cs.borderTopLeftRadius)||0);
                ctx.fill();
            }
        }
        for(const {el,cs,b} of drawn){
            drawEdges(cs,b);
            // CSS pseudo-element connector rules frequently set content:"",
            // width:0/height:20 and border-left:1px (or height:0 + border-top).
            // Their background is transparent, so background-only painting loses them.
            for(const pseudo of ['::before','::after']){
                const ps=getComputedStyle(el,pseudo);
                if(!ps || ps.content==='none' || ps.content==='normal') continue;
                const pw=parseFloat(ps.width),ph=parseFloat(ps.height);
                if(!Number.isFinite(pw)||!Number.isFinite(ph)||pw<0||ph<0) continue;
                if(pw>Math.max(b.w*2,2400)||ph>Math.max(b.h*2,2400)) continue;
                const left=parseFloat(ps.left),right=parseFloat(ps.right),
                    top=parseFloat(ps.top),bottom=parseFloat(ps.bottom);
                const x=b.x+(Number.isFinite(left)?left:(Number.isFinite(right)?b.w-right-pw:0));
                const y=b.y+(Number.isFinite(top)?top:(Number.isFinite(bottom)?b.h-bottom-ph:0));
                const pb={x,y,w:pw,h:ph};
                if(pw>0 && ph>0 && rgba(ps.backgroundColor)){
                    ctx.fillStyle=ps.backgroundColor;
                    roundPath(x,y,pw,ph,parseFloat(ps.borderTopLeftRadius)||0);
                    ctx.fill();
                }
                drawEdges(ps,pb);
            }
        }
        // v1.95.6: Architecture connector recovery. ChatGPT can draw the same
        // connector via CSS backgrounds, transforms, pseudo-elements or thin
        // borders; DOM-based border painting alone cannot cover all variants.
        // Only infer links when four card levels are unambiguous AND the
        // rasterized gap does not already contain a horizontal connector.
        // This happens before text/icons so the fallback never overwrites them.
        if (diagram.kind === 'architecture') {
            const titles = ['791S 行動創業工作站', '主動收入', '產品收入',
                '訂閱收入', 'Personal AI Infrastructure'];
            const cardFor = title => {
                const matches = [...source.querySelectorAll('*')].filter(el =>
                    el.children.length < 3 && (el.textContent || '').trim() === title);
                for (const label of matches) {
                    let node = label;
                    while (node && node !== source) {
                        const st = getComputedStyle(node);
                        const r = node.getBoundingClientRect();
                        const bordered = ['Top','Right','Bottom','Left'].some(side =>
                            parseFloat(st['border'+side+'Width']) > 0 &&
                            st['border'+side+'Style'] !== 'none');
                        if (bordered && r.width > 90 && r.height > 45 &&
                            r.width < rect.width * .99 && r.height < rect.height * .5)
                            return relative(r);
                        node = node.parentElement;
                    }
                }
                return null;
            };
            const cards = titles.map(cardFor);
            const [top, left, mid, right, bottom] = cards;
            if (cards.every(Boolean)) {
                const centerX = b => b.x+b.w/2;
                const centerY = b => b.y+b.h/2;
                const row = [left,mid,right];
                const ordered = centerX(left)<centerX(mid) && centerX(mid)<centerX(right);
                const aligned = Math.max(...row.map(b=>b.y)) -
                    Math.min(...row.map(b=>b.y)) < 24;
                const topGap = Math.min(...row.map(b=>b.y))-(top.y+top.h);
                const bottomGap = bottom.y-Math.max(...row.map(b=>b.y+b.h));
                const centered = Math.abs(centerX(top)-centerX(mid)) < mid.w*.7 &&
                    Math.abs(centerX(bottom)-centerX(mid)) < mid.w*.7;
                if (ordered && aligned && centered && topGap>16 && topGap<180 &&
                    bottomGap>16 && bottomGap<180) {
                    const hasConnector = (y,x1,x2) => {
                        // Check for the real connecting bar in an interior gap.
                        // Inspect near the expected branch line, excluding cards.
                        const a=Math.max(0,Math.floor(x1));
                        const z=Math.min(width-1,Math.ceil(x2));
                        let longest=0,run=0;
                        for(let yy=Math.max(0,Math.floor(y-5)); yy<=Math.min(height-1,Math.ceil(y+5));yy++) {
                            longest=0;run=0;
                            const pixels=ctx.getImageData(a,yy,Math.max(1,z-a),1).data;
                            for(let i=0;i<pixels.length;i+=4){
                                const dark=pixels[i]<205 && pixels[i+1]<205 && pixels[i+2]<205 && pixels[i+3]>150;
                                run=dark?run+1:0;longest=Math.max(longest,run);
                            }
                            if(longest>(z-a)*.28) return true;
                        }
                        return false;
                    };
                    const link = (upper, lower, upward) => {
                        const l=centerX(left),m=centerX(mid),r=centerX(right);
                        const y=(upper+lower)/2;
                        if(hasConnector(y,l,r)) return;
                        ctx.save();
                        ctx.strokeStyle='rgb(151,151,151)';
                        ctx.lineWidth=1.35;
                        ctx.lineCap='square';
                        ctx.beginPath();
                        ctx.moveTo(l,y+(upward?-Math.min(13,(lower-upper)*.27):Math.min(13,(lower-upper)*.27)));
                        ctx.lineTo(l,y);ctx.lineTo(r,y);
                        ctx.lineTo(r,y+(upward?-Math.min(13,(lower-upper)*.27):Math.min(13,(lower-upper)*.27)));
                        ctx.moveTo(m,y);
                        const tail=upward ? Math.min(16,(lower-upper)*.34) : -Math.min(16,(lower-upper)*.34);
                        ctx.lineTo(m,y+tail);
                        ctx.stroke();
                        ctx.restore();
                    };
                    // Header -> category cards. Branches descend into the row.
                    const topEnd=top.y+top.h, middleTop=Math.min(...row.map(b=>b.y));
                    link(topEnd,middleTop,false);
                    // Category row -> footer. Branches rise from the row.
                    const middleEnd=Math.max(...row.map(b=>b.y+b.h));
                    link(middleEnd,bottom.y,true);
                    console.info('[AI Prompt Bridge] v1.95.6 architecture connector geometry checked',
                        {topGap,bottomGap,cardCount:cards.length});
                }
            }
        }
        // v1.95.9: Native checkboxes and aria-role checkboxes may be painted
        // entirely by the browser or via CSS, so DOM text/range painting loses
        // their circles. Draw the current checked state explicitly for checklists.
        if (diagram.kind === 'checklist') {
            for (const control of source.querySelectorAll('input[type="checkbox"],[role="checkbox"],[aria-checked]')) {
                const r=control.getBoundingClientRect();
                if (r.width<4 || r.height<4) continue;
                const b=relative(r),rad=Math.min(b.w,b.h,16)/2;
                const cx=b.x+b.w/2,cy=b.y+b.h/2;
                const checked=control.checked===true || control.getAttribute('aria-checked')==='true';
                ctx.save();ctx.lineWidth=1.15;
                ctx.strokeStyle=checked?'#2379c7':'#aeb8c3';
                ctx.fillStyle=checked?'#2379c7':'#ffffff';
                ctx.beginPath();ctx.arc(cx,cy,rad,0,Math.PI*2);ctx.fill();ctx.stroke();
                if (checked) {
                    ctx.strokeStyle='#fff';ctx.lineWidth=1.6;ctx.lineCap='round';
                    ctx.beginPath();ctx.moveTo(cx-rad*.55,cy);
                    ctx.lineTo(cx-rad*.12,cy+rad*.36);
                    ctx.lineTo(cx+rad*.58,cy-rad*.42);ctx.stroke();
                }
                ctx.restore();
            }
        }
        // Browser list markers are generated CSS and have no text node.
        // Render their bullets separately; otherwise a roadmap card loses
        // the list hierarchy even though all text is present in the PNG.
        for (const li of source.querySelectorAll('li')) {
            const cs=getComputedStyle(li);
            if (cs.display==='none' || cs.visibility==='hidden' ||
                cs.listStyleType==='none' || cs.display!=='list-item') continue;
            const fragments=document.createRange();
            fragments.selectNodeContents(li);
            const first=[...fragments.getClientRects()].find(r=>r.width>0 && r.height>0);
            if (!first) continue;
            const x=first.left-rect.left-9;
            const y=first.top-rect.top+first.height*.5;
            ctx.fillStyle=cs.color || '#111';
            ctx.beginPath();ctx.arc(x,y,2,0,Math.PI*2);ctx.fill();
        }
        // Text is painted from DOM Ranges so flex/grid layout and line wrapping
        // follow the live browser, not a guessed OneNote layout.
        const walker=document.createTreeWalker(source,NodeFilter.SHOW_TEXT);
        const range=document.createRange();
        let node, glyphs=0;
        while ((node=walker.nextNode())) {
            const p=node.parentElement;
            if (!p || p.closest('svg,script,style,nav,aside,form') ||
                (p.closest('button') && !(diagram.kind==='checklist' && p.closest('button[role="checkbox"],button[aria-checked]')))) continue;
            const cs=getComputedStyle(p);
            if (cs.visibility==='hidden' || cs.display==='none' || !rgba(cs.color)) continue;
            const raw=node.nodeValue||'';
            ctx.fillStyle=cs.color;
            const weight=cs.fontWeight||'400';
            ctx.font=(cs.fontStyle||'normal')+' '+weight+' '+(cs.fontSize||'16px')+' '+(cs.fontFamily||'Arial');
            ctx.textBaseline='alphabetic';
            for (let i=0;i<raw.length;i++) {
                const c=raw[i];
                if (/\s/.test(c)) continue;
                range.setStart(node,i);range.setEnd(node,i+1);
                const r=range.getBoundingClientRect();
                if (!r.width || !r.height) continue;
                const px=r.left-rect.left,py=r.top-rect.top;
                if (px>width || py>height || px+r.width<0 || py+r.height<0) continue;
                // Approximate glyph baseline from font metrics and the live DOM rect.
                const fontSize=parseFloat(cs.fontSize)||16;
                const metrics=ctx.measureText(c);
                const ascent=metrics.actualBoundingBoxAscent||fontSize*.8;
                const descent=metrics.actualBoundingBoxDescent||fontSize*.2;
                const baseline=py+(r.height+ascent+descent)/2-descent;
                ctx.fillText(c,px,baseline);
                glyphs++;
            }
        }
        if (!glyphs) throw new Error('Diagram text could not be painted');
        // SVG icons can be drawn from a self-contained SVG (no foreignObject).
        let icons=0;
        for (const svg of source.querySelectorAll('svg')) {
            const box=relative(svg.getBoundingClientRect());
            if (box.w<1 || box.h<1) continue;
            const replica=svg.cloneNode(true);
            replica.setAttribute('xmlns','http://www.w3.org/2000/svg');
            replica.setAttribute('width',String(box.w));
            replica.setAttribute('height',String(box.h));
            if (!replica.getAttribute('viewBox')) replica.setAttribute('viewBox','0 0 '+box.w+' '+box.h);
            for (const el of [svg,...svg.querySelectorAll('*')]) {
                if (el.querySelector?.('image,foreignObject') || el.tagName?.toLowerCase()==='image')
                    throw new Error('External image within SVG');
            }
            const data=new XMLSerializer().serializeToString(replica);
            const url=URL.createObjectURL(new Blob([data],{type:'image/svg+xml'}));
            try {
                const im=await new Promise((resolve,reject)=>{
                    const instance=new Image();
                    instance.onload=()=>resolve(instance);
                    instance.onerror=()=>reject(new Error('SVG icon failed to load'));
                    instance.src=url;
                });
                ctx.drawImage(im,box.x,box.y,box.w,box.h); icons++;
            } catch (error) {
                // Report an incomplete icon, but preserve the other cards,
                // their arrows, and all editable answer text.
                console.warn('[AI Prompt Bridge] SVG icon omitted',error);
            } finally { URL.revokeObjectURL(url); }
        }
        if (source.querySelectorAll('svg').length && !icons)
            console.warn('[AI Prompt Bridge] no SVG icons painted in visual block');
        const blob=await new Promise(resolve=>canvas.toBlob(resolve,'image/png'));
        if (!blob || blob.size<200) throw new Error('PNG encoding failed');
        return {blob,dataUrl:canvas.toDataURL('image/png'),width,height};
    }

    // Bind each graphic to the corresponding node in the bounded Range clone.
    // Live geometry and computed styles are unavailable on the detached copy.
    function bindAltWGraphics(range, main, clipped, graphics) {
        // Include shadow hosts: cloneContents copies the host but not the shadow DOM.
        const scope=range.commonAncestorContainer;
        const originals=[...scope.querySelectorAll('*')].filter(n=>range.intersectsNode(n));
        const copies=[...clipped.querySelectorAll('*')];
        const media='svg,canvas,iframe,img';
        const controls='button,[role="button"],[aria-label*="Copy"],[aria-label*="複製"],[data-testid*="copy"]';
        const describe=n=>['id','class','title','aria-label','data-testid','aria-roledescription','alt']
            .map(k=>n.getAttribute(k)||'').join(' ');
        function sourceFor(host) {
            let node=host;
            for (let depth=0;depth<5;depth++) {
                const ctx=node.shadowRoot || (node.matches('iframe') && node.contentDocument);
                if (!ctx) break;
                const inner=[...ctx.querySelectorAll(media)].filter(n=>!n.parentElement?.closest('svg'))
                    .sort((a,b)=>b.clientWidth*b.clientHeight-a.clientWidth*a.clientHeight)[0];
                if (!inner) break;
                node=inner;
            }
            return node;
        }
        const aligned=originals.length===copies.length;
        graphics.owner=originals.find(n=>n.matches('[data-message-author-role="assistant"],[class*="DilResponseRoot"],.markdown,.prose')) || main;
        // Match a card before Office cleanup removes its buttons and labels.
        // Never annotate the live conversation or match a partial Range by index.
        graphics.cardCopies=new WeakMap();
        if (aligned) originals.forEach((el,i)=>{
            if (el.matches('section,figure,div,[role="img"]') && el.localName===copies[i].localName)
                graphics.cardCopies.set(el,copies[i]);
        });
        graphics.pending=new Map();
        graphics.parents=new Map();
        if (aligned && flowMemory) for (const old of flowMemory.entries.values()) {
            for (const n of [old.parent,old.before,old.after]) {
                if (!n) continue;
                const index=originals.indexOf(n);
                if (index>=0) graphics.parents.set(n,copies[index]);
            }
        }
        const byTag=new Map();
        for (let i=0;i<originals.length;i++) {
            const host=originals[i];
            if (!(host.matches(media) || host.shadowRoot)) continue;
            let copy=copies[i];
            if (!aligned) {
                const tag=host.localName;
                if (!byTag.has(tag)) byTag.set(tag,[...clipped.querySelectorAll(tag)]);
                copy=byTag.get(tag).shift();
            }
            if (!copy || copy.localName!==host.localName || !clipped.contains(copy) ||
                host.closest('nav,aside,form,pre,code,table,[data-testid*="composer"]') ||
                host.parentElement?.closest('svg')) continue;
            const node=sourceFor(host);
            if (!node.matches(media)) continue;
            const rect=node.getBoundingClientRect();
            const hint=[host,host.parentElement,host.parentElement?.parentElement,node]
                .filter(Boolean).map(describe).join(' ');
            const marked=/mermaid|flowchart|diagram|流程圖|架構圖/i.test(hint);
            if (rect.width<100 || (rect.height<75 && !(rect.height>0 && isBoxFlow(node)))) {
                // A hidden diagram is not an ordinary toolbar glyph.
                const sized=Number(node.getAttribute('width'))>=160 && Number(node.getAttribute('height'))>=125;
                if ((rect.width===0 || rect.height===0) && (marked || sized ||
                    node.querySelectorAll('text,foreignObject').length>=2)) {
                    const pending=document.createElement('span');
                    pending.setAttribute('data-apb-pending','1');
                    graphics.pending.set(host,pending);
                    copy.replaceWith(pending);
                }
                continue;
            }
            const large=rect.width>=160 && rect.height>=125;
            const labels=[...node.querySelectorAll('text,foreignObject')].map(n=>n.textContent.trim()).filter(Boolean);
            if (node.matches('svg') && !marked && !(labels.length>=2 && node.querySelector('path,line,polyline,rect')) &&
                !(large && node.querySelectorAll('path,rect,polygon').length>=5)) continue;
            if (node.matches('canvas,iframe') && !marked && !large) continue;
            if (node.matches('img') && !marked && !(large && /^(blob:|data:image\/svg)/.test(node.currentSrc||node.src))) continue;
            // Keep a zoom control's contents in the detached answer only.
            for (let el=copy.parentElement;el && el!==clipped;el=el.parentElement) {
                if (!el.matches(controls)) continue;
                const shell=document.createElement('div');
                shell.append(...el.childNodes);
                el.replaceWith(shell);
                el=shell;
            }
            const label=labels.join(' · ') || node.getAttribute('aria-label') ||
                node.getAttribute('alt') || node.getAttribute('title') || '流程圖';
            const id=graphics.push({node,rect,label,host})-1;
            const slot=document.createElement('div');
            slot.dataset.apbFlow=String(id);
            slot.textContent=label;
            copy.replaceWith(slot);
        }
    }

    function styledFlowClone(node) {
        const replica=node.cloneNode(true);
        const nodes=[node,...node.querySelectorAll('*')];
        [replica,...replica.querySelectorAll('*')].forEach((el,i)=>{
            const css=nodes[i].ownerDocument.defaultView.getComputedStyle(nodes[i]);
            for (const prop of ['fill','fill-opacity','stroke-opacity','stroke','stroke-width','stroke-dasharray','stroke-linecap','opacity','color','background-color','font-family','font-size','font-weight','text-anchor','dominant-baseline','line-height','text-align','white-space','display','margin','padding','marker-end','marker-start']) {
                const v=css.getPropertyValue(prop);
                el.style.setProperty(prop,v.replace(/url\("[^"]*#([^"]+)"\)/g,'url("#$1")'));
            }
        });
        replica.querySelectorAll('script,style').forEach(n=>n.remove());
        return replica;
    }

    function isBoxFlow(svg) {
        return svg.matches('svg') && svg.querySelectorAll('text,foreignObject').length>=2 &&
            !!svg.querySelector('path,line,polyline,rect,polygon');
    }

    // Keep computed styles while the source is still mounted. Rasterize only
    // the selected round so browsing long conversations does not render every PNG.
    function freezeRoundFlows(range,clipped,flowCache) {
        const roots=root=>[...root.querySelectorAll('svg')].filter(n=>!n.parentElement?.closest('svg'));
        const live=roots(range.commonAncestorContainer).filter(n=>range.intersectsNode(n));
        const copies=roots(clipped);
        for (const [i,copy] of copies.entries()) {
            if (!isBoxFlow(copy) || copy.closest('nav,aside,form,pre,code')) continue;
            const svg=live[i];
            const label=[...copy.querySelectorAll('text,foreignObject')].map(n=>
                [...n.querySelectorAll('tspan')].length ? [...n.querySelectorAll('tspan')].map(t=>t.textContent.trim()).join(' ') :
                n.textContent.trim()).filter(Boolean).join(' · ') || '流程圖';
            const slot=document.createElement('div');
            slot.dataset.apbRoundFlow=label;
            slot.textContent=label;
            for (let el=copy.parentElement; el && el!==clipped; el=el.parentElement) {
                if (!el.matches('button,[role="button"]')) continue;
                const shell=document.createElement('div');
                shell.append(...el.childNodes);
                el.replaceWith(shell);
                el=shell;
            }
            if (live.length===copies.length && svg && svg.isEqualNode(copy)) {
                const rect=svg.getBoundingClientRect();
                const box=svg.viewBox?.baseVal;
                const w=rect.width || box?.width || svg.width?.baseVal?.value;
                const h=rect.height || box?.height || svg.height?.baseVal?.value;
                if (w>0 && h>0) {
                    slot.dataset.w=Math.ceil(w);
                    slot.dataset.h=Math.ceil(h);
                    const previous=flowCache?.get(svg);
                    let frozen;
                    if (previous && previous.source.isEqualNode(copy) && previous.w===w && previous.h===h) {
                        frozen=previous.snapshot.cloneNode(true);
                    } else {
                        frozen=styledFlowClone(svg);
                        flowCache?.set(svg,{source:copy.cloneNode(true),snapshot:frozen.cloneNode(true),w,h});
                    }
                    slot.replaceChildren(frozen);
                    // Keep labels separate for the Alt+J text preview.
                    frozen.querySelectorAll('text,foreignObject').forEach(n=>n.after(document.createTextNode(' ')));
                }
            }
            copy.replaceWith(slot);
        }
    }

    async function renderRoundFlows(root,valid) {
        let count=0, failed=0;
        for (const slot of root.querySelectorAll('[data-apb-round-flow]')) {
            if (!valid()) return null;
            const label=slot.dataset.apbRoundFlow;
            try {
                const node=slot.querySelector('svg');
                if (!node) throw new Error('流程圖未載入');
                const rect={width:Number(slot.dataset.w),height:Number(slot.dataset.h)};
                if (!(rect.width>0 && rect.height>0)) throw new Error('無法辨識流程圖尺寸');
                const png=await altWFlowImage({node,rect});
                const img=document.createElement('img');
                img.src=png.dataUrl;
                img.alt=label;
                img.width=Math.min(960,png.width);
                img.height=Math.max(1,Math.round(img.width*png.height/png.width));
                img.style.cssText='display:block;max-width:100%;height:auto;margin:10pt auto';
                img.dataset.apbRoundPng='1';
                slot.replaceChildren(img);
                count++;
            } catch (error) {
                console.warn('[AI Prompt Bridge] round flow',error);
                slot.textContent='[流程圖] '+label;
                failed++;
            }
        }
        return {count,failed};
    }

    async function altWFlowImage({node,rect}) {
        const width=Math.ceil(rect.width), height=Math.ceil(rect.height);
        if (width*height>5000000) throw new Error('流程圖尺寸超過上限');
        let image=node;
        if (node.matches('img') && !node.complete) await node.decode();
        if (node.matches('iframe')) throw new Error('無法直接讀取內嵌頁面的流程圖');
        if (node.matches('svg')) {
            if (node.querySelector('iframe,canvas,video')) throw new Error('流程圖含內嵌媒體');
            for (const item of node.querySelectorAll('image,img')) {
                const uri=item.getAttribute('href') || item.getAttribute('xlink:href') || item.getAttribute('src') || '';
                if (!/^data:image\/(png|jpeg|webp|gif);base64,[a-z0-9+/=\s]+$/i.test(uri))
                    throw new Error('流程圖含外部或不支援的圖片');
                const check=new Image();
                check.src=uri;
                await check.decode();
            }
            const replica=node.isConnected ? styledFlowClone(node) : node.cloneNode(true);
            replica.style.cssText+=';max-width:none;width:'+width+'px;height:'+height+'px';
            replica.setAttribute('width',width);
            replica.setAttribute('height',height);
            image=new Image();
            image.src='data:image/svg+xml;charset=utf-8,'+encodeURIComponent(new XMLSerializer().serializeToString(replica));
            await image.decode();
        }
        const canvas=document.createElement('canvas');
        canvas.width=width*2; canvas.height=height*2;
        const ctx=canvas.getContext('2d');
        ctx.fillStyle='white';ctx.fillRect(0,0,canvas.width,canvas.height);
        ctx.drawImage(image,0,0,canvas.width,canvas.height);
        const blob=await new Promise(resolve=>canvas.toBlob(resolve,'image/png'));
        if (!blob) throw new Error('無法轉換流程圖');
        return {width,height,blob,dataUrl:canvas.toDataURL()};
    }

    async function getAltWDiagramSnapshots(target) {
        const diagrams=findLatestAnswerVisualDiagrams(target).filter(d=>
            !target.graphics?.some(g=>d.node.contains(g.host)));
        const snapshots=[];
        const failures=[];
        for (let i=0;i<diagrams.length;i++) {
            try {
                const image=await renderAltWWithRetry(()=>renderedDiagramPng(diagrams[i]),target.check);
                snapshots.push({...image,kind:diagrams[i].kind,
                    sourceNode:target.graphics?.cardCopies?.get(diagrams[i].node) || diagrams[i].node,sourceText:diagrams[i].text,index:i});
            } catch(error) {
                console.warn('[AI Prompt Bridge] v1.95.8 visual block unavailable',
                    {kind:diagrams[i].kind,index:i,error});
                failures.push({kind:diagrams[i].kind,stage:'轉圖',index:i,reason:String(error?.message||error),preview:diagrams[i].text.slice(0,60)});
            }
        }
        for (const slot of target.element.querySelectorAll('[data-apb-flow]')) {
            const graphic=target.graphics?.[Number(slot.dataset.apbFlow)];
            if (!graphic) continue;
            try {
                const image=graphic.saved || await renderAltWWithRetry(()=>altWFlowImage(graphic),target.check);
                rememberFlow(target.memory,graphic,image);
                snapshots.push({...image,kind:'flow',sourceNode:slot,alt:graphic.label,sourceText:graphic.label.replace(/\s+/g,''),index:diagrams.length+snapshots.length});
            } catch(error) {
                failures.push({kind:'flow',stage:'轉圖',reason:String(error?.message||error),preview:graphic.label.slice(0,60)});
            }
        }
        return {snapshots,failures};
    }

    // Replace matching diagram IN PLACE after all OneNote text validation,
    // avoiding duplicate text followed by an unrelated image at the very end.
    function replaceOfficeGraphicsInPlace(clone,snapshots) {
        const compact=s=>String(s||'').replace(/\s+/g,'');
        for (const snap of snapshots) {
            // Stable source-to-clone anchor survives Office removal of checkbox
            // controls, Copy buttons, SVG icons, and their textual fingerprints.
            const anchored=[...clone.querySelectorAll('[data-apb-visual-anchor]')]
                .find(n=>n.getAttribute('data-apb-visual-anchor')===String(snap.index));
            const all=[...clone.querySelectorAll('figure,section,div,[role="img"]')]
                .filter(n=>!n.closest('[data-ai-prompt-bridge-visual-snapshot]') &&
                    !n.querySelector('[data-ai-prompt-bridge-visual-snapshot],[data-apb-visual-anchor]') &&
                    !n.hasAttribute('data-apb-visual-anchor'));
            // Exact normalized text first. Handle the rare case where the Office
            // cleaner removes a small action label within the visual by requiring
            // BOTH the beginning and ending of the meaningful fingerprint and
            // a close total character count. Never replace a whole reply.
            const exact=all.filter(n=>compact(n.textContent)===snap.sourceText);
            const prefix=snap.sourceText.slice(0,Math.min(26,snap.sourceText.length));
            const suffix=snap.sourceText.slice(-Math.min(26,snap.sourceText.length));
            const near=all.filter(n=>{
                const text=compact(n.textContent);
                return snap.sourceText.length>=40 && text.length>=30 &&
                    text.length<=snap.sourceText.length*1.12 &&
                    text.length>=snap.sourceText.length*.76 &&
                    text.startsWith(prefix) && text.endsWith(suffix);
            });
            const candidates=exact.length?exact:near;
            candidates.sort((a,b)=>a.querySelectorAll('*').length-b.querySelectorAll('*').length);
            const node=anchored || candidates[0];
            if (!node || node.querySelector('[data-ai-prompt-bridge-visual-snapshot],[data-apb-visual-anchor]'))
                throw new Error('無法安全定位圖形，保留原文與其他插圖');
            const visual=document.createElement('figure');
            visual.setAttribute('data-ai-prompt-bridge-visual-snapshot',snap.kind);
            visual.style.cssText='margin:12pt auto 16pt auto;padding:0;max-width:100%;line-height:normal;text-align:center;';
            const img=document.createElement('img');
            img.src=snap.dataUrl;
            img.alt=snap.alt || 'ChatGPT '+snap.kind+' 圖形快照';
            // Office often displays data-URI images smaller than the original
            // ChatGPT content width. Increase the physical export dimensions
            // while preserving aspect ratio and respecting the page width.
            const factor=snap.kind==='architecture'?1.38:
                snap.kind==='roadmap'?1.28:snap.kind==='pacing'?1.25:1.14;
            const displayWidth=Math.round(Math.min(1100,snap.width*factor));
            img.width=displayWidth;img.height=Math.round(snap.height*displayWidth/snap.width);
            // Explicit pixel dimensions survive Office HTML sanitization more
            // reliably than max-width alone. The source is rasterized at 2x.
            img.style.cssText='display:block;width:'+displayWidth+'px;max-width:100%;height:auto;border:0;margin:0 auto;';
            visual.appendChild(img);
            node.replaceWith(visual);
        }
    }

    // One answer only. Keep PNGs in this tab and never persist conversation data.
    let flowMemory=null;
    function flowVersion(g) {
        const n=g.node;
        return n.matches('svg') ? n.outerHTML : n.matches('img') ? n.currentSrc||n.src : '';
    }

    function attachFlowMemory(latest,graphics) {
        const prose=latest.node.cloneNode(true);
        prose.querySelectorAll('[data-apb-flow],[data-apb-pending],svg,canvas,iframe').forEach(n=>n.remove());
        const key=prose.textContent.replace(/\s+/g,' ').trim();
        if (!flowMemory || flowMemory.anchor!==latest.anchor || flowMemory.url!==location.href ||
            flowMemory.key!==key || flowMemory.owner!==graphics.owner) {
            flowMemory={anchor:latest.anchor,url:location.href,key,owner:graphics.owner,
                entries:new Map(),peak:0,changed:performance.now(),shape:null,visited:false};
        }
        const mem=flowMemory;
        for (const g of graphics) {
            g.version=flowVersion(g);
            const old=mem.entries.get(g.host);
            if (old && old.version===g.version && g.version && old.rect.width===g.rect.width &&
                old.rect.height===g.rect.height) g.saved=old.saved;
            else if (old && old.version!==g.version) mem.entries.delete(g.host);
        }
        for (const old of mem.entries.values()) {
            if (graphics.some(g=>g.host===old.host)) continue;
            // Require the very same host or an empty surviving wrapper.
            const pending=graphics.pending?.get(old.host);
            const parent=graphics.parents?.get(old.parent);
            if (pending && old.version && flowVersion(old)!==old.version) continue;
            const before=graphics.parents?.get(old.before);
            const after=graphics.parents?.get(old.after);
            const bounded=before && after && before.parentElement===parent &&
                after.parentElement===parent && before.nextElementSibling===after;
            if (!pending && (!parent || old.host.isConnected ||
                !(bounded || (old.alone && !parent.childElementCount && !parent.textContent.trim())))) continue;
            const place=pending || parent;
            if (!latest.node.contains(place)) continue;
            const slot=document.createElement('div');
            slot.dataset.apbFlow=String(graphics.push({...old,restored:true})-1);
            slot.textContent=old.label;
            if (pending) pending.replaceWith(slot);
            else if (bounded) after.before(slot);
            else parent.appendChild(slot);
        }
        const shape=JSON.stringify(graphics.map(g=>[g.label,g.rect.width,g.rect.height,g.version]));
        if (mem.shape!==shape) {mem.shape=shape;mem.changed=performance.now();}
        mem.peak=Math.max(mem.peak,graphics.length);
        return mem;
    }

    function rememberFlow(mem,g,image) {
        if (!mem || mem!==flowMemory || image.blob.size>4000000 || g.restored) return;
        const parent=g.host.parentElement;
        if (!parent || !g.host.isConnected || flowVersion(g)!==g.version) return;
        const items=mem.entries;
        // A virtualized renderer can remount a new SVG inside the same slot.
        for (const [host,old] of items) {
            if (!host.isConnected && old.parent===parent && old.alone) items.delete(host);
        }
        items.delete(g.host);
        items.set(g.host,{...g,parent,alone:parent.childElementCount===1,saved:image,
            before:g.host.previousElementSibling,after:g.host.nextElementSibling});
        let bytes=0;
        for (const e of items.values()) bytes+=e.saved.blob.size;
        while (items.size>12 || bytes>12000000) {
            const first=items.keys().next().value;
            bytes-=items.get(first).saved.blob.size;
            items.delete(first);
        }
    }

    async function warmFlows(target) {
        if (!target?.memory) return;
        for (const g of target.graphics.slice(0,12)) {
            if (g.saved || target.memory!==flowMemory || !g.host.isConnected) continue;
            try {
                const image=await altWFlowImage(g);
                rememberFlow(target.memory,g,image);
            } catch (_) { /* Foreground capture retries and reports failures. */ }
        }
    }

    function observeLatestFlows() {
        if (getSiteName()!=='ChatGPT') return;
        let timer=0, running=false, dirty=false;
        function queue() {
            if (timer) return;
            timer=setTimeout(async()=>{
                timer=0;
                if (altWInProgress || document.hidden) return;
                if (running) {dirty=true;return;}
                if (!isLatestChatGPTAnswerReady()) {flowMemory=null;return;}
                running=true;
                try {
                    const main=latestChatGPTThread();
                    if (main && (flowMemory || main.querySelector('svg,canvas,iframe,img')))
                        await warmFlows(getBoundedLatestChatGPTAnswer(true));
                } catch(e) { console.debug('[AI Prompt Bridge] background flow scan',e); }
                finally {running=false;if (dirty) {dirty=false;queue();}}
            },180);
        }
        const observer=new MutationObserver(records=>{
            if (records.some(r=>r.target.closest?.('main,[role="main"]') ||
                [...r.addedNodes].some(n=>n.matches?.('main,[role="main"]')))) queue();
        });
        observer.observe(document.body,{childList:true,subtree:true,attributes:true,
            attributeFilter:['width','height','viewBox','aria-busy','src','hidden']});
        document.addEventListener('scroll',queue,{passive:true,capture:true});
        document.addEventListener('visibilitychange',queue);
        window.addEventListener('resize',queue,{passive:true});
        window.addEventListener('pagehide',()=>{flowMemory=null;});
        queue();
    }

    // Visit only the latest response, including nested ChatGPT scroll containers.
    async function visitAltWAnswer(initial) {
        const mem=initial.memory, anchor=initial.anchor;
        if (!mem || mem.visited || !anchor?.isConnected) return initial;
        const main=latestChatGPTThread();
        if (!main || !main.contains(anchor)) return initial;
        let box=anchor.parentElement;
        while (box && box!==document.body && !(box.scrollHeight>box.clientHeight+2 &&
            /auto|scroll/.test(getComputedStyle(box).overflowY))) box=box.parentElement;
        const root=!box || box===document.body;
        if (root) box=document.scrollingElement;
        const height=root ? innerHeight : box.clientHeight;
        if (height<120) return initial;
        const range=document.createRange();
        range.selectNodeContents(main);
        if (anchor.matches('[data-message-author-role="assistant"],[data-testid*="assistant-message"]'))
            range.selectNode(anchor);
        else range.setStartAfter(anchor);
        const bounds=()=>range.getBoundingClientRect();
        if (bounds().height<=height*0.95) return initial;
        const original=box.scrollTop;
        const move=top=>box.scrollTo({top,behavior:'instant'});
        const offset=()=>box.scrollTop-(root?0:box.getBoundingClientRect().top);
        let interrupted=false, finished=false;
        const interrupt=()=>{interrupted=true;};
        const events=['wheel','touchstart','pointerdown'];
        events.forEach(e=>window.addEventListener(e,interrupt,true));
        toast('Alt+W 正在巡覽最新回答，完成後會回到原位…','#0369a1',1800);
        try {
            let top=Math.max(0,offset()+bounds().top);
            for (let i=0;i<32;i++) {
                if (interrupted || location.href!==initial.url || !anchor.isConnected) return null;
                move(top);
                await altWDelay(155);
                const t=freshAltWTurn(initial);
                if (!t || interrupted) return null;
                await warmFlows(t);
                if (offset()+bounds().bottom<=box.scrollTop+height+2 ||
                    box.scrollTop+height>=box.scrollHeight-2) {finished=true;break;}
                top=box.scrollTop+height*0.76;
            }
        } finally {
            events.forEach(e=>window.removeEventListener(e,interrupt,true));
            if (!interrupted && location.href===initial.url && anchor.isConnected) move(original);
        }
        if (interrupted) return null;
        await altWDelay(100);
        const current=freshAltWTurn(initial);
        if (current) {
            current.url=initial.url;
            current.memory.visited=finished && current.graphics.length>0;
            current.incompleteVisit=!finished;
        }
        return current;
    }

    // Sample the same user turn repeatedly. A missing stop button only means
    // generation has ended, not that the renderer has mounted all graphics.
    const altWDelay=ms=>new Promise(resolve=>setTimeout(resolve,ms));
    function altWProbe(target) {
        const slots=[...target.element.querySelectorAll('[data-apb-flow]')];
        const flows=slots.map(s=>target.graphics[Number(s.dataset.apbFlow)]).filter(Boolean);
        const cards=findLatestAnswerVisualDiagrams(target).filter(d=>
            !flows.some(g=>d.node.contains(g.host)));
        const waiting=target.element.querySelectorAll(
            '[aria-busy="true"],[data-apb-pending],.mermaid:empty,[data-testid*="diagram"]:empty'
        ).length;
        const shape=(n,r,t)=>[n.localName,Math.round(r.width),Math.round(r.height),t,n.childElementCount];
        const signature=JSON.stringify([target.sourceText,waiting,
            flows.map(g=>shape(g.node,g.rect,g.label)),
            cards.map(d=>shape(d.node,d.node.getBoundingClientRect(),d.text))]);
        return {signature,waiting,count:slots.length+cards.length};
    }

    function freshAltWTurn(initial) {
        if (location.href!==initial.url || !isLatestChatGPTAnswerReady()) return null;
        const current=getBoundedLatestChatGPTAnswer(true);
        return current && current.anchor===initial.anchor ? current : null;
    }

    async function settleAltW(initial) {
        const first=altWProbe(initial);
        const mem=initial.memory;
        if (mem && first.count>0 && first.count===mem.peak && !first.waiting &&
            initial.graphics.every(g=>g.saved) && performance.now()-mem.changed>=1200 && !initial.incompleteVisit) {
            initial.check={...first,peak:first.count,timedOut:false};
            return initial;
        }
        const start=performance.now();
        let loading=first.waiting>0 || first.count===0;
        let target=initial, previous='', changed=start, repeats=0, peak=0;
        toast('Alt+W 正在確認圖形與排版…','#0369a1',1200);
        for (;;) {
            const probe=altWProbe(target);
            const now=performance.now();
            if (probe.count!==first.count || probe.waiting) loading=true;
            peak=Math.max(peak,probe.count,mem?.peak||0);
            if (previous!==probe.signature) {
                previous=probe.signature;
                changed=now;
                repeats=0;
            } else repeats++;
            const settled=!probe.waiting && probe.count===peak && repeats>=3 &&
                now-changed>=1200 && (!loading || now-start>=5000);
            if (settled || now-start>=5000) {
                target.check={...probe,peak,timedOut:!settled || !!initial.incompleteVisit};
                target.url=initial.url;
                console.info('[AI Prompt Bridge] Alt+W render check',{
                    ms:Math.round(now-start),peak,count:probe.count,pending:probe.waiting,settled});
                return target;
            }
            await altWDelay(Math.min(300,5000-(now-start)));
            target=freshAltWTurn(initial);
            if (!target) return null;
        }
    }

    async function renderAltWWithRetry(render,enabled) {
        for (let attempt=0;;attempt++) {
            try { return await render(); }
            catch (error) {
                if (!enabled || attempt>=3 || error.name==='SecurityError') throw error;
                await altWDelay(150*(attempt+1));
            }
        }
    }

    let altWInProgress=false;
    async function copyRichTextForOffice() {
        if (altWInProgress) return;
        altWInProgress=true;
        try { await runAltWCopy(); }
        catch(error) {
            console.error('[AI Prompt Bridge] Alt+W failed',error);
            alert('Alt+W 複製失敗，請檢查 Console。');
        } finally { altWInProgress=false; }
    }

    async function runAltWCopy() {
        let target = await getAltWRichCopyTargetStable("Alt+W");
        if (target?.boundedTurn && target.graphics) {
            target.url=location.href;
            target=await visitAltWAnswer(target);
            if (target) target=await settleAltW(target);
        }
        if (!target || !target.element) {
            alert("Alt+W 尚未找到可確認屬於最新回合的完整回答；未改動剪貼簿。請檢查 Console 的 [AI Prompt Bridge] 診斷訊息。");
            return;
        }
        if (!target.boundedTurn && isAltWMissingEarlierVisibleAnswer(target)) {
            alert("Alt+W 偵測到最新回答前段未擷取完整，已取消複製以避免漏段。請檢查 Console 的回合容器診斷訊息。");
            console.warn('[AI Prompt Bridge] partial answer rejected', {source:target.source, chars:target.textLength});
            return;
        }

        if (target.source !== "selection" && target.source !== "dil-whole-response" && isLikelyWholeSessionElement(target.element)) {
            alert("Alt+W 偵測到候選內容可能包含多個回合，已取消複製。完整 Session 請使用 Alt+N。");
            return;
        }

        // v1.93 defense in depth: one reply only. Never export an unverified
        // DIL candidate as a full-session rich-text copy under Alt+W.
        if (getSiteName() === 'ChatGPT' &&
            !target.boundedTurn && document.querySelector('main [class*="DilResponseRoot"]') &&
            !isVerifiedSingleDilAnswer(target)) {
            console.warn('[AI Prompt Bridge] v1.93 Alt+W rejected non-single DIL target', target.source);
            alert('Alt+W：無法確認最新單則 AI 回答的範圍，已取消複製。整個 Session 請使用 Alt+N。');
            return;
        }

        // Rasterize meaningful visual diagrams from LIVE DOM first. The cloned HTML
        // below deliberately removes SVG and layout styles for readable OneNote text.
        let diagramSnapshots = [];
        let diagramFailures = [];
        try {
            const captured = await getAltWDiagramSnapshots(target);
            diagramSnapshots = captured.snapshots;
            diagramFailures = captured.failures;
        } catch (error) {
            // Never let the visual detector itself prevent copying valid text.
            console.error('[AI Prompt Bridge] visual detection failed',error);
            diagramFailures = [{kind:'unknown',reason:String(error)}];
        }
        // Temporarily label LIVE source containers before cloning. The marker
        // is removed immediately; no page appearance or checkbox state changes.
        const tagged=[];
        let clone;
        try {
            for (const snap of diagramSnapshots) {
                if (!snap.sourceNode || !target.element.contains(snap.sourceNode)) continue;
                const node=snap.sourceNode;
                tagged.push([node,node.getAttribute('data-apb-visual-anchor')]);
                node.setAttribute('data-apb-visual-anchor',String(snap.index));
            }
            const prepared=target.element.cloneNode(true);
            prepareAltWCode(prepared);
            clone=cleanRichClone(prepared);
        } finally {
            for (const [node,previous] of tagged) {
                if (previous===null) node.removeAttribute('data-apb-visual-anchor');
                else node.setAttribute('data-apb-visual-anchor',previous);
            }
        }
        absolutizeImageSources(clone);
        cleanOfficeExportElement(clone);
        const textContent = richElementToPlainText(clone,true);

        if (!validateDilCopyCompleteness(target, textContent, clone.textContent || "")) {
            alert("Alt+W：清理後的回答遺漏開頭、結尾或大量正文；已取消複製，剪貼簿不變。請查看 Console 診斷。");
            return;
        }

        if (!textContent || textContent.length < 2) {
            alert("Alt+W 抓到的內容是空的，已阻止複製。");
            return;
        }

        if (target.source !== "official-whole-turn" && target.source !== "official-content-root" && target.source !== "unified-answer" && target.source !== "dil-whole-response" && textContent.length < 250) {
            alert(`Alt+W 偵測到疑似片段輸出（${textContent.length} 字），已阻止複製，避免覆蓋剪貼簿。`);
            return;
        }

        // The legacy text blacklist is only a fallback heuristic. Never apply
        // historical conversation keywords to an independently verified DIL root.
        // validateDilCopyCompleteness already checked that substantive blocks survived.
        if (target.source !== "selection" && !target.boundedTurn && !isVerifiedSingleDilAnswer(target) && isBadAltWExportText(textContent)) {
            console.warn('[AI Prompt Bridge] v1.87 fallback text rejected', {
                source:target.source, chars:textContent.length
            });
            alert("Alt+W 偵測到未驗證候選內容疑似舊 session / composer 草稿，已停止複製；剪貼簿未變更。請查看 Console 診斷。");
            return;
        }
        if (isVerifiedSingleDilAnswer(target)) {
            console.info('[AI Prompt Bridge] v1.87 verified DIL single answer; legacy keyword blacklist bypassed', {
                sourceChars:target.textLength, exportedChars:textContent.length
            });
        }

        if (target.element?.getAttribute?.("data-ai-prompt-bridge-altw-markdown-root") === "1") {
            const cleanOfficeClone = sanitizeAltWMarkdownRootForOffice(clone);
            if (cleanOfficeClone) {
                clone.innerHTML = "";
                Array.from(cleanOfficeClone.childNodes).forEach((node) => clone.appendChild(node.cloneNode(true)));
            }
            normalizeAltWMarkdownRootOfficeFont(clone);
            normalizeAltWMarkdownRootBackgrounds(clone);
        }

        applyOneNoteInlineStyles(clone);


        applyReadableOneNoteStyles(clone);
        // Some renderers use a literal newline inside a pre-wrap paragraph.
        for (const para of clone.querySelectorAll('p')) {
            if (para.closest('pre,code,table') || para.children.length) continue;
            const parts=para.textContent.split(/\r?\n/);
            if (parts.length<2) continue;
            para.textContent=parts.shift();
            for (const part of parts) para.append(document.createElement('br'),part);
        }
        for (const para of clone.querySelectorAll('p + p')) {
            if (para.closest('li,td,th,blockquote,pre')) continue;
            para.style.marginTop='10pt';
            para.previousElementSibling.style.marginBottom='10pt';
        }
        const preConversionText = clone.textContent || '';
        const treeBlocks = promoteAltWRenderedTreeBlocks(clone);
        const phaseSections = preserveAltWPhaseSections(clone);
        const arrowProseRuns = preserveAltWInlineArrowProse(clone);
        const officeCodeBlocks = preserveAltWCodeBlocksForOneNote(clone);
        preserveOneNoteCodeAndQuotes(clone);
        if (!validateAltWStructuredConversion(preConversionText, clone)) {
            console.warn('[AI Prompt Bridge] v1.92 structural conversion lost text', {treeBlocks, phaseSections, arrowProseRuns, officeCodeBlocks});
            alert('Alt+W：結構化排版轉換後內容校驗失敗，已停止複製；剪貼簿不變。');
            return;
        }
        console.info('[AI Prompt Bridge] v1.92 OneNote structured export', {treeBlocks, phaseSections, arrowProseRuns, officeCodeBlocks});

        if (clone.querySelector('table[data-ai-prompt-bridge-onenote-lines="1"]')) {
            console.warn('[AI Prompt Bridge] v1.92 blocked legacy code-row table output');
            alert('Alt+W：偵測到舊版逐行表格轉換，已停止複製以避免破壞排版。');
            return;
        }
        // Match the Alt+N clipboard envelope and apply the base font inline
        // for Office paste targets that discard stylesheets.
        const officeFont = '"Microsoft JhengHei", "Segoe UI", Calibri, "Noto Sans TC", Arial, sans-serif';
        clone.querySelectorAll("*").forEach(node => {
            if (!node.style) return;
            node.style.fontFamily = node.closest('pre,code,[data-ai-prompt-bridge-codeblock="1"],[data-ai-prompt-bridge-code-lines="1"]')
                ? 'Consolas, "Microsoft JhengHei", monospace' : officeFont;
        });
        applyOfficeReadingSize(clone);
        // Word / OneNote can edit real tables. Give them explicit column
        // widths and visual separation; never turn them into miniature PNGs.
        clone.querySelectorAll('table').forEach(table => {
            if (table.closest('[data-ai-prompt-bridge-codeblock="1"]')) return;
            if (table.querySelectorAll('tr').length < 2) return;
            table.style.cssText += ';border-collapse:collapse;table-layout:auto;width:100%;max-width:920px;margin:9pt 0 13pt;';
            const headers = [...table.querySelectorAll('tr:first-child th')];
            if (headers.length === 3 && /階段/.test(headers[0].textContent||'') && /課表/.test(headers[1].textContent||'')) {
                const widths=['15%','60%','25%'];
                table.querySelectorAll('tr').forEach(tr => {
                    [...tr.querySelectorAll(':scope > th,:scope > td')].forEach((cell,i)=>{
                        if (i < 3) cell.style.width=widths[i];
                    });
                });
            }
            table.querySelectorAll('th,td').forEach(cell => {
                cell.style.border='1px solid #d1d5db';
                cell.style.padding='7pt 9pt';
                cell.style.verticalAlign='top';
                cell.style.whiteSpace='normal';
                cell.style.wordBreak='break-word';
                cell.style.setProperty('font-size','14pt','important');
            });
            table.querySelectorAll('th').forEach(th=>{th.style.fontWeight='700';th.style.backgroundColor='#f1f5f9';});
        });
        // Only remove literal entity debris in text nodes, without decoding
        // markup (which would corrupt tags/attributes or break an image URL).
        const cleaner=document.createTreeWalker(clone,NodeFilter.SHOW_TEXT);
        while (cleaner.nextNode()) {
            const n=cleaner.currentNode;
            if (n.parentElement.closest('pre,code,[data-ai-prompt-bridge-code-lines]')) continue;
            n.textContent=(n.textContent||'').replace(/(?:&#x20;|&#32;|&nbsp;)/gi,' ').replace(/[\u200b\u2060]/g,'');
        }
        if (diagramSnapshots.length) {
            const usable=[];
            for (const snap of diagramSnapshots) {
                try { replaceOfficeGraphicsInPlace(clone,[snap]); usable.push(snap); }
                catch (error) {
                    console.warn('[AI Prompt Bridge] graphic replacement omitted',snap.kind,error);
                    diagramFailures.push({kind:snap.kind,stage:'放回原位',reason:String(error?.message||error),preview:snap.sourceText.slice(0,60)});
                }
            }
            diagramSnapshots=usable;
        }
        let acknowledged=false;
        if (target.check) {
            const fresh=freshAltWTurn(target);
            if (!fresh || altWProbe(fresh).signature!==target.check.signature) {
                alert('Alt+W 擷取期間回答或圖形已改變，已保留原剪貼簿，請等畫面穩定後再試。');
                return;
            }
            const embedded=clone.querySelectorAll('[data-ai-prompt-bridge-visual-snapshot] img[src^="data:image/png"]').length;
            if (target.check.timedOut || embedded<target.check.peak || embedded!==diagramSnapshots.length) {
                const reason=target.check.timedOut ? '圖形等待逾時' : '圖形數量不符';
                const details=diagramFailures.slice(0,3).map(f=>
                    (f.stage||'偵測')+'失敗 ['+(f.preview||f.kind).slice(0,45)+'] '+String(f.reason).slice(0,100));
                if (!details.length && embedded<target.check.peak)
                    details.push('先前偵測到的部分圖形已無法定位，請核對原文。');
                const detail=details.length ? '\n'+details.join('\n')+'\n' : '';
                if (!confirm('Alt+W '+reason+'，可能缺圖。掃描最多 '+target.check.peak+
                    ' 張，待載入標記 '+target.check.waiting+' 個，已嵌入 '+embedded+
                    ' 張。'+detail+'要複製目前內容嗎？取消可保留原剪貼簿。')) return;
                acknowledged=true;
                const checked=freshAltWTurn(target);
                if (!checked || altWProbe(checked).signature!==target.check.signature) {
                    alert('確認期間回答已改變，保留原剪貼簿。');
                    return;
                }
            }
        }
        // Diagnostics are actionable without requiring users to guess which
        // card failed. This is intentionally informational; readable content
        // is still exported even when a graphic cannot be captured.
        const reportAltW=()=>{
            const notice='Alt+W v'+AI_PROMPT_BRIDGE_VERSION+' 已複製最新 AI 回答：'+textContent.length+
                ' 字，嵌入圖形 '+diagramSnapshots.length+' 張';
            if (target.check && !diagramSnapshots.length)
                toast(notice+'（未偵測到可嵌入圖形，請核對原文）','#a16207',3200);
            else toast(notice);
        };
        const graphicFailureMessage = () => diagramFailures.slice(0,3).map(f =>
            `${f.kind||'unknown'}：${String(f.reason||'unknown').slice(0,110)}${f.preview?' ['+f.preview.slice(0,28)+']':''}`
        ).join('\n');
        const htmlContent = normalizeRichHtml(clone.innerHTML || `<pre>${escapeHtml(textContent)}</pre>`);

        try {
            if (typeof ClipboardItem !== "undefined" && navigator.clipboard?.write) {
                await navigator.clipboard.write([
                    new ClipboardItem(Object.assign({
                        "text/html": new Blob([htmlContent], { type: "text/html" }),
                        "text/plain": new Blob([textContent], { type: "text/plain" })
                    }, diagramSnapshots.length ? {"image/png":diagramSnapshots[0].blob} : {}))
                ]);
                reportAltW();
                if (!acknowledged && diagramFailures.length) alert(`Alt+W 已複製文字及可用圖片，但 ${diagramFailures.length} 個圖形未能完整保留。\n${graphicFailureMessage()}\n詳細資訊亦已寫入 Console。`);
                return;
            }
        } catch (error) {
            console.warn("[AI Prompt Bridge] Alt+W rich clipboard write failed", error);
        }

        if (diagramSnapshots.length) {
            // The HTML already embeds PNG as data URIs; try clipboard copy
            // event if ClipboardItem(image/png) is rejected by Opera.
            console.warn('[AI Prompt Bridge] PNG clipboard API unavailable; trying HTML copy event');
        }
        try {
            if (writeSingleAnswerViaCopyEvent(htmlContent, textContent)) {
                reportAltW();
                if (!acknowledged && diagramFailures.length) alert(`Alt+W 已複製文字及可用圖片，但 ${diagramFailures.length} 個圖形未能完整保留。\n${graphicFailureMessage()}\n詳細資訊亦已寫入 Console。`);
                return;
            }
        } catch (error) {
            console.warn("[AI Prompt Bridge] Alt+W copy event failed", error);
        }
        alert("Alt+W 無法寫入新版剪貼簿內容。剪貼簿可能仍保留上一次複製的內容。");
    }


    async function captureCurrentAnswer() {
        const selected = getSelectedText();
        let text = getLastAnswer();

        if (!text) {
            const fallback = getLatestAnswerElement();
            text = fallback ? normalizeText(fallback.innerText || fallback.textContent || "") : "";
        }

        if (!text) {
            alert("沒有抓到內容。請先手動選取文字，或確認目前頁面有 AI 回覆。");
            return;
        }

        const payload = await savePayload(text, selected ? "selection" : "last-answer");

        copyText(payload.content, `已暫存並複製原文：${payload.source}`);
    }

    async function captureFullSession() {
        if (['ChatGPT','Gemini'].includes(getSiteName())) {
            const check = diagnoseUnifiedSession();
            if (!check.valid) {
                alert(`Alt+S 無法確認已載入完整對話（User ${check.status.users} / AI ${check.status.assistants}）。未改動剪貼簿。請查看 Console 的 v1.85 session verification。`);
                return;
            }
        }
        const text = getCurrentSessionText();

        if (!text || text.length < 20) {
            alert("沒有抓到完整 session。請確認頁面已有對話內容。");
            return;
        }

        // Full-session export must preserve raw text.
        // Do NOT run preferCodeOrText() here, otherwise any Markdown code block will cause
        // the exporter to keep only code blocks and drop normal conversation text.
        const payload = await savePayload(text, "full-session", { preserveRaw: true });
        copyText(payload.content, `已複製完整 Session：${payload.source}（${payload.content.length} 字）`);
    }

    async function copyFullSessionRawText() {
        await captureFullSession();
    }

    async function copyRawPayload() {
        const payload = await loadPayload();
        if (!payload || !payload.content) {
            alert("暫存區是空的。請先在另一個 AI 回覆頁按 Alt+C 或點 ①。");
            return;
        }

        copyText(payload.content, "已複製暫存原文");
    }

    async function copyPrompt(builder, message = "已複製 Prompt 到剪貼簿") {
        const payload = await loadPayload();

        if (!payload || !payload.content) {
            alert("暫存區是空的。請先在另一個 AI 回覆頁按 Alt+C 或點 ①。");
            return;
        }

        copyText(builder(payload), message);
    }

    function createButton(label, onClick, color = "#374151") {
        const button = document.createElement("button");

        button.textContent = label;
        button.style.cursor = "pointer";
        button.style.border = "0";
        button.style.borderRadius = "8px";
        button.style.padding = "7px 9px";
        button.style.background = color;
        button.style.color = "#fff";
        button.style.textAlign = "left";
        button.style.fontSize = "12px";
        button.style.fontWeight = "600";
        button.style.width = "100%";

        button.addEventListener("click", onClick);
        return button;
    }

    async function savePanelPosition(panel) {
        const pos = {
            right: panel.style.right,
            bottom: panel.style.bottom,
            left: panel.style.left,
            top: panel.style.top
        };
        await gmSet(PANEL_POS_KEY, pos);
    }

    async function restorePanelPosition(panel) {
        const pos = await gmGet(PANEL_POS_KEY, null);

        if (!pos) {
            panel.style.right = "14px";
            panel.style.bottom = "14px";
            return;
        }

        panel.style.right = pos.right || "";
        panel.style.bottom = pos.bottom || "";
        panel.style.left = pos.left || "";
        panel.style.top = pos.top || "";
    }

    async function updateStatus() {
        const title = document.querySelector(`#${PANEL_ID} .ai-bridge-panel-title`);
        if (!title) {
            return;
        }

        const collapsed = await gmGet(COLLAPSED_KEY, false);
        const ready = await hasPayload();
        const status = ready ? "🟢" : "⚪";
        const projectLabel = selectedProjectKey && selectedProjectKey !== "auto" ? ` [${selectedProjectKey}]` : " [auto]";
        title.textContent = collapsed ? `AI Prompt ${status}${projectLabel} △` : `AI Prompt Bridge ${status}${projectLabel} ▽`;
    }

    async function setCollapsed(panel, content, collapsed) {
        content.style.display = collapsed ? "none" : "flex";
        panel.style.width = collapsed ? "154px" : "270px";
        await gmSet(COLLAPSED_KEY, collapsed);
        await updateStatus();
    }

    function ensureRestoreBubble() {
        let bubble = document.getElementById(BUBBLE_ID);
        if (bubble) {
            return bubble;
        }

        bubble = document.createElement("button");
        bubble.id = BUBBLE_ID;
        bubble.textContent = "R";
        bubble.title = "AI Prompt Bridge 已隱藏。點擊恢復面板，或按 Alt+B。";
        bubble.style.position = "fixed";
        bubble.style.right = "14px";
        bubble.style.bottom = "14px";
        bubble.style.zIndex = "10001";
        bubble.style.width = "42px";
        bubble.style.height = "42px";
        bubble.style.borderRadius = "999px";
        bubble.style.border = "0";
        bubble.style.background = "#10b981";
        bubble.style.color = "#fff";
        bubble.style.fontWeight = "800";
        bubble.style.fontSize = "18px";
        bubble.style.cursor = "pointer";
        bubble.style.boxShadow = "0 8px 24px rgba(0,0,0,.30)";
        bubble.style.display = "none";

        bubble.addEventListener("click", async () => {
            await showPanelAtDefaultPosition();
        });

        (document.body || document.documentElement).appendChild(bubble);
        return bubble;
    }

    function showBubble(show) {
        const bubble = ensureRestoreBubble();
        bubble.style.display = show ? "block" : "none";
    }

    async function resetPanelPosition(panel) {
        panel.style.left = "";
        panel.style.top = "";
        panel.style.right = "14px";
        panel.style.bottom = "14px";
        await savePanelPosition(panel);
    }

    async function showPanelAtDefaultPosition() {
        let panel = document.getElementById(PANEL_ID);

        if (!panel) {
            await gmSet(HIDDEN_KEY, false);
            await gmSet(PANEL_POS_KEY, null);
            await ensurePanel();
            panel = document.getElementById(PANEL_ID);
        }

        if (panel) {
            await resetPanelPosition(panel);
            panel.style.display = "block";
        }

        showBubble(false);
        await gmSet(HIDDEN_KEY, false);
        toast("面板已恢復");
    }

    async function setHidden(panel, hidden) {
        if (!panel) {
            panel = document.getElementById(PANEL_ID);
        }

        if (panel) {
            panel.style.display = hidden ? "none" : "block";
        }

        showBubble(hidden);
        await gmSet(HIDDEN_KEY, hidden);

        if (hidden) {
            toast("面板已隱藏，點右下 R 或 Alt+B 可恢復");
        } else {
            toast("面板已顯示");
        }
    }

    function isInteractivePanelTarget(target) {
        if (!target || !target.closest) return false;

        return Boolean(target.closest([
            "button",
            "select",
            "option",
            "input",
            "textarea",
            "a",
            "label",
            "[contenteditable='true']",
            "[role='button']",
            "[data-ai-bridge-no-drag='1']"
        ].join(",")));
    }

    function makeDraggable(panel, dragSurface, clickHandle = null) {
        let isDragging = false;
        let moved = false;
        let startX = 0;
        let startY = 0;
        let startLeft = 0;
        let startTop = 0;

        dragSurface.addEventListener("mousedown", (event) => {
            if (event.button !== 0) return;
            if (isInteractivePanelTarget(event.target)) return;

            isDragging = true;
            moved = false;
            startX = event.clientX;
            startY = event.clientY;

            const rect = panel.getBoundingClientRect();
            startLeft = rect.left;
            startTop = rect.top;

            panel.style.left = `${startLeft}px`;
            panel.style.top = `${startTop}px`;
            panel.style.right = "";
            panel.style.bottom = "";
            panel.style.cursor = "grabbing";

            event.preventDefault();
        });

        document.addEventListener("mousemove", (event) => {
            if (!isDragging) return;

            const dx = event.clientX - startX;
            const dy = event.clientY - startY;

            if (Math.abs(dx) > 3 || Math.abs(dy) > 3) {
                moved = true;
            }

            const nextLeft = Math.max(4, Math.min(window.innerWidth - 80, startLeft + dx));
            const nextTop = Math.max(4, Math.min(window.innerHeight - 40, startTop + dy));

            panel.style.left = `${nextLeft}px`;
            panel.style.top = `${nextTop}px`;
        });

        document.addEventListener("mouseup", async () => {
            if (!isDragging) return;
            isDragging = false;
            panel.style.cursor = "";

            await savePanelPosition(panel);

            if (moved) {
                panel.dataset.justDragged = "1";
                if (clickHandle) {
                    clickHandle.dataset.justDragged = "1";
                }

                setTimeout(() => {
                    panel.dataset.justDragged = "0";
                    if (clickHandle) {
                        clickHandle.dataset.justDragged = "0";
                    }
                }, 180);
            }
        });
    }

    async function ensurePanel() {
        if (document.getElementById(PANEL_ID)) {
            await updateStatus();
            return;
        }

        const hidden = await gmGet(HIDDEN_KEY, false);
        const collapsed = await gmGet(COLLAPSED_KEY, false);
        showBubble(hidden);

        const panel = document.createElement("div");
        panel.id = PANEL_ID;
        panel.style.position = "fixed";
        panel.style.zIndex = "9999";
        panel.style.background = "#111827";
        panel.style.color = "#fff";
        panel.style.padding = "10px";
        panel.style.borderRadius = "12px";
        panel.style.boxShadow = "0 8px 24px rgba(0,0,0,.25)";
        panel.style.fontFamily = "Arial, sans-serif";
        panel.style.maxWidth = "300px";
        panel.style.userSelect = "none";
        panel.title = "空白處可拖曳移動；按鈕與下拉選單仍可正常點擊";
        panel.style.display = hidden ? "none" : "block";

        await restorePanelPosition(panel);

        const title = document.createElement("div");
        title.className = "ai-bridge-panel-title";
        title.style.fontWeight = "700";
        title.style.fontSize = "13px";
        title.style.marginBottom = "6px";
        title.style.cursor = "grab";
        title.style.color = "#ffffff";
        title.title = "可拖曳移動；點擊可收合 / 展開。面板其他非功能區域也可拖曳。";

        const content = document.createElement("div");
        content.style.display = collapsed ? "none" : "flex";
        content.style.flexDirection = "column";
        content.style.gap = "6px";

        title.addEventListener("click", async (event) => {
            if (event.detail !== 1) return;
            if (title.dataset.justDragged === "1" || panel.dataset.justDragged === "1") return;
            const nextCollapsed = content.style.display !== "none";
            await setCollapsed(panel, content, nextCollapsed);
        });

        content.appendChild(createProjectSelector());
        content.appendChild(createButton("① 抓這邊並複製 Alt+C", captureCurrentAnswer, "#2563eb"));
        content.appendChild(createButton("② 複製暫存原文", copyRawPayload, "#4b5563"));
        content.appendChild(createButton("③ 給 Gemini 看 UI", () => copyPrompt(buildVisualReview, "已複製 Visual Review Prompt"), "#374151"));
        content.appendChild(createButton("④ 給對方審 Code", () => copyPrompt(buildCodeReview, "已複製 Code Review Prompt"), "#374151"));
        content.appendChild(createButton("⑤ 給 ChatGPT 轉 Cursor Alt+V", () => copyPrompt(buildCursorFix, "已複製 Cursor Fix Prompt"), "#059669"));
        content.appendChild(createButton("⑥ 變成 Cursor Rule", () => copyPrompt(buildRule, "已複製 Make Rule Prompt"), "#7c3aed"));
        content.appendChild(createButton("⑦ Alt+S 全 Session 原始純文字", copyFullSessionRawText, "#be123c"));
        content.appendChild(createButton("⑨ Alt+N 全 Session → OneNote/Word 16pt", () => copyFullSessionRichTextForOffice("Alt+N"), "#d97706"));
        content.appendChild(createButton("Alt+J 選擇問答回合", showRoundPicker, "#0f766e"));
        content.appendChild(createButton("指定對話網址 → OneNote", chooseSession, "#0f766e"));
        content.appendChild(createButton("⑫ 整理成筆記 Prompt Alt+Shift+N", () => copyPrompt(buildOneNotePrompt, "已複製 OneNote 筆記整理 Prompt"), "#92400e"));
        content.appendChild(createButton("⑩ Alt+W 最新回答整段 → OneNote/Word", copyRichTextForOffice, "#0891b2"));
        content.appendChild(createButton("⑪ 全 Session → OneNote/Word 備用按鈕", () => copyFullSessionRichTextForOffice("Button"), "#0e7490"));
        content.appendChild(createButton("⑧ 重置面板位置", async () => {
            const p = document.getElementById(PANEL_ID);
            if (p) {
                await resetPanelPosition(p);
                await setHidden(p, false);
                toast("面板位置已重置到右下角");
            }
        }, "#0f766e"));

        const hint = document.createElement("div");
        hint.textContent = "Alt+W=最新回答整段 / Alt+N=全Session到OneNote / Alt+S=全Session原文";
        hint.style.fontSize = "11px";
        hint.style.color = "#d1d5db";
        hint.style.marginTop = "2px";
        hint.style.lineHeight = "1.35";

        const hideButton = createButton("🙈 隱藏 Alt+B", async () => setHidden(panel, true), "#4b5563");

        content.appendChild(hint);
        content.appendChild(hideButton);

        panel.appendChild(title);
        panel.appendChild(content);
        (document.body || document.documentElement).appendChild(panel);

        await setCollapsed(panel, content, collapsed);
        makeDraggable(panel, panel, title);
        await updateStatus();
    }

    function toast(message, color = "#10b981", duration = 1700) {
        const el = document.createElement("div");
        el.textContent = message;
        el.style.position = "fixed";
        el.style.right = "14px";
        el.style.bottom = "205px";
        el.style.zIndex = "10000";
        el.style.background = color;
        el.style.color = "#fff";
        el.style.padding = "8px 12px";
        el.style.borderRadius = "10px";
        el.style.fontSize = "13px";
        el.style.boxShadow = "0 8px 24px rgba(0,0,0,.25)";
        (document.body || document.documentElement).appendChild(el);
        setTimeout(() => el.remove(), duration);
    }

    // Handle Alt+W before the event reaches document-level page shortcuts.
    window.addEventListener("keydown", event => {
        if (!event.altKey || event.shiftKey || event.ctrlKey || event.metaKey || event.code !== "KeyJ") return;
        event.preventDefault();
        event.stopImmediatePropagation();
        if (!event.repeat) showRoundPicker();
    }, true);

    window.addEventListener("keydown", async event => {
        if (!event.altKey || event.shiftKey || event.ctrlKey || event.metaKey ||
            (event.code !== "KeyW" && (event.key || "").toLowerCase() !== "w")) return;
        event.preventDefault();
        event.stopImmediatePropagation();
        if (!event.repeat) await copyRichTextForOffice();
    }, true);

    document.addEventListener("keydown", async (event) => {
        const key = (event.key || "").toLowerCase();
        const code = event.code || "";

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "c" || code === "KeyC")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await captureCurrentAnswer();
        }

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "v" || code === "KeyV")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyPrompt(buildCursorFix, "已複製 Cursor Fix Prompt");
        }

        if (event.altKey && event.shiftKey && !event.ctrlKey && (key === "s" || code === "KeyS")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyFullSessionRawText();
        }

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "s" || code === "KeyS")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyFullSessionRawText();
        }

        if (event.altKey && event.shiftKey && !event.ctrlKey && (key === "n" || code === "KeyN")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyPrompt(buildOneNotePrompt, "已複製 OneNote 筆記整理 Prompt");
        }

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "n" || code === "KeyN")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyFullSessionRichTextForOffice("Alt+N");
        }

        if (event.altKey && event.shiftKey && !event.ctrlKey && (key === "w" || code === "KeyW")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await copyVisualSnapshotForOneNote();
        }

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "b" || code === "KeyB")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();

            const panel = document.getElementById(PANEL_ID);

            if (!panel || panel.style.display === "none") {
                await showPanelAtDefaultPosition();
                return;
            }

            await setHidden(panel, true);
        }

        if (event.altKey && !event.shiftKey && !event.ctrlKey && (key === "r" || code === "KeyR")) {
            event.preventDefault();
            event.stopPropagation();
            event.stopImmediatePropagation();
            await showPanelAtDefaultPosition();
        }
    }, true);

    let lastUrl = location.href;

    setInterval(async () => {
        if (lastUrl !== location.href) {
            lastUrl = location.href;
            await ensurePanel();
        }
        await updateStatus();
    }, 3000);

    if (typeof GM_registerMenuCommand === "function") {
        GM_registerMenuCommand("Show / Reset AI Prompt Bridge Panel", async () => {
            await showPanelAtDefaultPosition();
        });
        GM_registerMenuCommand("Test Shortcut / Copy Raw Session Now", async () => {
            await copyFullSessionRawText();
        });
        GM_registerMenuCommand("Copy Full Session Raw Text (Alt+S)", async () => {
            await copyFullSessionRawText();
        });
        GM_registerMenuCommand("Alt+W Copy Single Answer OneNote Readable", async () => {
            await copyRichTextForOffice();
        });
        GM_registerMenuCommand("Alt+Shift+W Copy Single Answer Visual Snapshot", async () => {
            await copyVisualSnapshotForOneNote();
        });
        GM_registerMenuCommand("指定對話網址 → OneNote", chooseSession);
        GM_registerMenuCommand("Alt+N Copy Full Session Rich Text", async () => {
            await copyFullSessionRichTextForOffice("Menu Alt+N");
        });
    }

    onReady(async () => {
        observeLatestFlows();
        showStartupProbe();
        showRequestedSessionExport();
        await ensurePanel();
        setTimeout(ensurePanel, 800);
        setTimeout(ensurePanel, 2000);
    });
})();
