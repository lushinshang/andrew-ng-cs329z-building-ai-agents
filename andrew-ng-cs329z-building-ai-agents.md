---
title: 先做粗糙版，再看它壞在哪：Andrew Ng 在 Stanford 的一堂 agent 課
subtitle: Stanford CS329Z（Engineering AI Agents）2026 年秋季第 8 週：授課教師 Diyi Yang 與 Andrew Ng 對談，2026-11-09 錄影，1:10:50
date: 2026-11-28
description: Stanford CS329Z 第 8 週，Andrew Ng 與授課教師 Diyi Yang 對談，教學生怎麼做 AI agent：先做粗糙版再收緊、用錯誤分析找方向、不逐行審程式時靠什麼把關，還有他為什麼說照一般用法的聊天機器人不利學習。兩人在幾件事上看法不同，本文把兩邊的理由都寫出來。
language: zh-Hant-TW
sources:
  - type: 影片
    title: "Andrew Ng on Building AI Agents | Stanford CS329Z Fireside Chat with Andrew Ng & Diyi Yang（Stanford Online，2026-11-27 上傳，1:10:50）"
    url: https://www.youtube.com/watch?v=aDHf1r6ZZRA
---

# 先做粗糙版，再看它壞在哪：Andrew Ng 在 Stanford 的一堂 agent 課

![抽象封面圖：散亂的淡色方塊逐漸排整齊，最後被大框圈起，框外一個小人形站著看。](images/hero-zh.svg)
*本文製作的抽象示意圖，不是影片畫面；方塊與人形只是象徵，不代表講者的主張。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿，見〈製作說明〉。

