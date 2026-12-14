---
name: orca-finish
description: 互動式收尾一個 worktree（Orca 工作區或 git worktree）的工作：檢查、commit，然後依使用者選擇走兩條路之一——開 PR、詢問是否合併、合併後更新本機 main；或小改動 rebase 後直接推進 main。最後詢問要不要刪掉工作區。使用者說「收尾」「結束這個工作區／worktree」「commit 然後開 PR」「合進 main」「做完了，幫我收掉」「ship it」「/orca-finish」，或在 worktree 裡做完一件工作想把它交付出去時，一定要用這個 skill，即使沒提到 worktree 這個詞。只要開新工作區（那是 orca-poteto）、只要寫 commit message、或只是 review 別人的 PR 時，不要用這個 skill。
---

# 收尾工作區

目的：把目前 worktree 的工作安全地交付到 main，過程中每個會改到遠端或刪東西的步驟都先問使用者。

這個 skill 通常在做完工作的同一段對話裡觸發，所以你已經知道改了什麼、為什麼改。commit message 和 PR 內容要用這些背景寫，不要只看 diff 猜。

**一次只問一題**，用 AskUserQuestion 問，等回答再往下。

## 1. 看清楚現況

```bash
orca worktree current --json      # 是不是 Orca 工作區，拿 id、path、branch
git status --short
git worktree list --porcelain      # 第一個 worktree 就是主工作區（main 所在的路徑）
git fetch origin
git log --oneline origin/main..HEAD
git diff --stat origin/main...HEAD; git diff --stat
```

- `orca worktree current` 失敗或指令不存在：當成一般 git worktree 處理，最後刪工作區那步改成告訴使用者指令（見第 6 步）。
- 目前就在主工作區、分支是 main：這個 skill 不適用，告訴使用者這裡不是工作區，問他要不要改用一般的 commit 流程，然後停下。
- 沒有任何改動也沒有領先 origin/main 的 commit：告訴使用者沒東西可以交付，問要不要直接刪工作區（跳到第 6 步）。

未追蹤的檔案裡有看起來不該提交的東西（`.env`、大型二進位檔、log、暫存輸出），列出來問使用者要不要排除。注意這個 repo 的 `.env.local`／`.env.example` 依規定是要提交的。

## 2. 選路線

依 diff 給一個建議，連同理由問使用者選哪條：

| 路線 | 適合 | 做法 |
| --- | --- | --- |
| **開 PR** | 功能、動到 proto／migration／API／多個套件、想留紀錄或之後再看 | push 分支 → 開 PR → 問要不要合併 → 合併後更新本機 main |
| **小改動直接進 main** | 錯字、文件、設定、單一小修正 | rebase origin/main → `git push origin HEAD:main` → 更新本機 main |

建議的理由要具體，例如「改了 3 個檔案，都是 docs/，建議直接進 main」或「新增 proto 和 migration，建議開 PR」。

## 3. 檢查

如果這段對話裡實作完已經跑過檢查（型別、lint、測試），而且之後沒再改檔案，就不重跑，直接說「實作後已跑過 X，之後沒改動，略過」。

否則只跑改到的套件（含依賴它們的套件）：

```bash
pnpm turbo run check-types lint test --filter='...[origin/main]'
```

`[origin/main]` 會比對 origin/main 到工作目錄的差異，包含還沒 commit 的改動。

失敗時停下來，貼出失敗的套件和錯誤重點，問使用者：要你修、照樣繼續、還是先停。環境問題（例如連不上 PostgreSQL）也照這樣問，不要自己判定可以忽略。

## 4. Commit

- 照 repo 慣例寫 message：`git log --oneline -15` 看格式（這個 repo 是 `type(scope): 繁體中文描述`）。
- 預設一個 commit。改動明顯是兩件不相干的事時，問使用者要不要拆。
- 用明確的路徑 `git add`，不要 `git add -A` 把第 1 步排除的檔案也加進去。
- 沒有未提交改動、只有既有 commit 時跳過這步。

## 5a. 開 PR 路線

1. `git push -u origin HEAD`
2. 寫 PR 內容：用 Skill 工具載入 `mattpocock-skills:pr`，照它的模板寫 body（Summary／Evidence／Merge Danger），用繁體中文。Evidence 用這段對話裡實際跑過的檢查、測試輸出或截圖，沒跑過的不要寫成有。標題沿用 commit 的格式。
3. `gh pr create --base main --title ... --body ...`，回報 PR 網址。
4. 問：**要現在合併嗎？**
   - 不要：回報 PR 網址，結束。工作區留著，不問刪除。
   - 要：`gh pr merge <編號> --merge`（這個 repo 的慣例是 merge commit）。不要加 `--delete-branch`：gh 會試著在這個 worktree 切回 main，但 main 已經 checkout 在主工作區，會失敗。
5. GitHub 說有衝突、不能合併時：問使用者要不要 rebase origin/main 後 `git push --force-with-lease`。rebase 有衝突就停下來給他看衝突的檔案。
6. 合併成功後更新本機 main（見下方「更新本機 main」），然後到第 6 步。

## 5b. 小改動直接進 main 路線

1. `git fetch origin && git rebase origin/main`。有衝突：停下來列出檔案，問使用者怎麼處理。
2. 推之前把要推的 commit 給使用者看一眼（`git log --oneline origin/main..HEAD`），問確認。直接推 main 繞過了 PR，這是最後一個能反悔的地方。
3. `git push origin HEAD:main`。被拒絕（main 剛好有新 commit）就再 fetch + rebase 一次重推；第二次還失敗就停下來回報。
4. 更新本機 main，然後到第 6 步。

## 更新本機 main

主工作區的路徑從第 1 步的 `git worktree list` 拿：

```bash
git -C <主工作區> pull --ff-only origin main
```

- 主工作區不在 main 分支上：不要切分支，告訴使用者並跳過。
- pull 失敗（本機未提交的改動跟進來的改動碰到同一個檔案、或本機 main 有自己的 commit）：不要 stash、不要 reset，把錯誤告訴使用者並跳過。主工作區是使用者自己在用的地方，動它要他同意。

## 6. 問要不要刪工作區

只在合併成功（或確認沒東西可交付）後問。

**先把完整的收尾報告寫完，再執行刪除。** 在工作區裡執行 `orca worktree rm` 時，Orca 會連同你這個 agent 一起停掉，刪除之後你沒有機會再說話。所以報告和刪除指令放在同一則回覆，指令是最後一個動作。

報告內容：PR 網址或推上 main 的 commit、本機 main 有沒有更新成功、檢查結果、有沒有跳過什麼。

使用者說要刪：

- Orca 工作區：`orca worktree rm --worktree path:<工作區路徑> --delete-branch --json`。`--worktree current` 會被拒絕，所以用路徑。`--delete-branch` 只刪 Orca 能證明已合併的分支，沒合併的會保留。不要加 `--force`；它會丟掉未提交的檔案，如果 rm 因為有未提交改動而失敗，回報給使用者，不要自己加 `--force` 重試。
- 開 PR 路線還留著遠端分支，刪除前先 `git push origin --delete <分支>`（這個 repo 合併後不會自動刪）。
- 一般 git worktree：不要自己刪（在 worktree 裡沒辦法刪掉自己）。告訴使用者回到主工作區執行 `git worktree remove <路徑>` 和 `git branch -d <分支>`。

使用者說不刪：報告完就結束。
