# 低語檔案室 (The Whispering Archive)

一個雙語(繁體中文 / English)的敘事型小遊戲,玩家為破損的神話殘稿填補自己的詮釋,AI 再將所有詮釋揉合、扭曲成一則黑暗風格的最終記述。

A bilingual (Traditional Chinese / English) narrative game. The player fills in their own interpretation for fragments of a damaged myth transcript; once a myth's fragments are complete, an AI weaves them into one darkly corrupted final account.

## 玩法 / Gameplay

- 選擇一則神話案卷(目前收錄 邱比特與賽姬、提爾與芬里爾、伊邪那岐與伊邪那美 三則)。
- 針對案卷中的每個「殘稿」欄位,寫下你自己的詮釋——欄位只給標題,不給提示,全憑直覺猜測。
- 補齊該案卷所有殘稿後,系統會自動將全部詮釋送交 AI,一次性生成一份揉合、黑化後的最終記述。
- 每則完成的記述都會被保留在「案卷典藏」中,可隨時回顧或複製。

Pick a myth case file, write your own interpretation for each fragment (titles only — no hints, pure guesswork), and once every fragment in that case is filled, the game sends them all to Claude in one call to generate a single corrupted final account. Completed accounts are kept in a persistent "Case Archive" for review or copying.

## 技術 / Tech

- 單一 HTML 檔案([index.html](index.html)),純前端,無建置流程。
- 透過 Claude Artifacts 的 `sample` 能力呼叫 Claude 生成內容;呼叫發生在瀏覽者自己的 claude.ai 帳號額度下,且每則案卷最多觸發一次。
- 本機瀏覽器預覽(無 `window.claude` 環境)僅能測試介面與狀態邏輯,無法實際生成內容。

A single self-contained `index.html`, no build step. Content generation uses the Claude Artifacts `sample` capability — calls run against the *viewer's own* claude.ai usage, at most once per completed myth. A plain local/file-system preview has no `window.claude` runtime, so it only exercises UI/state logic, not real generation.

## 線上版本 / Live version

這份 repo 的 `index.html` 是對應 Claude Artifact 當前版本的靜態快照,兩者不會自動同步。

This repo's `index.html` is a snapshot of the current Claude Artifact version; the two are not kept in automatic sync.

## 免責聲明 / Disclaimer

本遊戲所有內容均為 AI 生成之虛構創作,僅供娛樂,並非對任何真實宗教、文化或神話的權威詮釋,也不構成任何建議。請勿輸入真實姓名、聯絡方式或其他個人資料。

All generated content is AI-produced fiction for entertainment only. It is not an authoritative account of any real religion, culture, or mythology, and does not constitute advice. Do not enter real names, contact details, or other personal data.
