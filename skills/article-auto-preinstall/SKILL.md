---
name: article-auto-preinstall
description: 在 Windows 上為文章自動發布流程預先準備 Python 套件、Playwright 瀏覽器與 `playwright-cli` 執行環境。當 Codex 需要在執行 X Articles 自動化前進行環境安裝、修復安裝失敗、修復瀏覽器下載失敗，或處理 `Browser 'default' is not open` 這類 session 問題時使用。
---

# Article Auto Preinstall

先把機器環境整理乾淨，再執行文章發布流程。優先走最短路徑：只裝必要依賴、每完成一層就驗證一層，並讓所有 `playwright-cli` 瀏覽器命令維持在同一個權限上下文。

## 安裝順序

依照這個順序執行：

```powershell
git clone <repo-url>
cd <repo-dir>
pip install requests pillow markdown beautifulsoup4
npm install -g @playwright/cli
npx playwright install
playwright-cli install --skills
```

凡是需要網路、全域安裝、下載瀏覽器、啟動 GUI，或寫入使用者設定檔目錄的命令，都優先視為需要提權執行。

## 先判斷成環境問題的錯誤

看到以下錯誤時，先不要急著換參數，先判斷是不是權限或環境層的問題：

- `ENOTCACHED` from `npm` or `npx`
- `No matching distribution found` from `pip` when a package should exist
- `EPERM` or `Permission denied` under `AppData`, `.git`, or `ms-playwright`
- `Browser 'default' is not open` from `playwright-cli`

如果需要更細的 Windows 排錯細節，讀 [references/windows-troubleshooting.md](references/windows-troubleshooting.md)。

## 修復規則

直接套用以下規則：

1. `npm`、`npx`、`pip` 若因快取、registry、套件解析失敗，直接改成有網路的提權執行。
2. `git clone` 如果留下半成品資料夾，先把壞掉的目標資料夾完整移除，再重新 clone。
3. `playwright-cli install --skills` 若卡在建立 `C:\Users\user\AppData\Local\ms-playwright`，直接提權重跑。
4. `playwright-cli open` 若啟動了 headed browser，後續的 `list`、`snapshot`、`screenshot`、`click`、`run-code` 也要在同一個權限上下文執行。

## Playwright Session 規則

瀏覽器 daemon 在不同上下文之間可能彼此看不到。在 Windows 上，常見表現如下：

```powershell
playwright-cli open google.com --headed --persistent
playwright-cli screenshot
```

第二個命令可能會報：

```text
Browser 'default' is not open
```

先把這個錯誤解讀成「上下文不一致」，不要先假設 session 真的消失。

用這組最小驗證流程確認：

```powershell
playwright-cli open google.com --headed --persistent
playwright-cli list
playwright-cli screenshot
```

如果 `list` 只有在提權上下文裡看得到 `open` 的 browser，之後所有同一個 session 的命令也都要維持提權。

## 最小驗證

每完成一個 checkpoint 就停下來確認，不要一次做太多：

```powershell
playwright-cli --version
playwright-cli list
playwright-cli screenshot
```

能視為環境正常的條件：

- `@playwright/cli` resolves on PATH
- Playwright browsers exist under `C:\Users\user\AppData\Local\ms-playwright`
- `playwright-cli list` can see the same session that `open` created
- `playwright-cli screenshot` writes a file successfully

## 範圍

這個 skill 只負責環境安裝與修復。等安裝與 session 行為穩定後，切回文章發布 skill，處理真正的 X Articles 自動化流程。
