# 開発への参加

不具合の報告と改善の提案は [Issues](https://github.com/queria-io/places-search/issues) で受け付けています。PR も歓迎します。

## API（`worker/`）

Node.js と pnpm を使います。

```bash
cd worker
pnpm install
pnpm test        # テスト。手元の小さな索引（test/fixture/）で動き、外に接続しない
pnpm typecheck
pnpm check       # oxlint と oxfmt
```

本物の索引で API を手元で動かすときは `pnpm dev` を実行します。`http://localhost:8787` で API が動きます。

```bash
pnpm dev
curl -G http://localhost:8787/v1/autocomplete --data-urlencode "q=しんじゅく"
```

手元の設定は、セルフホストと同じ `worker/wrangler.self-host.jsonc` です。索引は `https://data.queria.io/datasets/queria/places_search/` から HTTP の Range で読みます。data.queria.io の上限は IP アドレスごとに 1 分 300 回のファイルの読みです。手元ではジオコーダーを呼ばないので、住所の候補は返しません。

### デプロイ

Cloudflare の Workers Builds が、`main` に入った変更を `npx wrangler deploy` で本番（`queria-places-search`）にデプロイします。PR をマージすると本番に出ます。`main` 以外のブランチへの push では `npx wrangler versions upload` を実行し、本番に出さないバージョン（プレビューの URL）だけを作ります。どちらもルートは `worker/` で、ビルドのコマンドはありません。

Worker は索引を `refs/heads/main` が指すバージョンから読むので、Sync（`.github/workflows/sync.yml`、Actions では Apply）で索引が新しくなってもデプロイは要りません。索引の列やファイルの分け方を変えるときは、索引の変更と Worker の変更を同じ PR に入れます。マージすると Worker はすぐにデプロイされますが、索引は Sync が終わるまで前のバージョンのままです。そのあいだも答えを返すには、Worker を前の索引と新しい索引の両方を読めるようにしてマージし、Sync が終わってから前の索引の読み方を消す PR を出します。

## データセット（直下）

索引は dbt で作ります（`models/`）。Python の部品のテストは `uv sync && uv run pytest` で実行します。`worker/test/fixture/` の小さな索引は `uv run python worker/test/make-fixture.py` で作り直します。

次のものは、片方だけ変えないでください。

- 正規化の規則: `places_search/fold.py` と `worker/src/fold.ts`。`cases/fold.json` に例を足して両方でテストします
- 表の列・並び・行グループ（`dbt_project.yml` と各モデルの ORDER BY）と、`worker/src/` の読み方
- 場所の ID（`models/main/mart/place.sql` の place_id）は利用者の手元に保存されます。作り方を変えないでください

## PR

- コミットメッセージは [Conventional Commits](https://www.conventionalcommits.org/ja/v1.0.0/) で書きます
- [DESIGN.md](DESIGN.md) の観点への影響を PR に書きます
