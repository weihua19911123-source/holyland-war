# 聖地王朝

原創中世紀即時戰略網頁遊戲：十字軍與伊斯蘭兩大陣營、八個依史實設定的國家。玩家以領主身分進駐國家城池，擁有個人資源、軍隊、將領與封地，共同投入國家工程與科技，選舉城主與官員，爭奪耶路撒冷。

- `index.html`：遊戲本體（手機、平板、電腦瀏覽器皆可）
- `config.js`：Firebase 設定（由專案擁有者自行貼上）
- `database.rules.json`：Realtime Database 安全規則

## 線上版運作方式

- 用「帳號名稱＋密碼」登入，第一次登入會自動建立帳號，進度存在雲端。
- 同時在線上限 50 人，超過會排隊；註冊人數不限。
- 世界由在線玩家之一的瀏覽器擔任「世界主機」推進時間與結算戰鬥；主機離線時，20 秒內由其他在線玩家自動接手。沒有人在線時，世界時間照常以實際秒數計算，下一位玩家上線時會補算期間的生產、行軍與戰鬥。
- 賽季結束 6 小時後自動開新賽季；頂級稱號、頂級裝備與城堡外觀跟著帳號延續。

## Firebase 設定步驟

1. 到 https://console.firebase.google.com 建立專案。
2. Build → Authentication → Get started → Sign-in method，開啟 **Email/Password**。
3. Build → Realtime Database → Create database，位置選 **asia-southeast1（新加坡）**，模式選 **locked mode**。
4. 在 Realtime Database 的 **Rules** 分頁，把 `database.rules.json` 的內容整段貼上並 Publish。
5. 專案設定（齒輪）→ 一般 → 你的應用程式 → 新增 Web 應用程式（`</>`），複製 `firebaseConfig`。
6. 在 GitHub 編輯 `config.js`，把 `null` 換成剛複製的設定物件後 Commit。