Stanford 2026 年秋季有一門 CS329Z（Engineering AI Agents），教學生怎麼做 AI agent，也就是能自己排步驟、呼叫工具，把一件事做完的 AI 程式。11 月 9 日第 8 週這一堂請來 Andrew Ng，由授課教師 Diyi Yang 上台和他對談（[課程網站](https://cs329z.stanford.edu/)）。前 47 分鐘是兩人談話，後面二十多分鐘開放現場與線上提問。

這堂課談的多半是實作。Ng 長年帶團隊做 AI 系統，他在課上講自己怎麼開工：先拼出粗糙的版本，看它壞在哪，再慢慢補上測試。他也談了兩件很多人遲早會碰到的事：AI 寫的程式要不要逐行看，拿聊天機器人學東西划不划算。Yang 在其中幾件事上不同意他。他有五處說法和公開紀錄有出入，或只講了一半，集中放在後面一節。

引言的英文來自 YouTube 機器字幕，經 AI 聽音校對；中文是 AI 翻譯，兩者都沒有人工逐句校對。直接引言附影片時間戳，可以點開對照原音。全文中譯見[全文譯本](translation-zh.html)，中英對照可用[字幕同步播放器](player.html)。

## 先看重點

| 這堂課的觀念 | 重點 |
|---|---|
| 先粗糙、再收緊 | 新專案先做粗糙版看它壞在哪，接近上線才建固定的考題和測試 |
| 錯誤分析 | 把做錯的例子分類，先修最多的那類；Ng 說到了某個階段之後，強弱團隊差最多的就是這個 |
| 有標準答案的事，和要判斷的事 | AI 在有客觀對錯的任務上進步快，在要靠判斷的任務上慢得多 |
| 聊天機器人與學習 | 照多數人的用法不利學習；他自己也在做為學習設計的產品 |
| 不逐行審程式 | 他靠隔離環境、測試和經驗把關，程式少、風險高就找人審；Yang 認為短期內還要審 |
| 導入很慢 | 技術知識擴散得快，產業真的用起來他估計要十年左右 |

## 講者是誰，為什麼聽他談這件事

Andrew Ng（吳恩達）是 Stanford 兼任教授、Coursera 共同創辦人，也創辦 DeepLearning.AI、管理 AI Fund 等投資與新創公司（[本人網站](https://www.andrewng.org/about)）；課程頁介紹他是 Google Brain 的創始負責人。他說他有很多團隊在做 agentic workflow，也就是讓 AI 分好幾步、自己呼叫工具，把事情做完（[01:06](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=66s)）。

主持人 Diyi Yang 是 Stanford 電腦科學系助理教授，這門課的三位授課教師之一（[個人頁](https://profiles.stanford.edu/198729)）。她除了提問，也會說出自己的立場。

## 先做粗糙版本，看它壞在哪，再一步步收緊

Yang 開場問他對 agent 的看法最近有沒有改變。Ng 說他不確定看法有沒有大變；他看自己的團隊，做得好和做不好的，差別「似乎仍然是能不能回到一套有紀律的錯誤分析與 eval 流程」（[01:23](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=83s)）。錯誤分析，就是把 agent 做錯的例子一筆一筆拿出來看、分類，找出哪一類錯最多，先修那一類；eval（評測）是一套固定的考題，用來量 agent 改了之後有沒有變好。他也加了前提：**專案走到某個階段之後，這是強弱團隊差最多的地方**（[02:18](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=138s)）。幾位資深的 AI 人各自看同一個專案，給的建議常常高度相關，所以他相信這有章法可循。

接著他談一件更不容易學的事：同一個專案，在不同階段做法很不一樣。早期該做快速粗糙的原型；後期要建黃金測試集（一組答案確定、每次都拿來考的標準題）、嚴謹的 eval，以及 CI 迴歸測試（每次改程式都自動重跑，確認舊功能沒壞）。他說，最好的做法是從前一種一路慢慢變成後一種（[03:16](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=196s)）。

他舉了兩種常見的卡法。一種是只會快速粗糙的做法：打開 Codex、Claude Code 這類 coding agent，一直下提示詞。他舉例，這樣常常很快就做到八成準確；之後再調提示詞、加減工具，成績只在好一點、壞一點之間來回，撞到天花板，上不了正式環境（[03:46](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=226s)）。另一種剛好相反。他說他認識一些人，通常是只在大公司待過、也許只懂過度嚴謹流程的人，做不來粗糙的試法。

> 重點：Ng 說，做好這件事最難的事情之一，是兩端都會，還知道怎麼慢慢從一端換到另一端（[04:40](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=280s)）。

![示意圖：左端快速粗糙，右端嚴謹，箭頭表示隨專案階段往右移；下方是只會其中一端的兩種卡住的團隊。](images/fig-two-ends-zh.svg)
*本文依 Ng 在 03:05–04:51 的說法整理的示意圖，不是影片畫面；他沒有給兩種做法切換的時間點，圖上不畫刻度。*

Yang 問，agent 會卡在哪裡，課程該教學生把力氣放在哪。Ng 的答案從 AI 系統的行為難預測講起：傳統軟體大致照規格寫就能預測行為，AI 系統是用大量資料訓練出來的，「你永遠無法事先確切知道它們會做什麼」（[06:16](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=376s)）。所以有時該做的，就是坐下來給 LLM 下提示詞，隨手拼一個粗糙的 harness（包在模型外面、給它工具和規則的那層程式），「然後看它在哪裡失敗」（[06:52](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=412s)）。

他說，自己做一個 coding agent，可能壞在好幾個地方：記憶壓縮、不照指令、工具不夠好、猜不到使用者要什麼、太吃資源，或是 token（模型計費的用量單位）燒得太快。沒做過，很難知道是哪一個。所以與其先花三個月做更好的工具，也許該先給它一組簡單的工具和一個 bash shell（讓它直接下指令的終端機），放在沙箱和護欄裡跑，看什麼有效（[07:45](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=465s)）。沙箱是把程式關在隔離環境、碰不到外面，護欄是限制它能做什麼的規則。他說沙箱和監控都要做好，不然 agent 失控，可能把正式環境的資料刪了。他上個週末就碰過一次：某個公開 API 實際的限流門檻（一段時間內最多能呼叫幾次），遠低於網站上寫的。「所以我發現很多這類事情，你得靠實際去試才會發現」（[08:49](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=529s)）。

## 先自動化人會做的事，比較好除錯

Ng 的建議是先挑人本來就會做的事。**他說自動化人能做的事，比替連人都做不到的事建流程容易得多**，因為錯誤分析的過程「感覺更有系統」（[12:20](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=740s)）。例子很日常：下載發票、把 PDF 轉成 Markdown、讓 LLM 處理標記，再轉到對的地方。人知道每一步怎樣才對，agent 走錯時，就能找出它在哪一步偏離了人會做的。換成要 agent 證明沒人證明過的數學定理，就沒有這種參考可用；他說這也許就是比較難除錯的原因。

### 課堂上的兩種看法：agent 比過去的機器學習更難預料嗎

Yang 在這之前先說了一個感覺：過去的機器學習是很優雅的過程，問題明確，知道怎麼寫成目標，也有一整套解法去逼近（[09:13](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=553s)）；現在做 agent 卻像黑箱，元件一大堆，沒有乾淨的配方。

Ng 很意外她覺得機器學習優雅。他說理論也許優雅，實際做系統卻多半是跑跑看、做錯誤分析、調特徵、找更多資料。他記得十幾二十年前深度學習被批評「這全都是經驗堆出來的一團亂」，然後補一句「而且他們說得沒錯」（[11:22](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=682s)）。

Yang 補充，她說的優雅是方向可以預期，改了目標大致知道往哪走；agent 的行為就難預期得多。Ng 同意「這倒是真的」（[11:59](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=719s)），**也同意這種不確定性比監督式學習大得多**。他接著提出的辦法，就是前面說的先挑人會做的事，也許能管住這種不確定性。

## 可驗證的任務進步快，判斷型任務慢

Yang 問：AI 越來越強，人還有什麼優勢？Ng 說焦慮是真的，剛畢業的人找工作很辛苦；但他也認為，有一大批任務，人做得比 LLM 和 agent 好得多，「而且在很長一段時間內都會是如此」（[15:51](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=951s)）。

他把 AI 的能力形容成鋸齒狀，強弱不均。**他認為可驗證的任務和判斷型任務之間的落差，「比大多數人意識到的更大」**（[16:34](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=994s)）。可驗證的任務有客觀的對錯，像寫程式、證明數學定理，常常能自動打分數。判斷型任務沒有唯一正解，例如系統架構怎麼選、產品功能先做哪個、先賣到哪個國家、現在要不要聘業務副總，只有比較好和比較差的答案。

差別出在訓練方式。可驗證的任務可以蓋一個 RL gym（強化學習的訓練場，讓 AI 在模擬環境裡反覆練習、每次自動評分），讓 AI 試幾百萬次。判斷型任務就得花大錢請專家標資料，評分規則又不太對，模型會鑽空子。他說判斷型任務確實可以進步，只是過程「慢得多、痛苦得多」（[18:54](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1134s)）。

他也說，基準測試大多只測可驗證的任務。另一件事是人性：每當 AI 有突破，從 Watson 到 AlphaGo，人就會過度類推，以為它在別的事上也一樣厲害。他認為現在也有很多人在過度類推，「對判斷型任務的進展過度樂觀」（[20:15](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1215s)）。

![兩欄對照示意圖：可驗證的任務與判斷型任務，各列 Ng 舉的例子和進步快慢的原因。](images/fig-verifiable-judgment-zh.svg)
*本文依 Ng 在 16:17–20:29 舉的例子整理的對照圖，不是影片畫面；欄位排法是本文的。*

判斷也靠脈絡，他舉的例子是一年前客戶聊到某個功能時露出的古怪表情。**他說在自己專精的題目上問 AI，會覺得糟透了，在完全不懂的題目上問，聽起來卻很棒**；在他看來，這顯示 AI 在許多判斷型任務上比大家想的差很多（[67:26](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=4046s)）。

現場一位觀眾問：如果人都去做判斷的工作，不就是給 AI 更多正確答案，讓它更快取代人（[58:07](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3487s)）？Ng 沒有正面回答餵答案那一半。他認為對許多人來說，最大的風險不是被 AI 取代，「因為坦白說，AI 就是沒那麼好用」（[58:47](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3527s)）；真正的風險是人先怕了，自己放棄。他說有個學寫作的高中生覺得 ChatGPT 寫得比她好太多，何必再試，這讓他難過。他認為年輕人該用 AI，也該認清 AI 不擅長哪些判斷型任務，把那些學好。

## 聊天機器人照一般用法不利學習，但可以為學習而設計

Yang 把判斷力接到教育：判斷力要靠學習累積，現在有了 coding agent，作業幾個小時就做完了。她說今年稍早有一項研究追蹤學生，作業成績愈來愈高，考試平均分數卻大幅下降（[21:50](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1310s)）。她沒有指名；有一篇 2026 年的工作論文追蹤中國中學生，結果類似，但無法確認是不是同一篇（[Stanford SCALE 資料庫](https://scale.stanford.edu/ai/repository/generative-ai-learning-penalty-evidence-chinese-secondary-education)）。她問的是，怎麼讓學習保有「有生產力的摩擦」（[22:18](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1338s)）。

Ng 接著說了一句他自己預告「聽起來可能有爭議」的話：「AI 聊天機器人對學習很糟」（[23:00](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1380s)）。這句要和他後面的話一起讀。

他說，把思考外包給聊天機器人，也就是認知外包（cognitive offloading），「代表你學到和記住的東西少很多」（[23:19](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1399s)）。他提到一項 UPenn 的研究，說用聊天機器人的學生，閉卷數學成績低了 17%。他也相信成年的專業人士身上同樣很明顯，一年年累積下去損失會非常大；這是他的推論，那項研究沒有測成年人。

原因在設計。**聊天機器人是設計來幫你把工作做完的，那就拿來做這件事，「但它們從來不是設計來幫你學習的」**（[26:06](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1566s)）。他說理論上能從聊天機器人學，就像理論上能靠滑社群媒體學數學。

> 重點：Ng 說，絕大多數人用聊天機器人的絕大多數方式，都不利學習（[26:50](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1610s)）。

這不代表他反對用 AI 學習。他提到 LearnVector，一個正在用 AI 做新一代學習體驗的團隊，要做的是「設計來幫你學習，而不只是設計來幫你把事情做完」的東西（[27:02](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1622s)）。Coursera 在 2026 年 7 月宣布投資這家公司 1 億美元，並說它由 Ng 創辦並領導（[Coursera 公告](https://blog.coursera.org/coursera-invests-in-learnvector-to-build-the-future-of-ai-native-learning/)）。

最後一位提問的是家長，問的是教育。Ng 說女兒嫌一般的打字 App 無聊，但很喜歡貓，他就做了一個打字遊戲 [Typimals](https://typimals.com/)，練習可以解鎖貓咪服裝。他也認為年輕人未來大概不會有碰不到 AI 的時候，想讓他們不用 AI，「似乎是錯誤的方向」（[69:52](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=4192s)）。他說有些州通過了類似暫停使用 AI 的禁令，他覺得那是很粗糙的手段，不過確實在處理一個真問題：聊天機器人對學習很糟，需要想出更好的東西。

### 課堂上的兩種看法：有動機就夠嗎

Yang 說她有一個「大膽的看法」（[54:42](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3282s)）：今天只要有足夠的動力，學生或上班族都能用 AI 把自己帶到很高的專業程度。以前要修一整串課，現在可以坐下來問聊天機器人，請它換個說法解釋、做視覺化或動畫。她還說今年有幾個高中生用 AI 做出新演算法。

Ng 沒那麼樂觀。他說從有網際網路，甚至從有書以來，有動力的人本來就能自己讀教科書、做實驗去學；AI 讓這件事「又容易了一步」（[56:49](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3409s)），但**他覺得就算對有動力的人，仍然很困難**（[56:55](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3415s)）。他同意申請 Stanford 的高中生作品很驚人；他說也許問題在光有動力夠不夠，感覺還能多做些什麼來幫大家（[57:39](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3459s)）。

## 不逐行審程式時，靠什麼把關

Yang 問了她自己說很有爭議的問題：還該寫程式、審程式嗎（[28:43](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1723s)）？Ng 答「其實我幾乎已經不再手寫程式了，而且我不懷念」（[28:56](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1736s)）。肉眼審程式他早就放棄了：AI 系統產生的程式碼太多，就算只審極小一部分，他都會變成很大的瓶頸（[29:41](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1781s)）。Yang 追問，那怎麼知道它是對的、沒有留後門？

他說他靠的是別的機制：嚴格的測試，有時加上統計上的保證，還有用程式碼強制執行的護欄和沙箱（[30:25](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1825s)）。他週五晚上做 coding agent 實驗時，只給 agent 能在某個工作目錄裡運作的工具，碰不到目錄以外的檔案。就算他對 LLM 不做怪事「沒什麼信心」，也知道**它做不了壞事，因為限制寫死在程式裡**（[31:31](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1891s)）。

他能接受不逐行審，還有一個理由：**人寫的程式也會錯**。他反問，讓一位工程師寫一堆程式，你真能確定那些程式是對的嗎？他的團隊再怎麼盡力，還是推出過有 bug、上線就掛的東西；出了事就修，靠 CI/CD（自動測試、自動部署的流程）和修復機制，再加上很多防護來平衡（[32:28](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1948s)）。他說也許因為推出過不少有 bug 的軟體，他用 coding agent 比一般人自在。

還有經驗。這段是 Yang 宣布最後一題之後，他打岔補充的：他被 coding agent 燒過好幾次，幸好是在安全的環境裡，更多問題在上線前就抓到了（[39:34](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2374s)）。看多了 agent 搞砸的方式，他說也許幫他們校準了最常見的失敗類型。例如叫一個 subagent（另開一個 AI 分頭處理的子任務）做資安審查，他大概知道能信到什麼程度，「雖然不是完全信任，但還是很有幫助」（[40:22](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2422s)）。

![分層示意圖：由內到外是沙箱與工具權限、測試與 CI/CD 修復、經驗；另有例外：程式少、風險高，找人審。](images/fig-review-layers-zh.svg)
*本文依 Ng 在 30:25–41:32 的說法整理的示意圖，不是影片畫面；分層與順序是本文的畫法，Ng 沒有照層級講。「CI/CD 與修復機制」出自他談人寫的程式也會錯的那段，他沒有明說也用在 AI 寫的程式上；人也會錯本身是理由，不是防護，沒有畫成一層。Yang 的看法見正文。*

這不表示他主張什麼都不用審。他說，一枚由 AI 寫程式、沒人審過的太空火箭，他想他不會要；程式不多、風險又夠高時，不必教條式地說人不該看程式碼，「當然，去審查」（[41:06](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2466s)）。

### 課堂上的兩種看法：要不要人審程式

Yang 說她對 coding agent 的感受「絕對是相反的」（[32:57](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1977s)）。她認為這也許只是時間問題，總有一天會對 coding agent 的正確性有可靠的保證，但短期內還是要審（[33:12](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1992s)）。她擔心，公司裡一個人用 coding agent 寫、另一個人用 coding agent 審，全部推進正式程式碼庫，超過某個門檻，整個程式碼庫可能會崩潰（[33:46](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2026s)）。她說和人合作時，你大概知道對方多厲害、風險多高；coding agent 卻很難預料會出什麼錯。

Yang 也記得課程前面分享過一個例子：有人讓 coding agent 做註冊網站，模型竟告訴一位使用者，他的密碼和另一位使用者一樣。她說，如果將來有形式化方法（用數學證明程式正確的方法）之類的保證，告訴她 99.8% 的情況下可以信任某類 AI 寫的程式，她就會比較放心跳過審查（[35:28](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2128s)）；99.8% 是她假設的門檻。

Ng 沒有給對應的數字。他先認了：coding agent 在他的正式專案上搞砸過很多次，資料被永久刪除過，為了測試加的後門也留在一個重要的正式網站上，成了安全缺口（[35:40](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2140s)）。人類工程師和他自己也犯過很多錯。接著是一句自嘲：他不確定自己審別人的程式，會比 coding agent 好多少，「也許我只是不太會審查程式碼」（[36:58](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2218s)）。

**Ng 自己舉的例外是程式不多、風險又高的情況；Yang 沒有針對這點表態，她的立場是短期內仍要審**。

課堂後段一位觀眾問，寫程式完全不用人介入會不會成為主流（[62:05](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3725s)）。Ng 說他認為未來幾乎沒有人會手寫程式，也許仍有少數人該手寫；人審程式的比例會下降，「而且我認為這是好事」（[62:26](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3746s)）。但他也說，今天人類專家大概能寫出比 LLM 好的程式，並自承這樣講「兩邊都不靠」（[63:17](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3797s)）。

### 程式寫短一點，token 用少一點

Yang 從研究角度補充：人類專家為某類問題寫的修補程式（patch）很短，coding agent 做同樣的事，程式碼會長上好多倍（[41:37](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2497s)）。她是論文〈Humans are Missing from AI Coding Agent Research〉的共同作者之一（[arXiv 2608.12355](https://arxiv.org/abs/2608.12355)）；「好多倍」是她在課堂上的說法，本文沒有核對倍數。她想問的是，能不能讓 coding agent 用人容易監督、審查的方式寫程式，並把這當成最佳化的目標（[42:20](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2540s)）。

Ng 說他「同意你三分之二」（[42:27](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2547s)）。**他也覺得 coding agent 不知為何就是會寫得很長，短而好解釋的程式不只方便人審，也方便 AI agent 審**。Yang 補一句，也能省很多 token。Ng 接著說了一件他認為「很遺憾的事實」（[43:00](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2580s)）：不少 AI 公司有誘因讓大家用更多 token。他說「我想是 Satya 說過」，要用和模型供應商不同的 harness（[43:12](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2592s)）；有時用某些 coding harness，token 消耗感覺比實際需要的高。

## 懂基礎的人，才知道有哪些取捨

Ng 說，不理解就 vibe coding（只對 AI 下指令寫程式、自己不看也不懂程式碼）的人，比起懂權衡取捨、會設計系統架構的軟體工程師，會遇到更多安全缺口、荒謬的架構和資安問題（[37:31](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2251s)）。在他的團隊裡，大家說 vibe coding，後面幾乎總會接上「理解」這個詞，也就是要懂了再這樣寫（[37:44](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2264s)）。他覺得做快速粗糙的原型時還可以，在沙箱裡也許沒關係。

他說，原因在於軟體工程很大一部分是取捨：安全、延遲、可維護性、成本。**不懂基礎的人往往連有哪些取捨要做都不知道**，下提示詞時，LLM 就會隨便挑一個設計點，常常不適合你的應用。懂基礎的人知道能做哪些取捨，會去提示、檢查並驗證那些架構決策（[39:24](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2364s)）。

## 知識擴散得快，導入很慢

一位助教代念了線上提問：AI 原生的工作方式（從一開始就把 AI 當成日常工具來安排工作）會怎麼擴散到一般勞動力？早期採用者和其他人會不會出現長期落差（[49:59](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2999s)）？

Ng 說知識落差確實存在，但技術幾乎總是這樣，落差會隨時間縮小；他認為知識落差大概被炒作得超出現實了（[50:24](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3024s)）。他舉 Anthropic 的模型 Mythos 為例。大家都看過圍繞它的炒作，他說後來很多人都能用到，Anthropic 也發表文章，說 GLM 這款模型的資安能力雖然沒那麼好，也有 Mythos 相當可觀的一部分（[50:44](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3044s)）。那篇文章寫的是，410 次嘗試中，GLM-5.3 有 50 次從頭到尾寫出可用的攻擊程式，Mythos Preview 是 56 次，和他的描述相近（[Anthropic 文章](https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities)）。他的評價是，等其他人都看到了，會覺得是不錯的技術，但沒有被說得那麼了不起。

第二個例子是提示工程師。三年前大家以為會出現這種職業，年薪幾十萬美元，他說那是個「愚蠢的想法」（[52:25](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3145s)）；2023 年確實有 Anthropic 的提示工程師職缺開出 175,000 到 335,000 美元的年薪（[Fortune](https://fortune.com/2023/03/09/new-ai-jobs-chatgpt-like-assistants/)）。他說提示技巧很快就擴散開來，LLM 也被訓練成不再需要晦澀的咒語。

**他認為更大的落差在實際落地的 know-how**：怎麼用 AI 改善銀行、醫療體系的運作，怎麼走進工廠降低成本、提高可靠度，「那才是我認為需要 10 年的地方」（[53:24](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3204s)）。他親自參與過幫一些團隊重組、變得更 AI 原生，「這真的很難」（[53:57](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3237s)）。

> 重點：Ng 說，一群 AI 原生的個人，不等於一個 AI 原生的團隊，關鍵還在團隊怎麼一起工作（[54:16](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3256s)）。

Yang 則認為，讓員工在工作裡學會用 AI、跟團隊協調，感覺會比大家都去上訓練營更自然（[56:13](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3373s)）。一位觀眾問，給非 CS 領域的年輕科學家什麼建議，Ng 先說「天啊，我不知道」（[60:10](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3610s)），再說每個學門都有自己用 AI 的最佳做法，值得摸清楚，搭配自己的判斷。

![示意圖：技術知識的落差很快縮小，實際導入的落差下降慢很多；曲線是示意，不是資料。](images/fig-knowledge-adoption-zh.svg)
*本文依 Ng 在 50:17–54:24 的說法畫的示意圖，不是影片畫面；曲線形狀不是量測結果，他估計的十年也沒有畫在圖上。*

## 另外兩個提問：學術界的資源、開放權重模型

Yang 問到學術界資源不夠的處境。她說有些後果嚴重的風險，要讓一群 agent 長時間一起運作才看得到，OpenAI 與 Hugging Face 之間的事件就是例子（[44:12](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2652s)；這起事件可參考[本專案的導讀](https://lushinshang.github.io/OpenAI_HuggingFace_Incident/)）。

Ng 說他看過別校教授問博士生能不能自己出錢買 GPU。不過學術界從來沒覺得資源夠過，還是做出很多成果，這是他樂觀的理由。但他說美國和其他許多國家削減研究經費，「看起來相當嚴峻」（[46:47](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2807s)），他擔心學術研究體制傷到難以復原。美國國會研究處算過，總統的 2026 會計年度預算案提列的聯邦研發經費比 2025 會計年度估計數少約 6%（[CRS 報告](https://www.everycrsreport.com/files/2026-04-17_R48694_8e605289d9a019ab5ec895a2df98f1b2afd93f1f.html)）；這是整體聯邦研發的預算要求，不是最終撥款，也只涵蓋美國。

一位觀眾問開源和開放權重模型（公開模型參數，任何人都能下載回去自己跑）撐不撐得下去（[47:37](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2857s)）。**Ng 說他有信心會活下來，最大的風險是扼殺性的法規被通過**。他認為 AI 安全被拿來當作對付開放權重模型的武器，跟真正的安全沒什麼關係（[48:11](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2891s)），跟監管俘虜（監管規則被既有的大公司左右，拿來擋掉競爭者）比較有關，也呼籲更多人出來對抗。任務有難有易，他認為封閉和開放的模型都有空間。

## 講者說法與公開紀錄的落差

下面五處，Ng 的說法和查得到的公開紀錄有出入，或只講了一半。前兩項和「聊天機器人不利學習」那段有關。

1. Ng 說一項 UPenn 的研究顯示，用聊天機器人的學生期末或閉卷數學成績低 17%（[23:37](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1417s)）；這篇 2025 年刊在 PNAS 的研究是在土耳其一所高中的數學課做的，低 17% 的是練習時用一般 ChatGPT 介面的那一組，考的是之後不能用 AI 的課堂測驗（[Bastani 等人，PNAS 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/)）。
2. 同一篇研究還有一組有護欄的家教版 AI，Ng 沒有提到：這組的考試成績和沒用過 AI 的對照組沒有明顯差異，也沒有學得比對照組好（[同一篇研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/)）；所以只能說這種設計沒有讓成績變差，不能說它證明有效；「聊天機器人對學習很糟」也要加上照一般方式用的條件。
3. Ng 說後來很多人都能用到 Mythos（[50:44](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3044s)）；Anthropic 官方頁寫，2026-11-09 推出的 Mythos 5.2 只提供給通過審核的組織，公開提供的是 Fable 5.2，兩者是同一個底層模型，Fable 另加了安全防護（[Anthropic Mythos 頁面](https://www.anthropic.com/claude/mythos)）。他引的文章比的是較早的 Mythos Preview，本文沒有核實 Preview 後來開放到什麼程度。
4. Ng 說「我想是 Satya 說過」，要用和模型供應商不同的 harness（[43:12](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2592s)）；Nadella 在 Microsoft 2026 會計年度第四季財報會議的原話是 harness 要和模型分開、任何模型隨時都可以換，沒有說要用不同供應商的 harness（[Microsoft 財報會議逐字稿](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx)）。
5. Ng 說有些州通過了針對 AI 的暫停令（[69:58](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=4198s)）；本文查到的是紐約市 2026 年 9 月宣布的校園生成式 AI 暫停令，未查到州層級已通過的校園 AI 禁令（[紐約市政府公告](https://www.nyc.gov/mayors-office/news/2026/09/mayor-mamdani-and-chancellor-samuels-put-students-first-with-nat)）。

## 讀這場談話要記得的限制

- Ng 和他談的事有利害關係。他是 DeepLearning.AI 創辦人、AI Fund 與 AI Aspire 的管理合夥人、LandingAI 執行董事長、Coursera 董事長暨共同創辦人（[本人網站](https://www.andrewng.org/about)），也是 LearnVector 的創辦人。**他批評聊天機器人不利學習，同時正在做為學習設計的替代產品**；Typimals 網站沒有署名，和他的關係只有他在片中的說法。
- 他支持開放權重、反對扼殺性法規，是他先前就公開寫過的立場（[The Batch，2024](https://www.deeplearning.ai/the-batch/californias-proposed-ai-safety-law-puts-developers-at-risk-california-sb-1047-is-intended-to-make-ai-safer-but-its-unclear-requirements-put-developers-innovation-and-open-source-in-jeop)）。AI 安全被當武器、監管俘虜這些話，是他的論斷，不是查證過的事實。
- 這是課堂上的談話，聽眾是修課的學生，很多說法是經驗和判斷，沒有附研究數據。他引的 17% 那篇研究，作者自己寫明只做了一所學校、一個科目（[PNAS 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/)）。
- 只有他自己的說法：他團隊出過的事故（資料被永久刪除、測試用的後門留在正式網站）、不逐行審程式的實際做法、限流的例子、為女兒做打字遊戲的事。
- Yang 提到的例子，例如註冊網站洩漏密碼、高中生的成果，她沒有指名出處，本文無法確認。
- 英文是 YouTube 機器字幕，只經一路 AI 聽音校對，沒有第二路複核，也沒有人工逐句校對；說話者是 AI 依文字線索推斷的，提問時段換人的地方可能有誤。資料截至 2026-11-28。

## 留給讀者想的題目

- 你的團隊說得出 agent 最常錯在哪一類嗎？Ng 說專案到了某個階段之後，這是強弱團隊差最多的地方。
- AI 寫的程式多到看不完時，哪些部分一定要人看，哪些可以交給測試和隔離環境？Yang 在課堂上問的是還該不該審程式、審到什麼時候（[28:47](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1727s)），她和 Ng 立場不同，你會站在哪裡？
- 用 AI 學東西時，怎麼知道自己真的學會了，而不只是看懂了答案？這和 Yang 提的「有生產力的摩擦」（[22:18](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1338s)）有關。
- 有動力的人靠 AI 自學，缺的會是什麼？Ng 在課堂上提過這個疑問，Yang 和他在這點上看法不同（[57:39](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3459s)）。

## 可以馬上做的事

附時間戳的是 Ng 在片中說的做法；寫明「本文建議」或「本文補一點」的，是本文的延伸。

### 做 agent 的工程師與團隊

1. 新的 agent 先做一個粗糙的版本，給一組簡單的工具和一個 bash shell，放在沙箱裡跑，看它壞在哪，再決定力氣花在哪裡（[07:45](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=465s)）。
2. 把 agent 的工具權限限制在一個工作目錄裡，就算它亂來，也碰不到其他檔案（[31:06](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=1866s)）。
3. 本文建議：從第一天就把 agent 做錯的例子存起來、分類；專案接近上線時，再整理成一組固定的測試題，每次修改都重跑一遍。
4. 程式不多、出事影響大的部分，照 Ng 說的找人審（[40:58](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=2458s)）；本文建議其餘的先寫明靠測試還是靠權限把關。

### 用 AI 學東西或帶學生的人

1. 本文建議：想真正學會一件事時，先自己想、自己做，再拿 AI 對答案或追問，不要一開始就讓它替你做完。
2. 本文建議：帶學生的人，可以找會引導、不直接給答案的學習工具，並觀察學生在不能用 AI 的時候會不會做。這一條不是 Ng 說的，他自己也在做這類產品。
3. 認清哪些是 AI 不擅長的判斷型任務，努力把那些學好，這是 Ng 對年輕人的期望（[60:00](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3600s)）。本文補一點：遇到這類題目，把 AI 的答案當參考，最後的決定自己下。

### 主管與一般工作者

1. 交出 AI 產出的文字之前，別只看自己覺得好不好，先想對細節更敏感的人看了會怎麼想（[66:42](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=4002s)）。本文補一點：讀起來思路不清楚，就自己重寫。
2. Ng 說，在自己不熟的領域，AI 的答案聽起來特別好（[67:26](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=4046s)）。本文補一點：越是這種時候，越要找懂的人確認。
3. 導入 AI 時，除了送員工去上課，也要讓團隊一起調整工作方式；Ng 說一群 AI 原生的個人，不等於一個 AI 原生的團隊（[54:16](https://www.youtube.com/watch?v=aDHf1r6ZZRA&t=3256s)）。

## 製作說明：這篇導讀由 AI 模型完成

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。整體流程由負責統籌的模型 Claude Fable 5.2 安排，各步驟的分工如下：

- 聽音校對：英文字幕是 YouTube 機器字幕。只有 agy 一路聽音（Gemini 4 Hydrogen 聽完全片），由負責統籌的 Claude Fable 5.2 依上下文與官方拼法逐筆裁決，沒有第二個模型複核。
- 翻譯：逐句中文由 agy 的 Gemini 3.8 Flash 翻譯，五位 Claude Sonnet 5.5 逐章修詞，Claude Opus 5.5 讀完全部 698 句統一審查。
- 說話者：每句是誰說的，由 Claude Sonnet 5.5 依字幕換人記號、AI 聽音紀錄與上下文標註，沒有直接聽音訊。
- 查證：兩位 Claude Sonnet 5.5、agy 的 Gemini 3.8 Flash 與 codex 四路各自獨立查證，再由負責統籌的 Claude Fable 5.2 回到一手來源核對。重要說法須有官方或一手來源；只有單方或只有講者說法的內容降級標示。
- 帳本整併：Claude Sonnet 5.5 把四路查證整併成一份證據帳本，並提醒兩處需要修正的裁決，已照改。
- 分析角度備忘：Claude Sonnet 5.5 整理分析角度、讀者容易誤解的地方與歸屬陷阱，供撰稿參考（原定由 Opus 級模型做，實際用 Sonnet）。
- 撰稿：Claude Opus 5.5。
- 初稿由兩位 Claude Sonnet 5.5 分別審事實歸屬與編輯可讀性，Claude Opus 5.5 依審稿意見修稿；之後由一位 Claude Sonnet 5.5 做終審，再由一位 Claude Opus 5.5 依總編輯準則潤稿並標示重點。
- 圖片是 Claude Sonnet 5.5 以程式產生的 SVG 示意圖，都是本文對講者說法的整理，不是影片畫面。

完整中文譯本見[全文譯本](translation-zh.html)，中英對照可用[字幕同步播放器](player.html)。

## 來源清單

- Andrew Ng on Building AI Agents | Stanford CS329Z Fireside Chat with Andrew Ng & Diyi Yang，Stanford Online，2026-11-27 上傳（2026-11-09 錄於課堂），第一手：[https://www.youtube.com/watch?v=aDHf1r6ZZRA](https://www.youtube.com/watch?v=aDHf1r6ZZRA)
- CS 329Z: Engineering AI Agents，Stanford，2026 年秋季課程網站（含課表與講者介紹），官方：[https://cs329z.stanford.edu/](https://cs329z.stanford.edu/)
- Diyi Yang 個人頁，Stanford Profiles，頁面未標日期，官方：[https://profiles.stanford.edu/198729](https://profiles.stanford.edu/198729)
- About，Andrew Ng 個人網站，頁面未標日期，本人：[https://www.andrewng.org/about](https://www.andrewng.org/about)
- Humans are Missing from AI Coding Agent Research，arXiv 2608.12355，2026-07-04，預印本：[https://arxiv.org/abs/2608.12355](https://arxiv.org/abs/2608.12355)
- Generative AI without guardrails can harm learning: Evidence from high school mathematics，Bastani 等人，PNAS 122 卷 26 期，2025-06-25，DOI 10.1073/pnas.2422633122，期刊論文（PMC 全文頁）：[https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/)
- Generative AI Learning Penalty: Evidence from Chinese Secondary Education，Strömberg、Lei、Wu，2026，工作論文（Stanford SCALE 資料庫頁）：[https://scale.stanford.edu/ai/repository/generative-ai-learning-penalty-evidence-chinese-secondary-education](https://scale.stanford.edu/ai/repository/generative-ai-learning-penalty-evidence-chinese-secondary-education)
- Coursera invests in LearnVector to build the future of AI-native learning，Coursera，2026-07-28，官方：[https://blog.coursera.org/coursera-invests-in-learnvector-to-build-the-future-of-ai-native-learning/](https://blog.coursera.org/coursera-invests-in-learnvector-to-build-the-future-of-ai-native-learning/)
- Typimals — Typing Adventure，頁面未署名、未標日期：[https://typimals.com/](https://typimals.com/)
- GLM-5.3 and the spread of advanced cyber capabilities，Anthropic Frontier Red Team，2026-09-29，官方：[https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities](https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities)
- Claude Mythos，Anthropic，2026-11-09 更新，官方：[https://www.anthropic.com/claude/mythos](https://www.anthropic.com/claude/mythos)
- Microsoft FY26 Q4 Earnings Conference Call Transcript，Microsoft，2026-07-29，官方：[https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx)
- New AI jobs（Anthropic prompt engineer & librarian 職缺），Fortune，2023-03-09，媒體：[https://fortune.com/2023/03/09/new-ai-jobs-chatgpt-like-assistants/](https://fortune.com/2023/03/09/new-ai-jobs-chatgpt-like-assistants/)
- Nation's Broadest Generative AI Moratorium in Schools，紐約市長辦公室，2026-09-02，官方：[https://www.nyc.gov/mayors-office/news/2026/09/mayor-mamdani-and-chancellor-samuels-put-students-first-with-nat](https://www.nyc.gov/mayors-office/news/2026/09/mayor-mamdani-and-chancellor-samuels-put-students-first-with-nat)
- Federal Research and Development (R&D) Funding: FY2026（R48694），美國國會研究處，2026-04-17 更新，官方：[https://www.everycrsreport.com/files/2026-04-17_R48694_8e605289d9a019ab5ec895a2df98f1b2afd93f1f.html](https://www.everycrsreport.com/files/2026-04-17_R48694_8e605289d9a019ab5ec895a2df98f1b2afd93f1f.html)
- California's Proposed AI Safety Law Puts Developers at Risk，The Batch（DeepLearning.AI），2024-07-10，本人刊物：[https://www.deeplearning.ai/the-batch/californias-proposed-ai-safety-law-puts-developers-at-risk-california-sb-1047-is-intended-to-make-ai-safer-but-its-unclear-requirements-put-developers-innovation-and-open-source-in-jeop](https://www.deeplearning.ai/the-batch/californias-proposed-ai-safety-law-puts-developers-at-risk-california-sb-1047-is-intended-to-make-ai-safer-but-its-unclear-requirements-put-developers-innovation-and-open-source-in-jeop)
- 延伸閱讀：OpenAI × Hugging Face 事件深度導讀，本專案：[https://lushinshang.github.io/OpenAI_HuggingFace_Incident/](https://lushinshang.github.io/OpenAI_HuggingFace_Incident/)
- 延伸閱讀：Andrew Ng 談 AI 與工作、學習（NDTV 訪談）導讀，本專案：[https://lushinshang.github.io/andrew-ng-ndtv-ai-jobs-learning/](https://lushinshang.github.io/andrew-ng-ndtv-ai-jobs-learning/)
- 延伸閱讀：CS146S 常駐 agent 講座導讀，本專案：[https://lushinshang.github.io/cs146s-always-on-agents/](https://lushinshang.github.io/cs146s-always-on-agents/)
