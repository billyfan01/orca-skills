---
name: orca-poteto
description: 用 Orca 開一個新的工作區（獨立 worktree），在裡面啟動 Claude 並用 /poteto-mode 執行使用者指定的任務，然後把工作交出去，不等它做完。使用者說「開 orca 工作室/工作區做 X」「用 orca + poteto 做 X」「丟到新的 worktree 用 poteto mode 實作 X」「/orca-poteto X」，或想把一件實作工作交給另一個 poteto-mode agent 在隔離的 checkout 裡跑時，一定要用這個 skill。只是要操作既有的 Orca 終端機、讀別的 agent 的輸出、或要監督多個 worker 回報結果時，不要用這個 skill（那是 orca-cli／orchestration 的事）。
---

# Orca 工作區 + poteto-mode

目的：把使用者指定的任務交給一個新的 Claude agent。它在 Orca 新開的 worktree 裡工作，第一則訊息就是 `/poteto-mode <任務>`。你負責開工作區、送出任務、回報位置，然後停手。

這是一次完整的交接（handoff）：對方接手後由它負責到底，你不等它完成、不追蹤進度。

## 步驟

### 1. 確認任務

任務就是使用者在觸發這個 skill 時給的那段話，原文保留，包括 issue 編號、檔案路徑、需求描述。poteto-mode 自己會釐清細節，所以這裡不要改寫或擴充任務，只在完全沒有任務內容時問使用者要做什麼。

如果使用者在當前對話裡已經討論過背景（例如剛定好的設計、相關檔案），把那些背景濃縮成幾句接在任務後面。新 agent 看不到這段對話，你不寫它就不知道。

### 2. 取工作區名稱

從任務取一個 2–4 個英文單字的 kebab-case 名稱，說明做什麼，例如 `delivery-fee-estimate`、`merchant-logo`、`issue-91`。Orca 會自己加上 repo 名稱前綴。

### 3. 建工作區並啟動 agent

在使用者目前所在的專案目錄執行（不加 `--repo`／`--project`，Orca 會從目錄推斷專案）：

```bash
MSYS_NO_PATHCONV=1 orca worktree create --name <名稱> --no-parent --agent claude --prompt '/poteto-mode <任務>' --json
```

- `--no-parent`：新工作區是獨立的頂層工作，從 repo 的預設 base 分支開出來。使用者明確說「從目前分支開」或「接在這個工作區下面」時，才改用 `--parent-worktree active`（並視情況加 `--base-branch`）。
- `--agent claude`：poteto-mode 是 Claude Code 的 skill，其他 agent 跑不了。
- 使用者指定模型或推理強度時，加 `--model` 與 `--effort`。
- 使用者說要在 Orca 畫面上看到它，加 `--activate`。
- 任務是 GitHub issue 時，加 `--issue <編號>`，讓 Orca 把 issue 連到工作區。

**Git Bash 會改寫 `/poteto-mode`**：Git Bash 會把開頭是 `/` 的參數當成 Unix 路徑，換成 `C:/Program Files/Git/poteto-mode`，新 agent 收到的就不是指令，poteto-mode 不會啟動。所以在 Git Bash 執行時，指令前面一定要加 `MSYS_NO_PATHCONV=1`（這份文件裡的指令都已經加了）。用 PowerShell 執行不會被改寫，不用加。

**引號**：`--prompt` 的內容用單引號包住，任務裡的單引號換成 `'\''`。任務很長或有多行時，先把整段 prompt 存成變數再傳，不要用 heredoc（Orca 文件說 heredoc 可能讓 shell 卡住）。

### 4. 檢查結果

從 JSON 輸出讀這幾個欄位：

| 欄位 | 要看什麼 |
| --- | --- |
| `result` 底下工作區的 `id` 與 `path` | 工作區 id（格式 `<repoId>::<路徑>`）和路徑，回報給使用者 |
| `result.launch.outcome.kind` | `structured` 是聊天介面，`terminal` 是終端機 |
| `result.launch.outcome.handle` | agent 的 handle |
| `result.launch.prompt.outcome` | `journaled` 或 `handed-to-terminal` 代表任務已送達 |

`prompt.outcome` 不是上面兩個值，代表任務沒送到：照錯誤訊息處理，或用 `MSYS_NO_PATHCONV=1 orca agent launch --agent claude --worktree <id> --prompt '...' --json` 在剛建好的工作區補啟動。

指令回覆遺失（逾時、連線中斷）時，**不要重新執行一次**，那會多開一個工作區。用錯誤訊息裡的 `operationId`，原封不動重下同一條指令並加上 `--retry-launch <operationId>`。

`orca` 指令不存在或 Orca 沒在跑時，直接告訴使用者，並建議先開 Orca（`orca open`）。

### 5. 回報並停手

用兩三句話告訴使用者：

- 工作區名稱與路徑
- agent 是聊天還是終端機、任務已送達
- 去 Orca 的哪個工作區看進度

然後結束。不要等 agent、不要讀它的輸出，除非使用者接著要求。

## 範例

使用者：「開個 orca 工作室用 poteto mode 做 #93」

```bash
MSYS_NO_PATHCONV=1 orca worktree create --name issue-93 --no-parent --agent claude --issue 93 --prompt '/poteto-mode #93' --json
```

使用者：「用 orca + poteto 把 packages/ui 的 logo 加上 driver 版本，web 和 native 都要」

```bash
MSYS_NO_PATHCONV=1 orca worktree create --name driver-logo --no-parent --agent claude --prompt '/poteto-mode packages/ui 的 logo 加上 zumo driver 版本，web 和 native 都要' --json
```
