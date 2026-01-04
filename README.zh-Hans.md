# 五子棋（Gomoku）– HTML Canvas Demo

![Demo](demo.png)

使用 **HTML + JavaScript + Canvas** 制作的轻量五子棋：

- 人类模式（PvP）与 AI 模式（PvE）
- 简单 AI（评分法）：会堵对方威胁，也会寻找自己的进攻形
- 回放功能（上一步/下一步 + slider）
- JSON 导出/载入（含摘要 + 禁手事件记录）
- 多语言界面（localStorage 记住语言）

## 启动方式

直接用浏览器打开 `index.html`。

## 使用方法

1. 下载或 clone 项目
2. 打开 `index.html`
3. 在 UI 选择模式、颜色与语言

## 规则（黑棋禁手，连珠风）

- 黑棋禁手：长连（6+）、三三、四四
- 黑棋必须 **刚好五连** 才算赢
- 白棋 **五连以上** 都算赢

## 导出 / 载入

- 导出 JSON：`moves`, `summary`, `forbidden_events`
- 载入 JSON：粘贴后读取