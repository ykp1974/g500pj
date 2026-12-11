# 作業ログ

## 2026-12-11
- n8n（5678）と freellmapi（3001）が稼働中なのを確認
- 共有用リポジトリ g500pj を用意
- n8n の compose 設定を確認（`/home/yoshio/n8n/compose.yml`）
  - TZ / GENERIC_TIMEZONE = Asia/Tokyo（設定済み、変更不要）
  - N8N_SECURE_COOKIE=false（LAN 内 http 用）、イメージはタグ指定なし（latest）
  - 秘密情報なしのため `n8n/compose.yml` に控えをコピー
- 気づき: `docker` は `!` 実行だと sudo のパスワードが入力できない → 別ターミナルで実行が必要
- GitHub 連携: gh で ykp1974 にログイン、`gh auth setup-git` で push 可能に。作者情報はリポジトリ限定で noreply アドレスを設定
- yoshio を docker グループに追加（`usermod -aG docker yoshio`）。再ログインは後ほど → 反映確認が残り
- ストレージ確認: `lsblk` で ROTA=1 → HDD（ST500LM012 500GB）
- 電源設定確認: GNOME は AC 時サスペンドなし／バッテリー時15分でサスペンド。フタ閉じは logind 既定（サスペンド）のまま
- docker グループの反映確認は帰宅後の再起動時に実施予定
- 通知先を LINE（Messaging API）に決定
