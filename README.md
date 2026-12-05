# Real-Time Chatroom

使用 **Flask、Flask-SocketIO、JavaScript** 開發的即時網頁聊天室，透過 Socket.IO 實現多人即時通訊，並提供 LINE 風格的聊天介面。

本專案主要練習前後端即時通訊、事件處理及動態網頁互動。

## 專案功能

- **即時聊天**：多人可透過 Socket.IO 即時傳送及接收訊息。
- **線上人數**：顯示目前已加入聊天室的使用者數量。
- **使用者通知**：顯示使用者加入、離開及更改暱稱的訊息。
- **輸入狀態提示**：顯示其他使用者正在輸入。
- **自訂暱稱**：可修改使用者名稱，並利用 sessionStorage 保留暱稱。
- **Markdown 支援**：可顯示 Markdown 格式的訊息。
- **程式碼顯示**：支援 Highlight.js 語法高亮與程式碼複製。
- **Mermaid 圖表**：支援在聊天內容中渲染 Mermaid 圖表。
- **其他互動**：包含表情符號選單、清空畫面訊息與連線狀態提示。

## 使用技術

| 類別 | 技術 |
|---|---|
| Backend | Python、Flask、Flask-SocketIO |
| Frontend | HTML、CSS、JavaScript、jQuery |
| 即時通訊 | Socket.IO |
| UI | Bootstrap、Bootstrap Icons |
| 內容渲染 | Marked.js、Highlight.js、Mermaid |
| HTML 清理 | DOMPurify |

## 專案結構

```text
chatroom/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   ├── script.js
│   └── style.css
└── README.md
```

## 本機執行方式

### 1. 下載專案

```bash
git clone https://github.com/zoe12378/chatroom.git
cd chatroom
```

### 2. 建立虛擬環境（建議）

```bash
python -m venv .venv
```

Windows：

```bash
.venv\Scripts\activate
```

macOS / Linux：

```bash
source .venv/bin/activate
```

### 3. 安裝套件

```bash
pip install -r requirements.txt
```

### 4. 啟動伺服器

```bash
python app.py
```

### 5. 開啟聊天室

在瀏覽器輸入：

```text
http://127.0.0.1:5000
```

可以開啟不同瀏覽器視窗，測試多人即時聊天功能。

## 實作重點

### Socket.IO 事件處理

後端使用 Flask-SocketIO 管理使用者連線及廣播事件，包括：

- `connect` / `disconnect`
- `join`
- `send_message`
- `typing`
- `change_username`

前端透過 JavaScript 監聽對應事件，即時更新聊天室介面。

### 前端訊息渲染

使用 Marked.js 轉換 Markdown、DOMPurify 清理部分 HTML 內容，並搭配 Highlight.js 與 Mermaid 顯示程式碼及圖表。

### 使用者狀態管理

後端使用記憶體中的資料結構管理目前連線使用者，前端則使用 sessionStorage 保存暱稱。

## 專案限制與後續改善

目前專案主要用於本機開發與技術練習，尚未包含：

- 使用者登入及身分驗證
- 資料庫訊息儲存
- 跨次連線的聊天紀錄
- 正式部署環境所需的安全設定與測試

後續可加入資料庫、聊天室房間功能，以及更完整的訊息驗證與安全防護。

## 開發說明

本專案主要展示 Flask-SocketIO 的即時事件通訊，以及 JavaScript 前端互動與訊息渲染的整合實作。
