# Platform-Provided Behaviors — 5分解説スライド

Microsoft Edge Explainer
[*Platform-Provided Behaviors for Custom Elements*](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/PlatformProvidedBehaviors/explainer.md)
を 5 分で解説するための Marp スライドと、そのプレビュー環境。

- スライド本体: [`slide/slides.md`](./slide/slides.md)
- 元提案: WHATWG tracking issue [#12150](https://github.com/whatwg/html/issues/12150)

## 必要環境

| ツール | バージョン |
| --- | --- |
| Node.js | `>= 20.10.0` |
| pnpm | `>= 10.16.0` (`packageManager` で `10.33.4` を固定) |

pnpm のバージョンは [Corepack](https://nodejs.org/api/corepack.html) で固定するのを推奨します。

```sh
corepack enable
# package.json の `packageManager` フィールドを corepack が解釈し
# pnpm 10.33.4 が自動でアクティブになる
```

## セットアップ

このリポジトリは **`pnpm install` する前に セキュリティ設定を済ませた状態** でコミットされています。
`.npmrc` と `pnpm-workspace.yaml` を必ず先に確認してから install してください。

```sh
# 1. (初回のみ) Corepack を有効化して pnpm のバージョン固定を効かせる
corepack enable

# 2. セキュリティ設定を確認 (好みに応じて調整)
cat .npmrc
cat pnpm-workspace.yaml

# 3. 依存をインストール
pnpm install
```

## スクリプト

| コマンド | 用途 |
| --- | --- |
| `pnpm dev` | ローカルサーバーを立ち上げてブラウザで slide をライブプレビュー (`http://localhost:8080`) |
| `pnpm build:html` | `dist/slides.html` を生成 |
| `pnpm build:pdf` | `dist/slides.pdf` を生成 |
| `pnpm build:pptx` | `dist/slides.pptx` を生成 (PowerPoint で開ける) |
| `pnpm audit` | 既知の脆弱性をスキャン (moderate 以上で fail) |

PDF / PPTX 出力は内部で Chromium を起動します (Marp CLI が puppeteer-core 経由でシステム Chrome を呼び出します)。
ローカルに Chrome / Edge / Chromium が無い場合は `CHROME_PATH` 環境変数で明示してください。

## 有効化済みのセキュリティ設定

| 項目 | 設定箇所 | 内容 |
| --- | --- | --- |
| pnpm バージョン固定 | `package.json` `packageManager` | Corepack 経由で `pnpm@10.33.4` を強制 |
| Node / pnpm の engine 強制 | `package.json` `engines` + `.npmrc` `engine-strict=true` | バージョン不一致でインストールを中断 |
| lifecycle script の無効化 | `pnpm-workspace.yaml` `onlyBuiltDependencies: []` | `postinstall` 等が走るパッケージを許可リストで管理。空配列なので**全パッケージ無効** |
| `dangerously-allow-all-builds=false` | `.npmrc` | `--allow-all-builds` 相当を恒久的に無効 |
| 公開直後の悪意あるパッケージ防止 | `.npmrc` `minimum-release-age=10080` | publish から 1 週間経過していないバージョンは install しない (pnpm 10.16+) |
| store / node_modules の整合性検証 | `.npmrc` `verify-store-integrity=true`, `verify-deps-before-run=warn` | 改ざん検知 |
| peer dep の厳格化 | `.npmrc` `strict-peer-dependencies=true` | peer 不整合をエラーに昇格 |
| lockfile の固定 | `.npmrc` `prefer-frozen-lockfile=true` | 暗黙のロックファイル書き換えを抑止 |
| audit 自動実行 | `.npmrc` `audit-level=moderate` + `pnpm audit` script | install / audit 時に既知脆弱性を検出 |

### lifecycle script を許可したい場合

`marp-cli` 等が postinstall を必要とすると判明した場合は、対象パッケージを `pnpm-workspace.yaml` に追加します。

```yaml
onlyBuiltDependencies:
  - puppeteer-core
```

その後 `pnpm rebuild` で再ビルドします。

## ディレクトリ構成

```
.
├── README.md
├── .npmrc                 # pnpm セキュリティ設定 (CLI flags)
├── .gitignore
├── package.json
├── pnpm-workspace.yaml    # pnpm セキュリティ設定 (build allow-list 等)
├── slide/
│   └── slides.md          # Marp スライド本体
└── dist/                  # ビルド出力 (gitignore)
```
