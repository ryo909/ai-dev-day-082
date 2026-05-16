# Day082 Story — Picnic Shade Sheet

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day082専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: picnic_shade_sheet_layout
- Mechanic: block_fill
- Input/Output: basket_items -> packed_layout
- Audience Promise: 現地で敷き直す手間を減らせる。
- Publish Hook: 人数、荷物、日陰の向きを入れると、座る場所と荷物置きがシートで見える。
- Complexity Tier: medium
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day082｜ピクニック日陰シート
ピクニックの場所取りを決めるツールです。
