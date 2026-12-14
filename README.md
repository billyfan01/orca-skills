# orca-skills

搭配 Orca 工作區使用的 Claude Code skills。結構仿照 [anthropics/skills](https://github.com/anthropics/skills)。

| skill | 做什麼 |
| --- | --- |
| `orca-poteto` | 用 Orca 開一個新的 worktree，在裡面啟動 Claude 並用 `/poteto-mode` 執行任務，交出去後不等它做完 |
| `orca-finish` | 收尾目前的 worktree：檢查、commit，然後開 PR 合併或小改動直接推進 main，最後問要不要刪工作區 |

## 需要

- Orca 的 `orca` CLI
- `gh` CLI（`orca-finish` 開 PR 用）
- `orca-poteto` 要有 `poteto-mode` skill；`orca-finish` 寫 PR 內容時會載入 `mattpocock-skills:pr`

## 安裝

當 plugin marketplace 用：

```
claude plugin marketplace add billyfan01/orca-skills
claude plugin install orca-skills@orca-skills
```

skill 名稱會帶前綴，例如 `orca-skills:orca-finish`。

或用 [skills CLI](https://skills.sh)：

```
npx skills add billyfan01/orca-skills
```

## 結構

```
.claude-plugin/marketplace.json   plugin marketplace 設定（自動掃 skills/ 底下全部）
skills/<skill-name>/SKILL.md      每個 skill 一個資料夾
```
