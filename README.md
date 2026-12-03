# Queria Places Search

日本の地名（都道府県・市区町村・町字）、駅、施設を、入力の途中から引く API です。合併などで無くなった旧市町村は検索の候補に出さず、`/v1/places/{id}` でだけ引けます。地図の検索欄の候補と、座標の周りの場所（最寄りの駅・避難場所など）を返します。

このリポジトリは、Queria が運用する API（places-search.queria.io）のソースです。自分の Cloudflare アカウントで同じ API を動かすこともできます（[セルフホスト](#セルフホスト)）。

- API の説明: https://places-search.queria.io/docs
- API 仕様（OpenAPI）: https://places-search.queria.io/openapi.json
- 設計方針: [DESIGN.md](DESIGN.md)

```bash
curl -s -G https://places-search.queria.io/v1/autocomplete --data-urlencode "q=しんじゅく" \
  -H "Authorization: Bearer $QUERIA_API_KEY"
curl -s "https://places-search.queria.io/v1/nearby?lat=35.6812&lng=139.7671&radius=1000&type=train_station&key=$QUERIA_API_KEY"
```

| パス | 内容 |
| --- | --- |
| `GET /v1/autocomplete` | 入力の途中から候補を返す。ひらがなの読み、表記の揺れ（ヶとケ、全角と半角、長音）、名前の 2 語目以降（「附属病院」「新宿南口」）からも引く。住所の途中（「千代田区紀尾井町1」）は [Queria Geocoder](https://github.com/queria-io/geocoder) の `/v1/autocomplete` で引いて後ろに足す。`lat`・`lng` を渡すと近い候補を先に並べる |
| `GET /v1/search` | `/v1/autocomplete` と同じ索引で引く。`lat`・`lng` を渡すと近さを強く効かせて並べる（「病院」「公園」を地図の中心の近くから） |
| `GET /v1/nearby` | 座標の周りの場所を近い順に返す。`type` で種類を絞る |
| `GET /v1/types` | 場所の種類（`type`）の一覧と表示名を返す。一覧は [`reference/types.json`](reference/types.json) |
| `GET /v1/places/{place_id}` | ID から場所の詳細（読み・地方公共団体コード・路線・出典）を返す |
| `POST /v1/places/batch` | ID から詳細を 100 件までまとめて返す |

住所の途中入力（番地まで）は [Queria Geocoder](https://github.com/queria-io/geocoder) の `/v1/autocomplete` が扱います。

## 利用条件

- API キーを `key` のクエリか `Authorization: Bearer` で渡します。キーは [queria.io](https://queria.io/settings/developer-keys) でログインして発行します。ブラウザから呼ぶときは、呼び出し元の Origin をキーに登録します
- 呼び出しの回数の上限は、無料のキーが 1 分に 300 回・1 日 5 万回、Pro のキーが 1 分に 3,000 回です。キーなしでも IP アドレスごとに 1 分に 10 回・1 日 100 回まで試せます。超えると 429 を返します
- 無効なキーは 401、止めたキーと登録していない Origin からの呼び出しは 403 を返します
- 無料のキーで結果を公開するときは、レスポンスの `source.attribution` に入っている出典も表示してください

## 場所の ID

`place_id` は保存して後から `/v1/places/{place_id}` で引けます。

- ID は UUID です。Overture の施設は Overture の GERS ID をそのまま使います
- ほかの場所は、国・出典の種類・出典のコードをつないだ文字列から UUID v5 で作ります（`jp-pref-13`、`jp-city-131041`、`jp-town-131041-0024`、`jp-station-<駅のグループコード>`、`jp-school-<学校コード>`、`jp-evacuation-<共通 ID>`、`jp-medical_net-<医療情報ネットの ID>`、`jp-care-<介護保険事業所番号>`、`jp-disability-<障害福祉サービス等事業所番号>`、`jp-former-<歴史的行政区域の ID>`）。名前空間は `2793c141-cbcf-5565-9130-086d989b3960` です
- コードの無い公共施設、医療情報ネットに載っていない医療機関（国土数値情報）、介護・障害福祉サービスの事業所の一覧に載らない福祉施設（保育所・児童館など）は、市区町村コードと、名前と一覧の住所のハッシュを出典のコードにします。バス停・湖沼は、種類・市区町村コード・名前から作り、同じ市区町村の同じ名前（上りと下りのバス停など）は 1 件にまとめます
- 出典の種類とコードは、`/v1/places/{place_id}` の `source_type`・`source_id` で返します
- UUID にする前の ID（`station-003766`、`poi-<Overture の ID>` など）も `/v1/places/{place_id}` と `/v1/places/batch` で引けます。レスポンスの `place_id` は UUID の ID です
- データを作り直しても、同じ場所は同じ ID になります。出典のコードが変わる（名前の変更、合併、駅コードの振り直しなど）と ID も変わり、古い ID は 404 になります。ID と一緒に名前と座標も保存してください

## API の互換性

API のバージョンは仕様書の `info.version` に出しています（今は `0.1.0`）。1.0.0 より前は互換性を約束しません。互換性の決まりは [Queria Geocoder](https://github.com/queria-io/geocoder#api-の互換性) と同じです。候補とその順は、データの毎月の更新と並べ方の改善で変わります。結果に使ったデータのバージョンは `source.version` に出します。

## セルフホスト

自分の Cloudflare アカウントの Worker として、同じ API を動かせます。Node.js と pnpm を使います。

```bash
cd worker
pnpm install
npx wrangler login
pnpm self-host
```

`https://places-search.<アカウントのサブドメイン>.workers.dev` で API が動きます。設定は [`worker/wrangler.self-host.jsonc`](worker/wrangler.self-host.jsonc) にあります。

- 索引は Queria が公開しているデータセット（`https://data.queria.io/datasets/queria/places_search/`）から HTTP の Range で読みます。データのコピーもバケットも要りません。Queria の毎月の更新にそのまま追従します
- 住所の候補は Queria Geocoder が返します。同じアカウントに [Queria Geocoder をセルフホスト](https://github.com/queria-io/geocoder#セルフホスト)し、設定の `services` のコメントを外してデプロイし直すと、住所の候補も返します。設定しないときは住所の候補を返しません
- data.queria.io の上限は IP アドレスごとに 1 分 300 回のデータファイルの読みです。足りないときは、Queria の API トークン（`qk_`）を secret の `QUERIA_TOKEN` に入れます（`npx wrangler secret put QUERIA_TOKEN -c wrangler.self-host.jsonc`）。上限がトークンごとに 1 分 3,000 回になります
- API キーの照合と回数の上限は付けていません。外に公開するときは、Cloudflare の WAF のレート制限などで上限をかけます

## 構成

- 直下: Worker が読む索引を作る dbt のデータセット（Queria の `places_search`）。Queria の公開データセットを読み、毎月 `.github/workflows/sync.yml` が作り直します
- `worker/`: Cloudflare Workers の API。FDL の `refs/heads/main` が指すバージョンの Parquet を、data.queria.io から HTTP の Range で読みます

```bash
# データセット
uv sync
uv run pytest
scripts/build.sh            # dbt で作って fdl commit

# API
cd worker
pnpm install
pnpm test
pnpm typecheck
pnpm check
```

`worker/test/fixture/` の小さな索引は `uv run python worker/test/make-fixture.py` で作り直します。

開発への参加の手順（テストの実行、手元で API を動かす方法）は [CONTRIBUTING.md](CONTRIBUTING.md) にあります。

## ライセンス

コードは MIT License です。データの利用条件は各出典に従います。
