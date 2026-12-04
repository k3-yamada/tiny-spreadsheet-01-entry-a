# Tiny Spreadsheet — make.fun entry (candidate A)

make.fun バウンティ「tiny-spreadsheet-01-run-20261201」（Build a tiny spreadsheet）への提出物。スプレッドシートの数式評価器を TypeScript 単一ファイルで実装した。

## 結果

- スコア: **1,000,000（満点、10 instance 全て満点）**
- 最終順位: **2,795位**（賞金なし）。サイト表示のエントリーサイズ 7,151 bytes
- 提出: 01a233cf-2b13-706d-8a0b-3ed36bffdcd8（2026-12-02）

採点は「スコア → 同点はエントリーサイズの小さい順」。満点が 9,407 件出たため順位は実質サイズで決まり、勝者は 868 bytes、50位は 1,095 bytes だった。当方は正しさの層で満点に届いた時点でサイズ競争へ切り替えず、圧縮（Brotli 等）・ゴルフの工程を持たなかったことが敗因である。分析の詳細は当方の LESSONS.md（非公開）に記録した。

## ファイル

- `main.ts` — 本体（6,834 bytes）。`/input/<id>/` のケースを読み、`/output/<id>/` へ結果を書く
- `LICENSE` — MIT

## 動作条件

- Node.js（`node main.ts`、型注釈除去は Node の strip-types 前提）
- ネットワーク不使用、依存パッケージなし
