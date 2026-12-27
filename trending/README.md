# GitHub 每日熱門榜備份

每天台灣時間約 08:30 由 GitHub Actions 自動抓取 https://github.com/trending?since=daily，
存成 `trending/YYYY-MM-DD.md` 並 commit。

- Workflow：`.github/workflows/daily.yml`（也可手動 workflow_dispatch 觸發）
- 無需金鑰，使用內建 GITHUB_TOKEN
