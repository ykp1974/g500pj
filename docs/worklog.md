# 作業ログ

## 2026-12-11
- n8n（5678）と freellmapi（3001）が稼働中なのを確認
- 共有用リポジトリ g500pj を用意
- n8n の compose 設定を確認（`/home/yoshio/n8n/compose.yml`）
  - TZ / GENERIC_TIMEZONE = Asia/Tokyo（設定済み、変更不要）
  - N8N_SECURE_COOKIE=false（LAN 内 http 用）、イメージはタグ指定なし（latest）
  - 秘密情報なしのため `n8n/compose.yml` に控えをコピー
- 気づき: `docker` は `!` 実行だと sudo のパスワードが入力できない → 別ターミナルで実行が必要
