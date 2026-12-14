# mfm.alt.js

[mfm-js](https://github.com/misskey-dev/mfm.js) 0.29.0 との互換性を目指して、ゼロから書いた MFM パーサです。

- 公開 API (`parse` / `parseSimple` / `toString` / `inspect` / `extract`、ノード型、ノード生成関数) は mfm-js 0.29.0 と同じです。
- どんな入力でも mfm-js と同じ構文木を返すことを目標にしています (確認方法は「互換性の確認」を参照)。
- 手元で測定した 10 種類の入力では、`parse` は mfm-js 0.29.0 の 1.2〜7.6 倍の速度でした。複数の MFM 構文を含むノート (`typical`) では約 3.8 倍です ([速度](#速度))。

mfm-js の構文定義 (どの文字列がどのノードになるか) はそのまま踏襲し、実装だけを別物にしています。

## 使い方

mfm-js と同じです。

```ts
import * as mfm from '@tiramiss-community/mfm.alt.js';

const nodes = mfm.parse('**Hello** $[tada world] :emoji: #tag');
const text = mfm.toString(nodes);
```

公開パッケージ名は `@tiramiss-community/mfm.alt.js` です。
既存のプロジェクトでは、npm alias で `mfm-js` をこのパッケージに向ければ import を書き換えずに差し替えられます。

```sh
pnpm add mfm-js@npm:@tiramiss-community/mfm.alt.js
```

## 設計

mfm-js 0.29.0 と mfm.alt.js は、どちらも平文をまとめて読み進め、先頭文字から試す構文を絞り込みます。
mfm-js は小さなパーサを組み合わせるパーサコンビネータを使い、mfm.alt.js は手書きの再帰下降パーサで構文ごとの処理を直接呼び出します。

| | mfm-js 0.29.0 | mfm.alt.js |
| --- | --- | --- |
| 構文の表現 | `seq` / `alt` / `many` などの組み合わせ | 構文ごとに 1 関数 ([src/parser/](src/parser/)) |
| 解析結果の受け渡し | 成功時に位置と値を含むオブジェクトを返す | 読み終えた位置を返し、ノードは共有の状態 `state.node` に置く |
| テキスト | 平文のまとまりを文字列として扱い、隣接するテキストを結合 | 入力上の範囲 (開始・終了位置) で持ち、ノードの手前でまとめて `slice` する |
| 次に試す構文の決め方 | 先頭文字ごとに候補リストを作って再利用 | 文字種の表 (`Uint8Array`) と `switch` |
| Unicode 絵文字 | `mayStartEmojiAt` で候補を絞って正規表現で照合 | 正規表現をトライ木に変換して辿る ([src/emoji/](src/emoji/)) |

### ファイル構成

| ファイル | 内容 |
| --- | --- |
| [src/parser/](src/parser/) | パーサ本体。入口は [index.ts](src/parser/index.ts) の `fullParser` / `simpleParser` |
| 　[state.ts](src/parser/state.ts) | 構文の関数どうしで共有する解析中の状態 (`state`) |
| 　[chars.ts](src/parser/chars.ts) | 文字コードと文字種の表 |
| 　[memo.ts](src/parser/memo.ts) | 細工された入力で時間が爆発しないための、入力ごとのメモ |
| 　[helpers.ts](src/parser/helpers.ts) | 改行・行頭行末・nest budget・平文の連続の読み飛ばし |
| 　[sequence.ts](src/parser/sequence.ts) | 項目の並び (入力全体、インライン構文の中身、`<center>` とリンクのラベル) |
| 　[dispatch.ts](src/parser/dispatch.ts) | 位置の文字から試す構文を選ぶ (順番は mfm-js と同じ) |
| 　[block.ts](src/parser/block.ts) | ブロック構文: 引用、コードブロック、数式ブロック、center、検索 |
| 　[inline.ts](src/parser/inline.ts) | インライン構文: 絵文字、太字・斜体、plain、fn、インラインコード、数式 |
| 　[link.ts](src/parser/link.ts) | 参照系のインライン構文: メンション、ハッシュタグ、URL、リンク |
| [src/emoji/](src/emoji/) | Unicode 絵文字のマッチャ。入口は [index.ts](src/emoji/index.ts) |
| 　[regexp.ts](src/emoji/regexp.ts) | `emojiRegex` のソースを読む (使われている構文の範囲だけ) |
| 　[trie.ts](src/emoji/trie.ts) | 読んだ正規表現からトライ木を作り、入力と照合する |
| [src/node.ts](src/node.ts) | ノードの型と生成関数 (mfm-js と同じ形) |
| [src/stringify.ts](src/stringify.ts) | 構文木 → MFM 文字列 |
| [src/api.ts](src/api.ts), [src/index.ts](src/index.ts) | 公開 API |
| [test/](test/) | テスト。`parser.ts` と `api.ts` は mfm-js のテストスイートそのまま |
| [compare/](compare/) | mfm-js のビルドと結果・速度を比べる道具 ([compare/README.md](compare/README.md)) |

### 絵文字のマッチャ

mfm-js 0.29.0 は `@misskey-dev/emoji-data` の `mayStartEmojiAt` で絵文字が始まり得る位置を判定し、その位置で `emojiRegex` を実行します。この正規表現は数千の絵文字を表す巨大な選択 (`a|b|c|...`) です。
mfm.alt.js は依存先の `emojiRegex` のソースを読み、トライ木 (文字ごとに枝分かれする木) に変換して辿ります。絵文字の一覧を自前で持たないので、emoji-data を更新すればそのまま追従します。

- 正規表現は「最初にマッチした選択肢」を返します (最長一致ではありません)。トライ木の各終端に「正規表現がその文字列へ到達する順番」を持たせて、同じ結果を返すようにしています。
- 対応している構文は、`emojiRegex` が使っている範囲 (選択、グループ、文字クラス、`?`、1 文字の否定先読み) です。それ以外の構文が現れたら、トライ木を諦めて正規表現をそのまま使います (結果は同じで、速度だけ落ちます)。
- 木は入力が到達した節点から少しずつ作るので、初回のパースで全体の構築を待つ必要はありません。

### mfm-js の「nest budget」

mfm-js は細工された入力で時間が爆発しないよう、ネストの試行回数に上限 (入力長 × 20 + 1000) を持っています。通常の入力では使い切りませんが、使い切るとそれ以降はネストせず文字として読むので、結果に影響します。

ネスト内で平文をまとめて読むとき、mfm-js 0.29.0 は 1 回の試行で複数文字を消費できます。mfm.alt.js は読み飛ばした文字数分を上限から引くため、ネストを打ち切る位置が異なることがあります。
例えば内部の上限を 2 に設定して `**abcdef :a:**` を解析すると、mfm-js は `:a:` を絵文字コードとして、mfm.alt.js は平文として扱います。この上限は公開 API の `nestLimit` (ネストの深さ) とは別です。

## 互換性の確認

比較対象は npm 公開版の mfm-js 0.29.0 です。公開 API の比較では不一致は見つかりませんでした。内部の nest budget を小さくした場合には差があります。

| 確認 | 内容 | 結果 |
| --- | --- | --- |
| 本リポジトリに収録した mfm-js のテスト | `test/parser.ts` と `test/api.ts` | 222 件すべて成功 |
| 差分 fuzz (API) | `parse` / `parseSimple` / `toString` を比較 | 異なる入力 186,975 件で不一致 0 |
| 差分 fuzz (nest budget) | 内部の上限を小さくして打ち切り時の挙動を比較 | 異なる入力 187,020 件。重複を含む 20 万回の試行中 2,576 回で不一致 |
| 細工した入力 | 同じ記号の繰り返しなど 37 種 × 3 サイズで `parse` の結果を比較 | すべて一致 |
| 絵文字のマッチャ | `test/emoji.ts` で正規表現とトライ木の照合結果を比較 | 12 件すべて成功 |

差分 fuzz は各 20 万回、seed は 1、最大トークン数は 40 です。手順は [compare/README.md](compare/README.md) にあります。

### mfm-js と異なる点

- **ネストの試行回数** — [nest budget](#mfm-js-のnest-budget) の消費量が異なるため、上限に達する入力では構文木に差が出ることがあります。
- **深すぎるネストでのスタック溢れ** — Node.js v24.20.0 で `nestLimit` を 2,000 に設定し、`$[x ...]` を 1,000 段入れ子にすると、mfm-js は `RangeError` を投げ、mfm.alt.js は解析できました。スタックの上限は実行環境に依存します。
- **内部 API**: mfm-js の `src/internal` (コンビネータ) に相当するものはありません。公開 API だけが互換の対象です。
- **CLI**: mfm-js の `src/cli` (対話パーサ) は移植していません。

## 速度

`parse` 1 回あたりの時間 (µs、小さいほど速い) です。倍率は mfm-js 0.29.0 の所要時間を mfm.alt.js の所要時間で割った値です。

| 入力 | 文字数 | mfm-js 0.29.0 | mfm.alt.js | 倍率 |
| --- | ---: | ---: | ---: | ---: |
| plainJa (日本語の平文) | 150 | 0.97 | 0.57 | 1.70 倍 |
| plainEn (英語の平文) | 196 | 1.37 | 1.13 | 1.21 倍 |
| typical (複数の MFM 構文を含むノート) | 189 | 11.8 | 3.09 | 3.82 倍 |
| long (長文) | 4240 | 153.0 | 55.8 | 2.74 倍 |
| mfmArt (`$[...]` の入れ子) | 1860 | 128.7 | 35.7 | 3.61 倍 |
| emojiHeavy (絵文字のみ) | 840 | 41.5 | 16.2 | 2.56 倍 |
| codeBlock | 2809 | 13.7 | 10.7 | 1.28 倍 |
| centerArt (`<center>` 内に装飾) | 1158 | 64.4 | 15.1 | 4.26 倍 |
| quoteNested (引用の入れ子) | 410 | 108.5 | 14.3 | 7.59 倍 |
| digitsAndSymbols (数字と記号の多いログ風) | 850 | 41.3 | 20.1 | 2.05 倍 |

`typical` の測定には、次のノートを使いました。

```text
@alice@example.com おはよう！ :blobcat_wave: 今日の #misskey 開発メモ 🎉
**太字** と <i>斜体</i> と ~~取り消し~~
https://example.com/path?q=1 を見てね。
$[x2 でかい] $[spin.speed=2s 回る]
> 引用です
> 二行目
`inline code` 😀👍🏽
```

Node.js v24.20.0、Intel Core i7-14700K (コア固定) で、npm 公開版の mfm-js 0.29.0 と mfm.alt.js (`262f0ae`) を測定しました。
`@misskey-dev/emoji-data` はそれぞれ 17.1.0 と 17.0.6 です。
[compare/bench.mjs](compare/bench.mjs) は[各入力](compare/inputs.mjs)で 200 回ウォームアップし、9 ラウンドの最短時間を記録します。表はスクリプトを 3 回実行したときの中央値です。

### バンドルサイズ・メモリ・初回の解析時間

| | mfm-js 0.29.0 | mfm.alt.js |
| --- | ---: | ---: |
| ESM バンドル (未圧縮 / gzip) | 34.6 kB / 7.9 kB | 46.3 kB / 12.0 kB |
| GC 後のヒープ使用量の増加 | 477 KiB | 1,043 KiB |
| import 後の初回 `parse('hello 😀')` | 約 3.0 ms | 約 16.6 ms |

[compare/footprint.mjs](compare/footprint.mjs) で、import、初回の解析、emoji-data 17.0.6 の全絵文字を含む文字列の解析の各段階で、GC 後の `heapUsed` の増加量を測りました。表は各段階の 3 回の中央値を合計した値です。

初回の解析時間は別プロセスで 21 回測った中央値です。mfm.alt.js は絵文字を初めて照合するときに `emojiRegex` のソースを読み、トライ木の根を作ります。

## 開発

```sh
pnpm install
pnpm build     # built/ に出力
pnpm test      # vitest + tsd
pnpm tsc       # 型チェック
pnpm lint      # oxlint
```

PRの作成・更新とmainへのpush時に、GitHub Actionsでビルド・型チェック・lint・テストと
`npm pack --dry-run` を実行します。`compare/refs` を必要とする差分fuzzテストは、
参照ビルドのないCIではスキップされます。

## リリース

### 初期設定

バージョン更新PRは標準の `GITHUB_TOKEN`、npm公開は
[Trusted Publishing (OIDC)](https://docs.npmjs.com/trusted-publishers/) を使用します。
PATや `NPM_TOKEN` の登録は不要です。

1. GitHubのSettings → Actions → General → Workflow permissionsで
   「Allow GitHub Actions to create and approve pull requests」を有効にします。
   組織の設定で禁止されている場合は、組織側でも許可してください。
2. npmの公開者に `@tiramiss-community` スコープへの公開権限を付与し、2FAを有効にします。
   パッケージが未公開の場合は、先に下記の「初回公開」を行ってください。
3. npmのパッケージ設定でTrusted PublisherとしてGitHub Actionsを登録します。

| 項目 | 値 |
| --- | --- |
| Organization or user | `tiramiss-community` |
| Repository | `mfm.alt.js` |
| Workflow filename | `publish.yml` |
| Environment | 空欄 |
| Allowed actions | `npm publish` を許可 |

workflowはGitHub-hosted runnerとNode.js 24を使用します。
Trusted Publishingにはnpm 11.5.1以上が必要です。
新規のTrusted Publisher設定は2日以内に最初の公開を成功させないと失効するため、
次のCI公開の直前に登録してください。失効した場合は削除して登録し直します。
CI公開の成功後、npmのPublishing accessを
「Require two-factor authentication and disallow tokens」に設定できます。
移行前の `RELEASE_PR_TOKEN` / `NPM_TOKEN` Secretsは不要になります。

### 初回公開

Trusted Publisherの登録には、npm上にパッケージが存在する必要があります。
未公開の場合だけ、CIに成功したmainの初回バージョン (現在は `0.1.0`) を手元から公開します。

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm tsc
pnpm lint
pnpm test
npm login
npm publish --access public --tag latest --provenance=false
```

初回は対話認証と2FAを使用し、CI用のトークンは発行しません。
公開後に上記のTrusted Publisherを登録し、次のバージョンから通常の手順で公開します。
手元で公開したバージョンのGitHub Releaseを公開するとworkflowが同じ版の再公開に失敗するため、
通常の手順では新しいバージョンのReleaseを作成してください。

### 通常の手順

1. 公開パッケージに変更を加えるPRで `pnpm changeset` を実行します。
   patch / minor / major と変更内容を入力し、生成された `.changeset/*.md` をコミットします。
   CIやドキュメントだけの変更にはChangesetは不要です。
2. mainへマージすると、`Version Packages` workflowがバージョンとCHANGELOGを更新するPRを作成・更新します。
3. 更新PRの「Approve workflows to run」でCIの実行を承認し、CIと内容を確認してマージします。
   `GITHUB_TOKEN` で作成・更新されたPRのCIには書き込み権限を持つ人の承認が必要です
   ([GitHubの仕様](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs))。
   この時点ではnpmには公開されません。
4. マージ済みコミットを対象に、`package.json` のversionと一致する `v<version>` タグで
   GitHub Releaseを作成・公開します (例: `v0.1.1`)。
   CHANGELOGの該当バージョンをRelease本文に使用できます。
5. `Publish` workflowがタグのバージョンを確認し、ビルド・型チェック・lint・テストに
   成功した場合にnpmへprovenance付きで公開します。ドラフトの保存だけでは公開されません。

プレリリースはChangesetsの `pnpm changeset pre enter next` を使用してバージョンを管理し、
GitHub Releaseでも「Set as a pre-release」を選択してください。
正式版はnpmの `latest`、プレリリースは `next` タグへ公開されます。
Releaseのタグやプレリリース設定がpackage.jsonと一致しなければpublish前に失敗します。
同じバージョンは再公開できないため、公開後の変更には新しいChangesetを追加してください。

## ライセンス

MIT。mfm-js から持ってきたファイル (テストスイートなど) については [LICENSE](LICENSE) を参照してください。
