# compare

mfm.js のビルドと結果・速度を比べるための道具です。パッケージには含めません。

## 準備

### mfm-js 0.29.0 との比較

リポジトリのルートで、npm 公開版を依存パッケージごと `compare/refs/` (git 管理外) に用意します。既定の `base.mjs` は変更しません。

```sh
pnpm build
(cd compare && pnpm exec tsdown -c tsdown.config.ts)
ref=v029/node_modules/mfm-js/built/index
npm install --prefix compare/refs/v029 --ignore-scripts --no-save mfm-js@0.29.0
sed 's/nestBudget: input.length \* 20 + 1e3/nestBudget: globalThis.__mfmNestBudget ?? (input.length * 20 + 1e3)/' \
  "compare/refs/$ref.mjs" > "compare/refs/$ref.budget.mjs"

node compare/bench.mjs "base=./refs/$ref.mjs" alt=../built/index.mjs
node compare/footprint.mjs "base=./refs/$ref.mjs" alt=../built/index.mjs
node compare/stress.mjs "base=./refs/$ref.mjs" alt=../built/index.mjs
BASE="$ref" node compare/fuzz.mjs api 200000 1 40
BASE="$ref" node compare/fuzz.mjs budget 200000 1 40
```

最後のコマンドは、ネストの試行回数の数え方が異なるため、不一致を報告して終了コード 1 を返します。

### 任意の git ref との比較

比較対象の mfm.js を git の ref からビルドして `compare/refs/` に置きます (`refs/` は git 管理外)。

```sh
# compare/build-ref.sh <mfm.js の clone> <git ref> <名前>
compare/build-ref.sh ~/develop/mfm.js HEAD base

pnpm build                                        # mfm.alt.js 本体 (built/index.mjs)
(cd compare && pnpm exec tsdown -c tsdown.config.ts)   # 内部オプション付きのパーサ (refs/alt-internal.mjs)
```

`build-ref.sh` は `<名前>.mjs` のほかに `<名前>.budget.mjs` も作ります。これは nest budget (後述) を
`globalThis.__mfmNestBudget` で差し替えられるようにしたもので、`fuzz.mjs budget` が使います。

## スクリプト

| スクリプト | 内容 |
| --- | --- |
| `node compare/bench.mjs` | `parse` の所要時間を base と alt で比べる。`SIMPLE=1` で `parseSimple`。引数 `名前=パス ...` で対象を変えられる (例: `node compare/bench.mjs base=./refs/base.mjs other=./refs/other.mjs alt=../built/index.mjs`) |
| `node compare/fuzz.mjs api [件数] [seed] [最大トークン数]` | ランダム入力で `parse` / `parseSimple` / `toString` の結果が base と一致するか調べる |
| `node compare/fuzz.mjs budget [件数] [seed] [最大トークン数]` | nest budget を小さくして、ネストを途中で打ち切る経路でも結果が一致するか調べる |
| `node compare/footprint.mjs` | ライブラリが持ち続けるメモリ (import 後、初回 parse 後、全絵文字を読んだ後) を別プロセスで測る |
| `node compare/stress.mjs` | 細工した入力 (同じ記号の繰り返しなど) で、入力長に対して時間が跳ね上がらないことと、結果の一致を調べる |

- fuzz の比較対象は環境変数 `BASE` (refs 内の名前) で変えられます。既定は `base`。
- fuzz の乱数は mulberry32 です。件数とあわせて「異なる入力の数」を表示するので、報告にはそちらを使ってください。
- `pnpm vitest` に含まれる `test/compat.ts` は、`refs/base.mjs` と `refs/base.budget.mjs` があるときだけ同じ比較を少量 (各 3 万件) 実行します。

## nest budget について

mfm.js は細工された入力で時間が爆発しないよう、ネストの試行回数に上限 (入力長 × 20 + 1000) を持っています。
通常の入力では使い切りませんが、使い切ると以降はネストせず文字として読むので、結果が変わります。
mfm-js 0.29.0 と mfm.alt.js では、ネスト内の平文をまとめて読むときに消費する回数が異なります。
`fuzz.mjs budget` は上限を入力ごとに小さな値へ差し替えて、この一致を確かめます。
