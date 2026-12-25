# The Market Times 財經學習報

報紙風格的理財學習網站，結合個股走勢、互動教學和 AI 分析專欄。

## 功能

- 大盤指數與個股 K 線
- K 線、本益比、三大法人、訂單簿的互動教室
- 理財文章與名詞解釋
- AI 產生的個股分析專欄

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/The-Market-Times.git ./The-Market-Times
cd ./The-Market-Times
npm install
cp .env.example .env    # 再把 .env 裡的 GEMINI_API_KEY 換成自己的金鑰
npm run dev
```

打開 http://localhost:3000 。

金鑰可以到 [Google AI Studio](https://aistudio.google.com/api-keys) 申請。沒有金鑰時，AI 專欄無法正常產生。 不要把 `.env` 上傳到 GitHub。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

1. 從熱門個股選一檔，或輸入代號。
2. 看 K 線和指標，遇到不懂的名詞就把滑鼠移上去。
3. 到學習中心操作互動教室。

## 使用技術

React、TypeScript、Vite、Tailwind CSS、Express、yahoo-finance2、Gemini API

## 檔案說明

`server.ts`（資料與 AI 後端）、`src/components/InteractiveLabs.tsx`（互動教室）、`vercel.json`（部署設定）

## 已知限制

- 僅供學習，不是投資建議。
- 行情來自非官方的 Yahoo Finance 套件，可能延遲、錯誤或停止服務。
- 文章作者頭銜和部分內容是示範用的虛構資料。
