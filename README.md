# 優波韓式泡菜訂單計算器

[![Yeoboeasyorder](https://img.shields.io/badge/泡菜-訂單系統-ff6b6b)](https://github.com/newyoubo2026-png/Yeoboeasyorder)

## 📋 介紹

這是一個 React 開發的 **LINE LIFF 應用程式**，用於快速計算韓式泡菜的訂單價格、運費和團購優惠。

### 主要功能

✅ **產品選購**
- 辣白菜（大罐、小罐）
- 辣蘿蔔（大罐、小罐）
- 數量即時計算

✅ **運費計算**
- 根據大罐數量自動計算運費
- 滿 $2000 免運
- 9-12 大罐免運

✅ **團購優惠** (滿 6 罐)
- 折扣 $100
- 贈送一小罐泡菜
- 下次免運一次

✅ **LINE 整合**
- 直接透過 LINE 傳送訂單
- 支援用戶資料預填
- 備用複製功能

## 🚀 快速開始

### 前置需求
- Node.js 14+ 版本
- npm 或 yarn

### 安裝步驟

```bash
# 1. Clone 這個 repository
git clone https://github.com/newyoubo2026-png/Yeoboeasyorder.git
cd Yeoboeasyorder

# 2. 安裝依賴
npm install

# 3. 設定環境變數
cp .env.example .env.local

# 4. 啟動開發伺服器
npm start
```

應用會在 `http://localhost:3000` 啟動

## ⚙️ 配置 LINE LIFF

### 步驟 1：申請 LIFF ID

1. 前往 [LINE Developers Console](https://developers.line.biz/)
2. 登入或建立帳號
3. 創建新的 Provider 和 Channel
4. 在 Channel 設定中建立 LIFF 應用
5. 獲取 LIFF ID

### 步驟 2：配置環境變數

編輯 `.env.local` 檔案：

```bash
REACT_APP_LIFF_ID=your_liff_id_here
```

將 `your_liff_id_here` 替換為您的實際 LIFF ID。

## 📁 專案結構

```
Yeoboeasyorder/
├── public/
│   └── index.html              # HTML 主檔案
├── src/
│   ├── App.jsx                 # 主要應用元件（泡菜計算器）
│   ├── index.js                # React 入口點
│   └── index.css               # 全域樣式
├── .env.example                # 環境變數範本
├── .gitignore                  # Git 忽略設定
├── package.json                # 專案依賴
└── README.md                   # 本檔案
```

## 🛠️ 開發

### 可用的 npm 指令

```bash
# 開發模式（自動重新載入）
npm start

# 構建生產版本
npm run build

# 執行測試
npm test
```

### 技術棧

- **React 18** - UI 框架
- **LINE LIFF SDK** - LINE 整合
- **內聯 CSS** - 樣式設計
- **React Hooks** - 狀態管理（useState、useEffect）

## 🎨 自訂樣式

所有顏色和設計都在 `src/App.jsx` 的 `c` 物件中定義：

```javascript
const c = {
  bg: "#f5ede3",           // 背景色
  brick: "#b85c38",        // 主色（磚紅色）
  green: "#4a7c59",        // 強調色（綠色）
  // ... 其他顏色
};
```

## 🚀 部署到 Vercel

### 方式 1：自動部署（推薦）

1. **連接 GitHub 到 Vercel**
   - 前往 [vercel.com](https://vercel.com)
   - 點擊 "Import Project"
   - 選擇 `Yeoboeasyorder` 儲存庫
   - 授權 Vercel 訪問您的 GitHub

2. **設定環境變數**
   - 在 Vercel 儀表板中進入 "Settings"
   - 選擇 "Environment Variables"
   - 添加：
     ```
     REACT_APP_LIFF_ID = your_liff_id_here
     ```

3. **自動部署**
   - 以後每次推送到 GitHub，Vercel 會自動構建並部署
   - 你的網站會立即更新 ✨

### 方式 2：手動部署

```bash
# 1. 全域安裝 Vercel CLI
npm install -g vercel

# 2. 部署
vercel

# 3. 按照提示進行設定
```

### 在 LINE 中設定 LIFF 重導向

1. 回到 LINE Developers Console
2. 在 LIFF 應用設定中，設定：
   - **Endpoint URL**: `https://your-vercel-url.vercel.app`
   - **Permissions**: 確保勾選 "profile" 和 "chat_message.write"

3. 保存設定

## 📊 工作流程

```
你修改程式碼
    ↓
推送到 GitHub
    ↓
Vercel 自動部署
    ↓
網站自動更新 ✓
```

## 🔗 LINE 集成流程

```
用戶在 LINE 中打開應用
    ↓
應用載入 LIFF SDK
    ↓
自動取得用戶資料
    ↓
用戶選擇產品並填寫資訊
    ↓
點擊「傳送訂單」
    ↓
訂單直接傳到 LINE 聊天 或 複製到剪貼板
```

## 🐛 故障排除

### LIFF 初始化失敗
- ✓ 檢查 LIFF_ID 是否正確
- ✓ 確保應用在 HTTPS 上運行（LINE 要求）
- ✓ 檢查瀏覽器控制台的錯誤訊息

### 訊息無法傳送
- ✓ 確認用戶已登入 LINE
- ✓ 檢查是否在 LINE 用戶端內打開
- ✓ 使用備用複製功能

### 環境變數未被讀取
- ✓ 確保檔案名為 `.env.local`（不是 `.env`）
- ✓ 重新啟動開發伺服器
- ✓ 環境變數必須以 `REACT_APP_` 開頭

## 📞 支援

如有任何問題或建議，請在 GitHub 上提出 Issue 或 Pull Request。

## 📄 授權

本專案為開源專案。詳見 LICENSE 檔案。

---

**優波韓式泡菜** © 2026 | [GitHub](https://github.com/newyoubo2026-png/Yeoboeasyorder) | [LINE](https://line.me)
