# 余白ランキング3問診断 LP

余白ラボの「余白ランキング3問診断」LP（静的シングルファイル）。

- 3問の診断（Q1 4択 → Q2 動的3択 → Q3 共通3択）で、読者に合った記事を主役1件＋次点1件で紹介します。
- 16件の検証済み記事、全36通りの分岐。季節枠は自動切替（おせちの早割終了、年明けの選択肢非表示など）。
- LP内にアフィリエイトリンクはありません。遷移先はすべてnote記事の直接URLです。

公開URL：https://kurukurun1313-create.github.io/yohaku-lab-ranking-diagnosis/

## ファイル
- `index.html` … LP本体（データ内蔵・外部依存なし）
- `data_v3.json` … 分岐データ（参照用。`index.html` に内蔵済み）

## 更新方法
1. `../ranking_diagnosis_lp_draft_2026-12-05_v3.md` を更新し、必要なら `build_impl.py` で再生成する
2. 3本のテスト（`test_impl.py` / `test_impl.js` / `test_ui_flow.js`）を全通過させる
3. 生成された `lp.html` を `index.html` として上書きし、コミットしてプッシュする

## Dreame在庫の扱い
Dreame H12（YL-010）は2026-12-05 13:19時点で売り切れ。公開時に在庫を再確認し、戻っていなければ `DREAME_OUT_OF_STOCK=1 python3 build_impl.py` で①-Cをオーケンウォーターへ切り替えてから公開する（詳細は `publish_runbook_2026-12-05.md`）。
