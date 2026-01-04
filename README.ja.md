# 五目並べ（Gomoku）– HTML Canvas デモ

![Demo](demo.png)

**HTML + JavaScript + Canvas** で作った軽量な五目並べ：

- PvP（対人）と PvE（対AI）
- 簡易AI（スコア方式）：相手の脅威を防ぎつつ自分の形を作る
- リプレイ（前へ/次へ + スライダー）
- JSON のエクスポート/インポート（要約 + 禁手ログ付き）
- 多言語UI（localStorage で言語を保存）

## デモの起動

`index.html` をブラウザで開くだけです。

## 実行方法

1. リポジトリをクローン（またはダウンロード）
2. `index.html` を開く
3. UI でモード、色、言語を選ぶ

## ルール（黒の禁手：連珠風）

- 黒の禁手：長連（6+）、三三、四四
- 黒は **ちょうど5連** で勝ち
- 白は **5連以上** で勝ち

## Export / Import

- Export JSON：`moves`, `summary`, `forbidden_events`
- Import JSON：貼り付けて読み込み