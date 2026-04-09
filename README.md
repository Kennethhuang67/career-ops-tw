# Career-Ops Taiwan 🇹🇼

> AI 驅動的求職系統，為台灣求職市場在地化

[![Career-Ops](https://img.shields.io/badge/Claude_Code-000?style=flat&logo=anthropic&logoColor=white)](https://claude.ai/code)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Career-Ops** 是由 [santifer](https://github.com/santifer) 開發的開源 AI 求職工具。本專案是其 **台灣在地化版本**，支援繁體中文、台灣求職平台（104、1111、CakeResume、Yourator）、台灣履歷格式（月薪制、附照片、104 欄位），以及台灣科技業面試準備。

> ⚠️ **注意：** 這是一個 Fork + 本地化修改版。原始專案：[santifer/career-ops](https://github.com/santifer/career-ops)

---

## ✨ 台灣版新增功能

### 🇹🇼 繁體中文語言模式 (`modes/tw/`)
- **`_shared.md`** — 台灣求職語境的共用設定（中文 JD 解析、月薪制、台灣職場術語）
- **`oferta.md`** — 職缺評估模式（A-F 評分，台灣版維度：公司規模、產業前景、薪資競爭力、WLB、升遷空間...）
- **`apply.md`** — 投遞助手（支援 104、1111、CakeResume、LinkedIn Taiwan 流程）
- **`pipeline.md`** — 候選管線管理（中文狀態：已評估、已投遞、面試中、已錄取...）
- **`interview-prep.md`** — 台灣面試準備（筆試→技術面→主管面→HR面、薪資談判、台灣職場文化）

### 📋 台灣履歷模板
- 繁體中文排版
- 照片欄位（台灣慣例）
- 104 人力銀行常見欄位（自傳、專長、工作經歷、學歷、證照）
- 薪資格式：NT$60,000-80,000/月
- 年資格式：「X年Y個月」

### 🔍 台灣職缺來源
- **104 人力銀行** — 搜尋 URL 模式
- **1111 人力銀行** — 搜尋 URL 模式
- **CakeResume** — 新創/科技職缺
- **Yourator（你的面試）** — 新創圈職缺
- **LinkedIn Taiwan** — 外商職缺
- 台灣 AI/科技公司（Appier、Gogolook、FunNow、KKCompany、LINE TW、趨勢科技、聯發科、台積電...）
- 外商台灣據點（Google、Microsoft、Amazon、NVIDIA）

### ⚙️ 台灣專用設定 (`config/profile.tw.example.yml`)
- 語言：zh-TW
- 薪資單位：NTD/月
- 常見職稱對照（PM = 產品經理、SDE = 軟體工程師...）
- 台灣福利關注（加班費、特休、勞健保、分紅、股票期貨）

---

## 🚀 快速開始

### 前置需求

1. **Node.js** 18+
2. **Claude Code** CLI（[安裝方式](https://docs.anthropic.com/en/docs/claude-code)）
3. **Playwright**（用於 PDF 產生和職缺掃描）

### 安裝

```bash
# 1. Clone 專案
git clone https://github.com/kennethhuang/career-ops-tw.git
cd career-ops-tw

# 2. 安裝依賴
npm install

# 3. 啟動 Claude Code
claude
```

### 第一次使用（Onboarding）

Claude Code 啟動後會自動進入設定流程：

**步驟 1：貼上你的履歷**
- 直接貼上履歷內容
- 或貼上 LinkedIn URL（AI 會自動擷取）
- 或口述你的經歷，AI 會幫你草擬

**步驟 2：填寫台灣設定**
```yaml
# config/profile.yml 範例
name: "王小明"
email: "ming@example.com"
location: "台北市"
timezone: "Asia/Taipei"

target_roles:
  - "資深軟體工程師"
  - "AI 工程師"

salary_range:
  min: 80000    # NTD/月
  max: 120000
  currency: "NTD"
  period: "month"

language:
  modes_dir: "modes/tw"   # ← 使用台灣語言模式
```

**步驟 3：開始使用**

---

## 📖 常用指令

在 Claude Code 裡輸入以下指令：

| 指令 | 功能 | 範例 |
|------|------|------|
| `/career-ops` | 顯示所有可用指令 | — |
| `/career-ops evaluate` | 評估一個職缺 | 貼上 104 職缺網址 |
| `/career-ops scan` | 掃描台灣職缺平台 | — |
| `/career-ops pdf` | 產生 ATS 最佳化中文履歷 PDF | — |
| `/career-ops tracker` | 查看投遞狀態總覽 | — |
| `/career-ops interview-prep` | 生成面試準備資料 | 「幫我準備 Appier 的面試」 |
| `/career-ops apply` | 投遞助手 | 貼上投遞網址 |
| `/career-ops batch` | 批次處理多個職缺 | — |

### 最簡單的用法

```
貼上一個 104 的職缺網址 → AI 自動評分 + 產生履歷 + 建立追蹤
```

---

## 🎯 評分維度（台灣版）

台灣版的評分系統針對台灣求職市場調整：

| 維度 | 說明 |
|------|------|
| 公司規模與穩定度 | 公司大小、資本額、營運狀況 |
| 產業前景 | 產業成長性、市場趨勢 |
| 薪資競爭力 | 與市場行情比較（NTD/月） |
| 工作地點 | 通勤時間、遠端彈性 |
| 技能匹配度 | JD 需求與你的技能重疊 |
| 企業文化與 WLB | 加班狀況、特休制度、彈性上班 |
| 升遷與成長空間 | 職涯發展路徑 |
| 福利與總體酬勞 | 年終、分紅、股票、加班費 |

**評分 ≥ 4.0/5 才建議投遞。**

---

## 📁 專案結構

```
career-ops-tw/
├── modes/tw/                    # 🇹🇼 台灣語言模式
│   ├── _shared.md               #    共用設定
│   ├── oferta.md                #    職缺評估
│   ├── apply.md                 #    投遞助手
│   ├── pipeline.md              #    管線管理
│   └── interview-prep.md        #    面試準備
├── config/
│   └── profile.tw.example.yml   # 🇹🇼 台灣設定範例
├── templates/
│   ├── cv-template.html         # 🇹🇼 中文履歷模板
│   └── portals.example.yml      # 🇹🇰 台灣職缺來源
├── CLAUDE.md                    # Claude Code 系統指令
├── cv.md                        # 你的履歷（Markdown）
├── data/
│   ├── applications.md          # 投遞追蹤器
│   └── pipeline.md              # 待處理職缺
├── reports/                     # 評估報告
└── interview-prep/              # 面試準備資料
```

---

## 🤝 貢獻

歡迎 PR！特別歡迎以下類型的貢獻：

- 新增更多台灣職缺來源
- 改進中文履歷模板
- 新增台灣產業專屬的面試準備內容
- Bug 修復和體驗改善

---

## 📄 授權

MIT License（跟原始專案相同）

---

## 🙏 致謝

- 原始專案：[santifer/career-ops](https://github.com/santifer/career-ops) by [Santiago](https://santifer.io)
- Claude Code by [Anthropic](https://www.anthropic.com)
- 台灣在地化：[Kenneth Huang](https://github.com/kennethhuang)

---

## ⚠️ 重要聲明

**本工具設計用於提升求職品質，不是大量投遞。**

- ✅ 用 AI 篩選值得投遞的職缺
- ✅ 用 AI 產生針對 JD 優化的履歷
- ✅ 用 AI 追蹤投遞狀態
- ❌ 不要用 AI 虛構經歷
- ❌ 不要低於 4.0 分也亂投
- ❌ 不要讓 AI 替你做決定

**你的時間和招募者的時間都很珍貴。品質 > 數量。**
