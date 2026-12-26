# CLAUDE.md

LIGNE のランディングページ（ポートフォリオ用の架空案件）。静的 1 ページ構成、ビルドツールなし。

## 構成

- `index.html` — LP 本体
- `assets/scss/` → `assets/css/`（FLOCSS × BEM。規約は web-coding スキルが正）
- `_assets-src/` — 書き出し前の素材置き場

## 開発

- 開発サーバー起動は dev スキル（sass watch + live-server）
- 納品前チェックは `/qa-scan` → `/pre-deploy`

## 注意

- 架空案件（納品していない）。不具合は直してよい。トップに架空案件の注記（`c-notice`）を置く
