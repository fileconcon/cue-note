# cue-note — Claude 向けプロジェクト知識

ビリヤード練習の記録（日付・時間・種目・スコア・コンディション・気づきメモ）を、スマホからサッと入れるための単一HTMLのPWA。俊光さん個人の練習ログ。**`sapporo-billiards`（対戦スコア管理アプリ）とは別物。混同しない。**（あちらは複数人の対戦記録、こちらは一人の練習日誌）

さらに `cue-note-offline`（同系のオフライン版と思われる）とも別物。本プロジェクトはCloudflare Pages上のオンラインPWA。

## 構成（直下のみ・単一HTML）

- `index.html` — すべてのUIとロジック（約1,789行）。CSS変数でダーク基調。Supabase-JS v2 を jsDelivr から読み込み、`poollog` テーブルに直接読み書き
- `sw.js` — PWA用 Service Worker。同一オリジンはネット優先＋失敗時キャッシュ、別オリジン（Supabase/CDN）は素通し。キャッシュ名 `poollog-v1`
- `manifest.webmanifest`, `icons/` — PWA用（アイコンは 192/512/maskable-512/apple-touch 180/favicon-32）
- `gen_icons.py` — アイコンを再生成するだけのワンショットスクリプト（Pillow 使用）。8ボール＋キューを描く。**本番ビルドでは実行されない。手元でアイコンを作り直したいときだけ使う**
- `.streamlit/secrets.toml` — **歴史的な残骸**。かつてStreamlit版だった頃のSupabase接続情報。`.gitignore` 済みでGitHubには無い。現行PWAからは参照されない。消してもよいが残っていても害は無い
- `.venv/` — Mac上の Pillow 用 Python 仮想環境。`.gitignore` 済み。**シンボリックリンクを含むため Cloudflare ビルドに混入させると壊れる**（.gitignore にその旨コメントあり）
- `README.md` — **内容がStreamlit前提のまま古い**。現行は単一HTMLのPWAなので実態と乖離している。参照しないか、更新するなら全面書き直し
- `_redirects` — Cloudflare Pages 用。`/CLAUDE.md`, `/HANDOVER*`, `/README*` をトップに302（公開サイトに知識ドキュメントを晒さない）

## 外部サービス

- **GitHub**: `git@github.com:fileconcon/cue-note.git`（main にpush）
- **Cloudflare Pages**: リポジトリの main を自動デプロイ。静的配信＋Pages Functions（`functions/api/*`）同居
- **Supabase**: テーブル名は **`poollog`**（README に `practice_logs` と書いてあるが実態は違う。index.html の `const TABLE="poollog"` が正）。URL／anonキー（JWT形式 `eyJ...`）の**値はindex.htmlに直書き**。RLSで守る前提。**CLAUDE.md には値を書かない**
- **外部CDN**: `@supabase/supabase-js@2`（jsDelivr）、Google Fonts（Oswald / DM Mono）

## 動作確認

```bash
cd ~/projects/cue-note && python3 -m http.server 8703
# ブラウザで http://localhost:8703/
```

## 作業の決まりごと

- **単一HTML 1ファイル構成を維持**。ビルド工程・モジュール分割は入れない（`sapporo-billiards` と同方針）
- **テーブル名は `poollog`**。新しくカラム・テーブル参照を足すときに `practice_logs` と書き間違えない（README が罠）
- **Supabase anonキー／URLの値はドキュメントに書かない**。index.html に直書きしているのは RLS で守っている前提だから
- **メモ・種目名は必ずエスケープしてから `innerHTML` に入れる**（sapporo-billiards で経験したXSS事故を繰り返さない）
- **Service Worker のキャッシュに注意**（sapporo-billiards と同じ注意点）。同一オリジンGETを全部キャッシュする実装なので、ローカル検証で「直したはずなのに古い」が起きやすい。DevToolsでSWとキャッシュを消す：
  ```js
  for (const r of await navigator.serviceWorker.getRegistrations()) await r.unregister();
  for (const n of await caches.keys()) await caches.delete(n);
  ```
- コミットメッセージは日本語の短い1行

## ハマりどころ

- **README の内容が古い**（Streamlit前提・テーブル名 `practice_logs`）。実態は PWA・テーブル `poollog`。README を信じて作業すると迷子になる
- **`.venv/` を間違ってコミットすると Cloudflare のビルドが壊れる**（.gitignore のコメントに明記）。`gen_icons.py` を触るついでに `git add .` しない
- **supabase-py は新形式のpublishableキーを受け付けない**（旧 anon JWT が必要）という注意が歴史的に残っているが、これは消したStreamlit時代の話。現行PWAは supabase-js を使っているので関係ない

## 公開サイトから中身を見せない

- このリポジトリは Cloudflare Pages で**ソースをそのまま配信**している。直下の `.md` ファイルは公開URLから直接読める状態になりうる
- `_redirects` で `/CLAUDE.md`, `/HANDOVER*`, `/README*` をトップに302リダイレクトしている。**`.md` を追加するときは `_redirects` にも追記**する
- 注意：`_redirects` は Pages Functions 配下（`/api/*`）には効かない。現状 `.md` を返す Function は無いので問題ないが、今後 Function を追加するときは応答内容に知識ドキュメントを混ぜない
- Cloudflare Pages の `_redirects` は 404 を返せない（301/302/303/307/308 のみ）。302 でトップに飛ばす方式で統一

## Windows に移ったあとの注意

- **`.venv/` は Mac 固有**（シンボリックリンクを含むPython仮想環境）。Windows では**作り直す**：`py -m venv .venv && .venv\Scripts\activate && pip install Pillow`
- `gen_icons.py` の `FONT_PATH = "/System/Library/Fonts/Helvetica.ttc"` は Mac 専用パス。Windows で実行するなら Windows の TTF（例：`C:\Windows\Fonts\arial.ttf`）に書き換える。**そもそも頻繁に使わないので、必要になったときに直せばよい**
- 動作確認の `python3 -m http.server 8703` は Windows なら `py -m http.server 8703`
- `curl` は PowerShell / git bash のどちらでも使える
- `.streamlit/secrets.toml` は Mac 側にしか無い。Windows に持っていく価値は低い（現行PWAは使わない）
- Service Worker を解除する JavaScript スニペットはブラウザのDevToolsで実行するので OS 非依存

## 未対応・保留

- README が古い（要全面書き直し、または削除）
- `.streamlit/` フォルダが残骸として残っている（整理の判断）
- Supabase anonキーが index.html に直書き（RLS 前提）。キー漏洩時のローテ手順は未整備

## Mac側で作業（2026-12-20）

- **やったこと**：「気づきの台」（claude.ai のページ）へのリンクを index.html に2つ追加。ヘッダー右上の「試合」（`#match` 付きで試合モードが直接開く）と、履歴 → 気づきタブの「気づきの台で眺める」
- **決めたこと**：リンクはオンライン版だけ。「気づきの台」はオンライン版の `poollog` を読むページなので、記録が別の cue-note-offline には入れない
- **前提**：リンク先は俊光さんだけが開ける設定。スマホ側で Claude へのログインが必要
- **削除**：種目を選んだときの「直近90日を要約」（AI要約と端末内集計）。俊光さんの判断で「意味がない」ため。中継用の `functions/api/summarize.js` も削除し、Pages Functions と Anthropic API は使わなくなった
- **変更**：種目を選ぶと、タイマーの「開始」ボタンが画面中央に来るまで自動でスクロールする（`jumpToStart`）
- **残り**：iPhone実機での確認（リンクの開き方、球を撞く操作とスクロールの干渉）
