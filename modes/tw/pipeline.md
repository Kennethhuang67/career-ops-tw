# 模式：管線 — URL 收件匣（第二大腦）

處理累積在 `data/pipeline.md` 中的職缺 URL。使用者隨時加入 URL，然後執行 `/career-ops pipeline` 一次處理全部。

## 工作流程

1. **讀取** `data/pipeline.md` → 搜尋「待處理」區段中的 `- [ ]` 項目
2. **對每個待處理 URL**：
   a. 計算下一個 `REPORT_NUM` 流水號（讀取 `reports/`，取最高編號 + 1）
   b. **擷取 JD**，使用 Playwright（browser_navigate + browser_snapshot）→ WebFetch → WebSearch
   c. 若 URL 無法存取 → 標記為 `- [!]` 附註並繼續
   d. **執行完整自動流程**：A-F 評估 → 報告 .md → PDF（若分數 >= 3.0）→ 追蹤器
   e. **從「待處理」移至「已處理」**：`- [x] #NNN | URL | 公司 | 職缺 | 分數/5 | PDF ✅/❌`
3. **若有 3 個以上待處理 URL**，啟動並行 agent（Agent tool 搭配 `run_in_background`）以加速。
4. **完成後**，顯示摘要表格：

```
| # | 公司 | 職缺 | 分數 | PDF | 建議動作 |
```

## pipeline.md 格式

```markdown
## 待處理
- [ ] https://www.104.com.tw/job/xxxxx
- [ ] https://www.cakeresume.com/companies/xxx/jobs/xxx | 某公司 | 資深工程師
- [!] https://www.linkedin.com/jobs/view/xxx — 錯誤：需要登入

## 已處理
- [x] #143 | https://www.104.com.tw/job/yyyyy | 某科技 | AI 工程師 | 4.2/5 | PDF ✅
- [x] #144 | https://www.cakeresume.com/companies/zzz/jobs/zzz | 新創公司 | 後端工程師 | 2.1/5 | PDF ❌
```

## 台灣平台 JD 擷取策略

### 104 人力銀行
- URL 格式：`https://www.104.com.tw/job/{id}`
- 使用 Playwright 擷取，104 需要 JavaScript 渲染
- 注意：部分職缺需要登入才能看完整內容

### 1111 人力銀行
- URL 格式：`https://www.1111.com.tw/job/{id}`
- Playwright 優先，WebFetch 備援

### CakeResume
- URL 格式：`https://www.cakeresume.com/companies/{company}/jobs/{job}`
- Playwright 擷取效果佳，頁面結構清晰

### Yourator
- URL 格式：`https://www.yourator.co/companies/{company}/jobs/{id}`
- Playwright 優先

### LinkedIn Taiwan
- 可能需要登入 → 標記 `[!]` 請使用者貼上文字
- 或嘗試 WebFetch 擷取公開職缺

### 公司官網（Greenhouse / Lever / Workday）
- 標準流程，與英文版相同

## 智慧 JD 偵測

1. **Playwright（優先）：** `browser_navigate` + `browser_snapshot`。適用所有 SPA。
2. **WebFetch（備援）：** 靜態頁面或 Playwright 不可用時。
3. **WebSearch（最後手段）：** 搜尋索引過 JD 的次要來源。

**特殊情況：**
- **LinkedIn**：可能需要登入 → 標記 `[!]` 請使用者貼上文字
- **PDF**：若 URL 指向 PDF，用 Read 工具直接讀取
- **`local:` 前綴**：讀取本地檔案。例：`local:jds/104-ai-engineer.md` → 讀取 `jds/104-ai-engineer.md`

## 自動編號

1. 列出 `reports/` 中所有檔案
2. 擷取前綴編號（例：`142-appier...` → 142）
3. 新編號 = 最高編號 + 1

## 來源同步檢查

處理任何 URL 前，先驗證同步：
```bash
node cv-sync-check.mjs
```
若有不同步，在繼續前警告使用者。
