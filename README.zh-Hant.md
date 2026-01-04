# 五子棋（Gomoku）– HTML Canvas Demo

![Demo](demo.png)

使用 **HTML + JavaScript + Canvas** 製作的輕量五子棋：

- 人類模式（PvP）與 AI 模式（PvE）
- 簡單 AI（評分法）：會堵對方威脅，也會找自己的進攻形
- 回放功能（上一步/下一步 + slider）
- JSON 匯出/載入（含摘要 + 禁手事件記錄）
- 多語系介面（localStorage 記住語言）

## 啟動方式

直接用瀏覽器開啟 `index.html`。

## 使用方法

1. 下載或 clone 專案
2. 開啟 `index.html`
3. 在 UI 選擇模式、顏色與語言

## 規則（黑棋禁手，連珠風）

- 黑棋禁手：長連（6+）、三三、四四
- 黑棋必須 **剛好五連** 才算贏
- 白棋 **五連以上** 都算贏

## 匯出 / 載入

- 匯出 JSON：`moves`, `summary`, `forbidden_events`
- 載入 JSON：貼上後讀取