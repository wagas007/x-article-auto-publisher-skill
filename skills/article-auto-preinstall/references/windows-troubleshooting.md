# Windows Troubleshooting

只有在主流程失敗時才讀這份檔案。主 `SKILL.md` 應維持精簡，這裡只收 Windows 常見例外。

## 1. `npm` / `npx` 出現 `ENOTCACHED`

常見訊息：

```text
npm error code ENOTCACHED
npm error request to https://registry.npmjs.org/... failed: cache mode is 'only-if-cached'
```

這通常不是套件名稱錯，而是目前執行上下文被限制成只能讀快取，沒有真的對外連線。

處理方式：

1. 直接改用可連網的提權執行。
2. 不要先浪費時間改套件版本或改成 `@latest` / 非 `@latest` 來猜。
3. `npm install -g ...`、`npx playwright install`、`playwright-cli install --skills` 都優先視為同類問題。

## 2. `pip` 顯示套件不存在，但套件其實存在

常見訊息：

```text
ERROR: Could not find a version that satisfies the requirement markdown
ERROR: No matching distribution found for markdown
```

若套件本身是常見套件，先不要推論成套件名拼錯。這也可能是目前執行上下文沒有真的連到 PyPI。

處理方式：

1. 改用可連網的提權執行。
2. 先看是不是只有部分套件失敗，避免重裝已存在套件時誤判成全面失敗。

## 3. `git clone` 留下半成品資料夾

常見情況：

- `.git/config` 建立失敗
- `.git/config.lock` 卡住
- 目標資料夾只剩 `.git`
- `Permission denied` 或 `unable to unlink`

處理方式：

1. 先確認目標路徑正確。
2. 把失敗留下的目標資料夾完整刪除。
3. 再重新 `git clone`。

不要在壞掉的半成品目錄上直接重試 `git clone`。

## 4. `playwright-cli install --skills` 卡在 `ms-playwright`

常見訊息：

```text
EPERM: operation not permitted, mkdir 'C:\Users\user\AppData\Local\ms-playwright'
```

這不是 skill 本身錯，通常是寫入 `AppData\Local\ms-playwright` 被權限限制。

處理方式：

1. 直接提權重跑 `playwright-cli install --skills`。
2. 若先前已部分成功，不必急著清掉 workspace；先看是不是只差 browser/runtime 安裝。

## 5. `Browser 'default' is not open`

這次最重要的坑就是這個。很多時候 session 並沒有真的消失，而是你在不同權限上下文下執行命令。

典型案例：

```powershell
playwright-cli open google.com --headed --persistent
playwright-cli screenshot
```

如果第一個命令在提權上下文執行，第二個命令卻不是，後者可能看不到前者建立的 browser session。

判斷方式：

```powershell
playwright-cli list
```

如果在一般上下文看起來是 closed，但在提權上下文是 open，問題就是上下文不一致。

處理方式：

1. `open`、`list`、`snapshot`、`screenshot`、`click`、`run-code` 都使用同一個權限上下文。
2. 不要先反覆切換 `--persistent`、`--profile`、`-s=` 來碰運氣。
3. 先確認 session 是否只是「看不到」，不是「不存在」。

## 6. 建議的最小診斷順序

遇到安裝或 session 問題時，照這個順序排：

```powershell
playwright-cli --version
playwright-cli list
playwright-cli screenshot
```

如果是安裝層問題，再回到：

```powershell
npm install -g @playwright/cli
npx playwright install
playwright-cli install --skills
```

原則只有一個：

網路、GUI、全域安裝、AppData 寫入，全部優先假設需要同一個提權上下文。
