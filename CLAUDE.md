# g500pj

Lenovo G500 を Docker ベースの自動化ハブにするプロジェクト。
このファイルは Claude（G500 上の CLI と claude.ai のプロジェクト）が共通で読む「前提メモ」。
決まったことはここに追記し、git で push / pull して両方の前提をそろえる。

## 返答のルール
- 日本語で答える。初心者向けに、コマンドは1つずつ意味を添える。
- 破壊的な操作（コンテナ削除、ボリューム削除、`docker compose down -v` など）は実行前に必ず確認を取る。
- 秘密情報（パスワード、APIキー、トークン、`.env` の中身）はコミットしない・表示しない。

## マシン
- Lenovo G500（2013年）、メモリ 10GB、Ubuntu
- ホスト名: g500u、ユーザー: yoshio
- Docker 導入済み。2026-12-11 に docker グループへ追加済み（再ログイン後に sudo 不要になる予定、未確認）
- リモート操作は Chrome Remote Desktop（仮想ディスプレイ `:20`）。画面確認は `DISPLAY=:20 XAUTHORITY=~/.Xauthority ffmpeg -f x11grab -i :20 -frames:v 1 out.png` で撮れる
- ストレージ: HDD（ST500LM012、500GB、回転式）※2026-12-11 確認。書き込みが遅いので重い処理は控えめに

## 稼働中のサービス（2026-12-11 時点）
| サービス | コンテナ | ポート | 備考 |
|---|---|---|---|
| n8n | n8n-n8n-1 | 5678 | compose プロジェクト名 `n8n`、本体 `/home/yoshio/n8n/compose.yml`（控え: `n8n/compose.yml`）、TZ=Asia/Tokyo |
| （ワークフロー）毎朝AIニュース→LINE | n8n 内 | - | 毎朝 9:25、控え: `n8n/workflows/morning-ai-news-line.json` |
| freellmapi | (ghcr.io/tashfeenahmed/freellmapi) | 3001 | |

## 方針
- 目標: n8n で初心者向けの自動化を作り、便利さを実感する
- 最初のワークフロー: 毎朝 9:25 に AI ニュースを LINE 通知（Schedule → RSS（ITmedia AI+）→ 上位5件を整形 → LINE push）
- 当面避けるもの: Google 系 OAuth 連携、外部公開（Webhook 受信・トンネル）
- ノートPC常時稼働のため、サスペンド・フタ閉じ時は「何もしない」設定にする

## 未決事項
- [x] 通知先 → LINE（Messaging API のプッシュ送信。Webhook 受信は使わない）
- [ ] 常時稼働時のバッテリーの扱い（現状: AC接続時は自動サスペンドなし、バッテリー時は15分でサスペンド）
- [ ] フタ閉じ時の動作: 現状は既定（サスペンド）→ logind で ignore にする（sudo 必要、帰宅後の再起動に合わせて）
- [ ] n8n_data のバックアップ方法
- [x] ストレージが HDD か SSD か → HDD
- [ ] docker グループ: 追加済み → 再ログイン後に `docker ps` が sudo なしで動くか確認

## リポジトリ構成
- `CLAUDE.md` … このファイル（共通の前提）
- `docs/` … 引き継ぎメモ、作業ログ
- `n8n/` … compose ファイル（秘密情報は除く）、ワークフローの JSON エクスポート

## 決定ログ
- 2026-12-11: Claude CLI とプロジェクトの共有用にこのリポジトリ（g500pj）を作成
- 2026-12-11: n8n の TZ / GENERIC_TIMEZONE が Asia/Tokyo で設定済みと確認。compose に秘密情報なし → リポジトリに控えを保存
- 2026-12-11: 通知先を LINE に決定。Messaging API の push（`https://api.line.me/v2/bot/message/push`）を n8n の HTTP Request から呼ぶ。チャネルアクセストークンは n8n の認証情報に保存し、リポジトリには置かない
- 2026-12-11: ストレージは HDD と確認
- 2026-12-11: ニュース元は ITmedia AI+（`https://rss.itmedia.co.jp/rss/2.0/aiplus.xml`）、通知は毎朝 9:25 に決定
