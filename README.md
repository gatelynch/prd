# prd

一個 [Claude Code](https://claude.com/claude-code) skill，專為**初學者**產生可直接用於 **Lovable / v0 / Bolt** 等 AI 網頁生成工具的產品需求文件（PRD）。

## 說明

`SKILL.md` 定義了一個名為 `prd` 的 skill。當使用者想規劃一個新 App／新功能，或要求建立 PRD 時，Claude 會載入此 skill 並依照以下流程執行：

1. 接收使用者「想做什麼」的描述
2. 提出 3-5 個附選項（A/B/C/D）的釐清問題，讓初學者好回答
3. 產生一份**白話、結構化**的 PRD，內容包含：
   - 這是什麼
   - 想達成的目標
   - 平台與技術（給 AI 工具看）
   - 外觀與風格
   - 功能清單
   - 畫面與流程
   - 先不做的事（範圍控制）
   - 怎麼算成功
   - 還要確認的事
4. 在最後附上**一段可直接複製貼到 AI 工具的濃縮提示（prompt）**
5. 將 PRD 儲存至專案根目錄下的 `prd-[app-name].md`

此 skill **只**負責產生 PRD 文件，**不會**實作或寫任何程式碼。

## 特色（Vibe Coding 導向）

- **預設全新專案**，不假設有既有程式碼
- **全程白話**，避免工程術語（typecheck、migration 等）
- **重視外觀與風格描述**，因為 AI 工具是「看描述生畫面」
- **明確指定平台、資料儲存與建議工具**，避免 AI 亂猜
- **附可直接複製的提示**，初學者貼上就能開始生成

## 觸發條件

例如："create a prd"、"write prd for..."、"幫我規劃"、"我想做一個 App"、"requirements for..."、"spec out..."

## 使用方式

將 `SKILL.md` 放入 Claude Code 的 skills 目錄中，即可在對話中被自動或手動觸發使用。
