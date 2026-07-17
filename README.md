# prd

一個 [Claude Code](https://claude.com/claude-code) skill，用來產生產品需求文件（PRD）。

## 說明

`SKILL.md` 定義了一個名為 `prd` 的 skill。當使用者要規劃新功能、開始新專案，或要求建立 PRD 時，Claude 會載入此 skill 並依照以下流程執行：

1. 接收使用者的功能描述
2. 提出 3-5 個附選項（A/B/C/D）的釐清問題
3. 根據回答產生結構化的 PRD，內容包含：
   - 簡介／概述
   - 目標
   - 使用者故事（含驗收標準）
   - 功能需求
   - 非目標（範圍外）
   - 設計與技術考量（選填）
   - 成功指標
   - 待釐清問題
4. 將 PRD 儲存至專案根目錄下的 `prd-[feature-name].md`

此 skill **只**負責產生 PRD 文件，**不會**實作或建置任何程式碼。

## 觸發條件

例如："create a prd"、"write prd for..."、"plan this feature"、"requirements for..."、"spec out..."

## 使用方式

將 `SKILL.md` 放入 Claude Code 的 skills 目錄中，即可在對話中被自動或手動觸發使用。
