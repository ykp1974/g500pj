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
- リモート操作は2通り: Windows からのリモートデスクトップ（GNOME 画面、RDP 3389）と Chrome Remote Desktop（Xfce、仮想ディスプレイ `:20`）
  - GNOME 画面の共有: 右上メニューのカメラアイコンで撮影 → `~/ピクチャ/Screenshots/` に保存してもらい Claude が読む（RDP では PrtSc が Windows 側に取られる）
  - CRD 画面の確認は `DISPLAY=:20 XAUTHORITY=~/.Xauthority ffmpeg -f x11grab -i :20 -frames:v 1 out.png` で撮れる
- ストレージ: HDD（ST500LM012、500GB、回転式）※2026-12-11 確認。書き込みが遅いので重い処理は控えめに

## 稼働中のサービス（2026-12-11 時点）
| サービス | コンテナ | ポート | 備考 |
|---|---|---|---|
| n8n | n8n-n8n-1 | 5678 | compose プロジェクト名 `n8n`、本体 `/home/yoshio/n8n/compose.yml`（控え: `n8n/compose.yml`）、TZ=Asia/Tokyo |
| （ワークフロー）毎朝AIニュース→LINE | n8n 内 | - | 毎朝 9:25、控え: `n8n/workflows/morning-ai-news-line.json` |
| freellmapi | (ghcr.io/tashfeenahmed/freellmapi) | 3001 | OpenAI 互換（`/v1`）。n8n からは OpenAI 認証情報の Base URL を `http://192.168.11.8:3001/v1` にして利用（`localhost` はコンテナ自身を指すので不可。IP は DHCP で変わりうる → 将来 `extra_hosts: host.docker.internal:host-gateway` に切替予定） |

## 方針
- 目標: n8n で初心者向けの自動化を作り、便利さを実感する
- 最初のワークフロー: 毎朝 9:25 に AI ニュースを LINE 通知（Schedule → RSS（ITmedia AI+）→ 上位5件を整形 → LINE push）
- 当面避けるもの: Google 系 OAuth 連携、外部公開（Webhook 受信・トンネル）
- 常時稼働は本格運用が決まってから。それまでは手動でスリープしてよい（スリープ中の Schedule 実行は飛ばされ、後から実行されない）
  - 常時稼働に切り替えるとき: `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target`（戻すときは unmask）

## 未決事項
- [x] 通知先 → LINE（Messaging API のプッシュ送信。Webhook 受信は使わない）
- [ ] 常時稼働時のバッテリーの扱い（現状: AC接続時は自動サスペンドなし、バッテリー時は15分でサスペンド）
- [ ] フタ閉じ・スリープ対策: 本格運用が決まるまで保留（上の「方針」参照）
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
- 2026-12-12: 12/12 9:25 の通知が来なかった原因は手動スリープ（00:06〜10:21）。本格運用が決まるまではスリープを許容し、スリープ禁止は保留
- 2026-12-12: n8n から FreeLLMAPI（OpenAI 互換）を利用できることを確認（Basic LLM Chain + OpenAI Chat Model）
