# 先做粗糙版，再看它壞在哪：Andrew Ng 在 Stanford 的一堂 agent 課

Stanford Online 影片〈Andrew Ng on Building AI Agents | Stanford CS329Z Fireside Chat with Andrew Ng & Diyi Yang〉（2026-11-09 錄於 CS329Z 課堂，2026-11-27 上傳，1:10:50）的課程導讀。Stanford CS329Z（Engineering AI Agents）第 8 週，授課教師 Diyi Yang 與來賓 Andrew Ng 對談，後段有課堂提問。導讀以這堂課教的觀念與做法為單位整理，寫清楚哪些話是 Ng 說的、哪些是 Yang 或觀眾說的，兩人意見不同的地方兩邊都寫，再集中列出講者說法與公開紀錄的五處出入。

## 200字介紹

Stanford 一門教 AI agent 的課，第 8 週請來 Andrew Ng。他談怎麼做 agent：先拼出粗糙的版本，看它壞在哪，再換成嚴謹的測試；強的團隊靠的是有紀律的錯誤分析。他認為 AI 在有客觀答案的任務進步快，在靠判斷的任務慢得多；他說照一般用法的聊天機器人對學習很糟，因為它不是為學習設計的；他幾乎不再手寫程式，也不逐行審查，靠沙箱與測試把關。主持的 Diyi Yang 在要不要人審程式等幾件事上不同意他。本導讀附中英雙語字幕播放器與全文譯本，並對照公開紀錄列出五處出入。

## 製作聲明

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。分工（以主文〈製作說明〉為準）：

- 統籌：Claude Fable 5.2。
- 全片聽音校對：agy 的 Gemini 4 Hydrogen 聽完全片；統籌模型逐筆比對聽寫與 YouTube 機器字幕的差異，只在專名對得上官方拼法、或字幕明顯不通而聽寫說得通時才修改，共改動 81 個字幕區塊。只有一路 AI 聽音，沒有第二個模型複核。
- 逐句翻譯：agy 的 Gemini 3.8 Flash，五位 Claude Sonnet 5.5 逐章修詞，Claude Opus 5.5 統一審查（698 句）。
- 說話者標註：Claude Sonnet 5.5 依字幕換人記號、AI 聽音紀錄與上下文逐句標註，沒有直接聽音訊。
- 查證：兩位 Claude Sonnet 5.5、agy 的 Gemini 3.8 Flash、codex 四路各自獨立查證，Claude Sonnet 5.5 整併成帳本，統籌模型親自開啟一手頁面核對。
- 分析透鏡（`ai-mentor-agents`，只借 AI agent 的分析角度）：Claude Sonnet 5.5。撰稿：Claude Opus 5.5。
- 審稿：兩位 Claude Sonnet 5.5 分別審事實歸屬與編輯可讀性；Claude Opus 5.5 修稿；一位 Claude Sonnet 5.5 終審；再由一位 Claude Opus 5.5 依總編輯準則潤稿並標示重點。
- 圖：五張示意圖由 Claude Sonnet 5.5 以程式產生 SVG，都是本文對講者說法的整理，不是影片畫面。
- 版面：沿用先前導讀經版面審查後的樣式與互動，依本篇調整。

英文字幕是 YouTube 機器字幕，經 AI 依音訊校對，未經人工逐句校對，仍可能有誤；AI 聽音不等於人工對照原音。引言的中文是 AI 翻譯，不是講者原話。

## 檔案

| 檔案 | 說明 |
|---|---|
| `andrew-ng-cs329z-building-ai-agents.md` | 正式導讀 Markdown |
| `index.html` | 導讀網頁（可直接用瀏覽器開啟；圖片在 `images/`；不依賴外部函式庫） |
| `player.html` | 中英雙語字幕同步播放器（YouTube 嵌入，698 句，原影片的 14 個章節） |
| `translation-zh.html` | 全文繁中譯本（非官方，依 YouTube 機器字幕並經 AI 聽音校對，AI 翻譯） |
| `images/` | 封面（`hero-zh.svg`、`og-hero.jpg`）、流程的兩端、可驗證與判斷型任務、不逐行審查時的把關、知識落差與導入落差（皆 SVG）；每張都有手機版 |
| `share_post.md` | 純文字分享文（200 字內短版與長版） |

## 原始來源

- 影片：Andrew Ng on Building AI Agents | Stanford CS329Z Fireside Chat with Andrew Ng & Diyi Yang，Stanford Online，https://www.youtube.com/watch?v=aDHf1r6ZZRA
- 課程：CS 329Z: Engineering AI Agents（Stanford，2026 年秋季），https://cs329z.stanford.edu/
- 逐字稿：YouTube 自動字幕（en-orig），原檔不另外公開；播放器與譯文頁顯示的是校對後的逐句定稿。

## 重要來源

- Bastani 等人〈Generative AI without guardrails can harm learning: Evidence from high school mathematics〉，PNAS 2025
- Coursera 2026-07-28 投資 LearnVector 的公告
- Anthropic〈GLM-5.3 and the spread of advanced cyber capabilities〉與 Claude Mythos 官方頁
- Microsoft 2026 會計年度第四季財報會議逐字稿
- 紐約市 2026-09-02 學校生成式 AI 暫停令公告
- Stanford CS329Z 課程官網、Andrew Ng 個人網站
- 完整清單見導讀文末〈來源清單〉

## 相關導讀

- Andrew Ng 談 AI 與工作、學習（NDTV 訪談）：https://lushinshang.github.io/andrew-ng-ndtv-ai-jobs-learning/
- Stanford CS146S 常駐 agent 講座：https://lushinshang.github.io/cs146s-always-on-agents/
- OpenAI × Hugging Face 事件：https://lushinshang.github.io/OpenAI_HuggingFace_Incident/

## 狀態

已發布（2026-11-28）。

- 導讀：https://lushinshang.github.io/andrew-ng-cs329z-building-ai-agents/
- 播放器：https://lushinshang.github.io/andrew-ng-cs329z-building-ai-agents/player.html
- 全文譯本：https://lushinshang.github.io/andrew-ng-cs329z-building-ai-agents/translation-zh.html
- repo：https://github.com/lushinshang/andrew-ng-cs329z-building-ai-agents
