# Meta Information Tools

![GitHub last commit](https://img.shields.io/github/last-commit/fanyuuu2006/Meta-Infomation-Tools?style=flat-square)
![GitHub commit activity](https://img.shields.io/github/commit-activity/y/fanyuuu2006/Meta-Infomation-Tools?style=flat-square)
![GitHub Created At](https://img.shields.io/github/created-at/fanyuuu2006/Meta-Infomation-Tools?style=flat-square)
![Deploy](https://img.shields.io/badge/deploy-Vercel-blue?style=flat-square)

> 基於 Next.js 的 Meta 帳號資料分析工具，協助整理 Instagram 與 Threads 可下載資訊。

**線上版本：** [meta-infomation-tools.vercel.app](https://meta-infomation-tools.vercel.app/)

---

## Overview

Meta Information Tools 是一套前端 Web 應用程式，專門處理從 [Meta 帳號管理中心](https://accountscenter.instagram.com/) 下載的 Instagram 與 Threads 個人資料匯出檔（JSON 格式）。

Meta 官方提供的資料匯出以 ZIP 壓縮包形式交付，內含大量結構化 JSON 檔案。使用者若需分析粉絲追蹤關係、比對名單差異或查閱互動紀錄，往往需自行撰寫腳本或手動比對，效率低且容易出錯。

本專案透過瀏覽器端本地解析，提供圖形化介面與多種預設分析功能，讓使用者上傳 JSON 檔案後即可即時取得結果。**所有資料處理均在瀏覽器本地完成，不會上傳至任何伺服器，也不會儲存使用者資訊。**

**適合對象：**

- 需要整理 Instagram / Threads 粉絲與追蹤名單的社群使用者
- 想快速找出「尚未回追」或「尚未互追」帳號的使用者
- 希望以視覺化表格檢視 Meta 匯出資料的開發者或進階使用者

---

## Features

- **粉絲追蹤比對**：比較 Followers 與 Following 名單，篩選出尚未回追您、或您尚未回追的用戶
- **互追名單分析**：找出與您互相追蹤的帳號
- **追蹤時間查詢**：顯示您開始追蹤某用戶、或用戶開始追蹤您的詳細時間戳記
- **名單差異比對**：比較新舊粉絲名單，找出新增粉絲或退追用戶
- **社交關係管理**：查看摯友、封鎖名單、最近申請追蹤 / 取消追蹤的用戶
- **互動紀錄瀏覽**：支援按讚貼文、按讚留言、限時動態互動、珍藏內容等資料檢視（Instagram）
- **Threads 專屬功能**：瀏覽過的串文、已關閉通知的串文、連結的應用程式與網站等
- **完全本地運算**：JSON 檔案僅在瀏覽器端讀取與解析，不涉及後端 API 或資料持久化

---

## Tech Stack

| 類別 | 技術 |
| --- | --- |
| 前端框架 | [Next.js 15](https://nextjs.org/)（App Router） |
| UI 函式庫 | [React 19](https://react.dev/) |
| 語言 | [TypeScript 5](https://www.typescriptlang.org/) |
| UI 元件 | [Ant Design 5](https://ant.design/) |
| 樣式 | CSS Modules / 全域 CSS |
| 通知元件 | [SweetAlert2](https://sweetalert2.github.io/) |
| 圖示 | [@ant-design/icons](https://ant.design/components/icon)、[react-icons](https://react-icons.github.io/react-icons/) |
| 資料處理 | 瀏覽器端 `FileReader` 本地 JSON 解析（無後端 API） |
| 部署 | [Vercel](https://vercel.com/) |

---

## Project Structure

```
Meta-Tools/
├── frontend/                        # Next.js 前端應用
│   ├── src/
│   │   ├── app/                     # App Router 路由與頁面
│   │   │   ├── layout.tsx           # 根 Layout（Metadata、Footer）
│   │   │   ├── page.tsx             # 首頁（專案介紹與導覽）
│   │   │   ├── Instagram/
│   │   │   │   └── page.tsx         # Instagram 工具頁
│   │   │   └── Threads/
│   │   │       └── page.tsx         # Threads 工具頁
│   │   ├── components/
│   │   │   ├── common/              # 共用元件（上傳、表格、Footer 等）
│   │   │   ├── Index/               # 首頁介紹區塊
│   │   │   ├── Instagram/           # Instagram 專屬元件與功能方法
│   │   │   └── Threads/             # Threads 專屬元件與功能方法
│   │   ├── lib/
│   │   │   ├── HandleFunction.ts    # 核心資料處理邏輯
│   │   │   ├── CommonType.ts        # 共用型別定義
│   │   │   ├── Instagram/
│   │   │   │   └── InstagramDataTypes.ts
│   │   │   └── Threads/
│   │   │       └── ThreadsDataTypes.ts
│   │   └── styles/                  # 全域與模組化 CSS
│   ├── next.config.ts
│   ├── package.json
│   └── tsconfig.json
├── LICENSE.txt                      # GPLv3 授權條款
└── README.md
```

### 重要目錄說明

| 目錄 | 用途 |
| --- | --- |
| `frontend/src/app/` | Next.js App Router 路由定義，每個子目錄對應一個頁面 |
| `frontend/src/components/common/` | 跨平台共用的 UI 元件，如檔案上傳區、資料表格 |
| `frontend/src/components/Instagram/` | Instagram 頁面專屬元件與功能方法對應表 |
| `frontend/src/components/Threads/` | Threads 頁面專屬元件與功能方法對應表 |
| `frontend/src/lib/` | 資料型別定義與 JSON 解析、比對等核心邏輯 |

---

## Getting Started

### 前置需求

- [Node.js](https://nodejs.org/) 18.18 或以上
- npm、yarn 或 pnpm

### 安裝與啟動

前端應用位於 `frontend/` 目錄，請先進入該目錄再執行指令：

```bash
cd frontend
npm install
```

### 開發環境

```bash
npm run dev
```

啟動後開啟 [http://localhost:3000](http://localhost:3000)。開發模式使用 Turbopack 加速熱更新。

### 建置

```bash
npm run build
```

### Production 啟動

```bash
npm run start
```

### 其他指令

```bash
npm run lint    # ESLint 程式碼檢查
```

---

## Deployment

本專案部署於 [Vercel](https://vercel.com/)，線上網址：[https://meta-infomation-tools.vercel.app/](https://meta-infomation-tools.vercel.app/)

### Vercel 部署步驟

1. 將儲存庫連結至 Vercel 專案
2. 設定 **Root Directory** 為 `frontend`
3. Framework Preset 選擇 **Next.js**
4. Build Command：`npm run build`（預設）
5. Output Directory：`.next`（預設）
6. 部署完成後即可透過 Vercel 提供的網域存取

### 使用方式（資料來源）

1. 前往 [Meta 帳號管理中心](https://accountscenter.instagram.com/)
2. 進入「[你的資訊和權限](https://accountscenter.instagram.com/info_and_permissions/)」頁面
3. 點擊「[下載資訊](https://accountscenter.instagram.com/info_and_permissions/dyi)」→「下載或轉移資訊」，依需求選擇要下載的檔案
4. 收到資料準備完成的電子郵件後，下載 ZIP 檔案
5. 解壓縮後，依頁面提示上傳對應的 JSON 檔案至本工具

---

## Privacy

本網站僅提供本地資料分析功能，**不會收集、儲存或傳輸任何使用者上傳的個人資料**。所有運算均在您的瀏覽器中完成。

---

## References

- [Instagram-Follow-Back-Tracker](https://github.com/Xiang511/Instagram-Follow-Back-Tracker) — 本專案功能設計的參考來源

---

## License

本專案採用 [GNU General Public License v3.0](LICENSE.txt)（GPLv3）授權。

您可以自由使用、修改與散布本軟體，但修改後的版本亦須以相同授權條款釋出。詳細條款請參閱 [`LICENSE.txt`](LICENSE.txt)。
