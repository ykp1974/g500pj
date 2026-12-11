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
- LINE Messaging API: 公式アカウント作成 → Messaging API 有効化 → ユーザーID・長期トークン取得 → 友だち追加
  - つまずき: Developers の「チャネル」は Messaging API を有効化するまで出ない／チャネルは「コンソール」→プロバイダー内にある
- n8n で手動トリガー → HTTP Request（Header Auth: `Authorization` / `Bearer <token>`）でテスト通知成功
  - つまずき1: 初回は DNS エラー → 再実行で解消（一時的）
  - つまずき2: 401「Authorization header required」→ `Bearer` 後の半角スペースを手入力し直したら解消（コピペした空白が不正だった）
- ワークフロー「毎朝AIニュース→LINE」完成・Published（Schedule 9:25 → RSS Read → Limit 5 → Code で整形 → HTTP Request で LINE push）
  - つまずき: HTTP Request が Code ではなく Limit から直接つながっていて `$json.text` が空 → JSON 不正エラー。線をつなぎ直して解消
  - n8n の新しい版では「Active」ではなく「Publish」、「Download」ではなく「Export JSON」
  - 控えを `n8n/workflows/morning-ai-news-line.json` に保存（LINE ユーザーID は `YOUR_LINE_USER_ID` に置換、トークンは含まれない）

