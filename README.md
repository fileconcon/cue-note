# 🎱 Cue Note

ビリヤード練習を記録するシンプルなアプリ。スマホからサッと入力できる。

記録する内容：
- 練習した日と時間
- 練習メニューと結果
- 気づき・メモ

## 技術構成

- **Streamlit**（UI）
- **Supabase**（データ保存・無料DB）

## ローカルで動かす

```bash
pip install -r requirements.txt
streamlit run app.py
```

`.streamlit/secrets.toml` にSupabaseの接続情報が必要（このファイルはGit管理外）。

## ネット公開（Streamlit Community Cloud）

1. このフォルダをGitHubリポジトリにpush
2. https://share.streamlit.io でリポジトリを連携
3. アプリの Settings → Secrets に以下を登録：
   ```toml
   [supabase]
   url = "https://xxxx.supabase.co"
   key = "（Supabaseのanonキー / JWT形式 eyJ... ）"
   ```
   ※ supabase-py は新形式の publishable キーを受け付けないため、旧来の anon キー（`eyJ...` で始まるJWT）を使う。
4. 発行されたURLをスマホのホーム画面に追加するとアプリ風に使える

## Supabaseテーブル

`practice_logs`

| カラム | 型 |
|--------|-----|
| id | bigint (PK) |
| practice_date | date |
| duration_min | int |
| menu | text |
| result | text |
| memo | text |
| created_at | timestamptz |

## AI要約（直近90日）の設定

記録画面で種目を選ぶと出る「🧠 直近90日を要約」ボタンは、`functions/api/summarize.js`（Cloudflare Pages Function）経由でClaude APIを呼ぶ。
キーを設定するまでは自動で「端末内集計」に切り替わるので、設定しなくてもアプリは動く。

1. [console.anthropic.com](https://console.anthropic.com/) でAPIキーを発行し、**月額の利用上限（Spend limit）を先に設定**する（例: 5ドル）
2. Cloudflare Pages → このプロジェクト → Settings → Variables and Secrets → `ANTHROPIC_API_KEY` を **Secret** で追加（Production）
3. Deployments から再デプロイ（変数の追加・変更は再デプロイで反映）
4. 任意: `ANTHROPIC_MODEL` でモデルを変更（既定は `claude-haiku-4-5-20251001`）

送信されるのは選んだ種目の直近90日分のメモ（最大40件・1件300字まで）だけ。通信できない・8秒以内に返らない場合は端末内集計を表示する。
濫用対策の足切り（同一サイト以外のOrigin拒否・専用ヘッダ必須・入力サイズ上限）は入れているが、
URLを知っていれば直接叩けるので、**Anthropic側の利用上限が実質の安全装置**。気になる場合はCloudflareのRate limitingルールを `/api/summarize` に追加する。
