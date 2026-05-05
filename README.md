# check-branches

掃描指定根目錄底下的多個 git 專案，搜尋本地或遠端 branch 名稱是否包含指定關鍵字。

預設掃描根目錄會依工具所在位置推算，也可以用 `--dir` 或 `CHECK_BRANCHES_ROOT` 指定。

## 使用方式

從這個資料夾執行：

```bash
./bin/check-branches JIRA-1234
```

或把 `bin` 加到 `PATH` 後直接執行：

```bash
check-branches JIRA-1234
```

### 註冊成全域指令

如果使用 zsh，先在這個 repo 根目錄執行以下指令，把工具的 `bin` 目錄加入 `PATH`：

```bash
printf '\nexport PATH="%s/bin:$PATH"\n' "$(pwd)" >> ~/.zshrc
source ~/.zshrc
```

之後就可以在任意目錄直接執行：

```bash
check-branches JIRA-1234
```

## 常用範例

不分大小寫搜尋：

```bash
./bin/check-branches hotfix --ignore-case
```

使用 regex：

```bash
./bin/check-branches '^feature/login' --regex
```

搜尋前先更新遠端 refs：

```bash
./bin/check-branches PR-5580 --fetch
```

只搜尋本地 branch：

```bash
./bin/check-branches JIRA-1234 --local-only
```

只搜尋遠端 branch：

```bash
./bin/check-branches JIRA-1234 --remote-only
```

指定掃描根目錄：

```bash
./bin/check-branches JIRA-1234 --dir /path/to/projects
```

也可以用環境變數改預設掃描根目錄：

```bash
CHECK_BRANCHES_ROOT=/path/to/projects ./bin/check-branches JIRA-1234
```

## GitHub API 模式

如果本地 refs 不完整，可以用 GitHub API 查目前存在的 branches：

```bash
./bin/check-branches AI-1234 --github
```

也可以把所有 PR 曾使用過的 head ref 一起納入，包含已刪除但 PR 留過紀錄的 branch：

```bash
./bin/check-branches AI-1234 --github --include-prs
```

GitHub API 模式需要先安裝並登入 GitHub CLI：

```bash
gh auth login
```

## Options

```text
-d, --dir <path>      掃描的根目錄
-i, --ignore-case     不區分大小寫
-E, --regex           將 keyword 當 regex 處理
-l, --local-only      只搜尋本地 branch
-r, --remote-only     只搜尋遠端 branch
    --fetch           掃描前先 git fetch --all --prune
-g, --github          改用 GitHub API 抓 branch
    --include-prs     搭配 --github，把 PR head ref 併進來
-h, --help            顯示說明
```
