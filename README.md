# Obsidian Cosense Style

Cosense（旧Scrapbox）の表示に着想を得た、Obsidian用の非公式CSSスニペットです。

ライト／ダークテーマ、デスクトップ、iOS、iPadOSに対応し、ノート本文をカード状に見せながら、リンク、タブ、サイドバー、コードブロックなどをCosense風の配色に調整します。

> [!IMPORTANT]
> このプロジェクトは、Nota Inc.、Cosense、Scrapbox、ObsidianまたはDynalist Inc.とは関係のない非公式プロジェクトです。各製品名は識別と説明のためにのみ使用しています。

## Features

- ライトテーマとダークテーマの自動切り替え
- ノート本文を大きなカードとして表示
- 2Hop Links Plus の本文内関連領域と Obsidian 標準の文書内バックリンクを、本文カード色ではなく周囲の canvas 色で区切って表示
- 幅の小さいリンク先プレビューでは内側のカード枠を外し、通常ノートカードと同じ背景・文字色、外周だけの均一な4px角丸リングで内容幅を確保
- 任意のHover Editorプラグインを使う場合は、プレビューの上部バーをテーマ別の控えめなグレーに調整
- 存在するノート、存在しないノート、外部リンクの配色分け
- 外部リンクの前に、サイト（X・Twitterは青い鳥、GitHub、YouTube、Wikipedia、PubMed、Google ドライブなど）やファイル種別（PDF、画像など）を見分けるアイコン（閲覧モード、プレビュー、Live Previewの囲みと表の中。Live Previewの通常のリンクは、Cosense Style Helperプラグインを入れると出ます）
- 完了したタスクに、淡い赤の「処理済」ハンコ（文字の位置は動かさない）
- 強調（太字）を SteelBlue、ハイライトをオレンジのマーカー風、表を見出し行の色付きと淡い縞模様に
- 箇条書き：段が深いほど点を淡くし、今いる項目までの道筋を線でつなぐ（Logseq の bullet threading 風。閲覧モードはマウスを乗せた項目。Live Preview はカーソルの行で、Cosense Style Helperプラグインが描きます）
- タブ、タイトルバー、リボン、左右サイドバーの配色調整
- デスクトップ、iPhone、iPad向けのレスポンシブ調整
- コードブロック、引用、ハイライトの調整
- Key-Value Listプラグイン向けの補助スタイル

## 編集と閲覧の切り替え

閲覧画面の行間や箇条書き、引用、コードの余白を編集画面に近づけています。編集画面の文字やカーソル、入力中の記号の表示は変えません。閲覧画面には、元の空行の数や字下げに使った文字の違いが残りません。そのため、見出しや入れ子の箇条書きの位置、狭い画面での折り返しには差が残る場合があります。

## Installation

1. `cosense-scrapbox-style.css`を、対象Vaultの次のフォルダへ配置します。

   ```text
   <Vault>/.obsidian/snippets/cosense-scrapbox-style.css
   ```

2. Obsidianの「設定」→「外観」→「CSSスニペット」を開きます。
3. スニペットを再読み込みし、`cosense-scrapbox-style`を有効にします。

無効化すると、元のテーマ表示へ戻ります。

## Compatibility

このスニペットは、以下の環境で調整・確認しています。

- Obsidian 1.14.4と1.15.1。0.4.8の余白はmacOS版1.15.1で、画面幅と配色を変えて確認しました。
- macOS
- iOS / iPadOS
- Obsidian標準のライトテーマ／ダークテーマ

Obsidianの内部HTMLクラスを利用している箇所があるため、Obsidianの更新後に一部の表示が変わる可能性があります。また、他のテーマやUIを大きく変更するCSSスニペットと同時に有効化すると、競合する場合があります。

### Hover preview integration

標準のページプレビューでは、通常ノートカードと同じ背景・文字色、外周だけの均一な4px角丸リングが適用されます。任意のHover Editorプラグインを導入している場合は、アクティブ、非アクティブ、ピン留め状態の上部バーにも補助スタイルが適用されます。Hover Editorは必須ではありません。

Hover Editorの内部HTMLクラスやCSS変数が将来変更された場合は、上部バーの調整だけが効かなくなる可能性があります。

### Key-Value List integration

`.kvl-live-row`向けのスタイルを含みます。存在しないノートの判定には、リンク要素へObsidianの`is-unresolved`クラスが付与されている必要があります。Key-Value Listプラグインのバージョンによっては、Live Preview内でこのクラスが付かず、存在しないノートが正しい色にならない場合があります。

このリポジトリには、プラグイン本体を変更するJavaScriptパッチは含めません。

### 2Hop Links Plus integration

2Hop Links Plus が提供する`.twohop-links-container--inline`と
`.is-document-related-region`を使い、本文内 2-hop 領域を本文カードとは異なる
canvas 面として表示します。Obsidian 標準の文書内バックリンクも同じ面へ揃えます。

CSS は Obsidian／CodeMirror の要素を移動せず、背景・余白・文字色だけを変更します。
Live Preview／Sourceでは、親カードの1px枠が関連領域の外側へ残らないようcanvas色で
覆います。2Hopが専用領域へ表示する一時ソートメニューだけは、ライトでは白地に黒系、
ダークでは暗色地に明色となるようテーマ色を引き継ぎます。ほかのObsidianメニューには
適用しません。検索、設定、ソート、カード列数など2Hop内部の操作と配置はプラグイン側が
担当します。

2Hop Links Plus 0.45.0以降の関連カードとPalmWiki Home 1.5.1以降のカードには、
`body`で定義した`--cosense-card-*`の色の変数（背景、題名、抜粋、ホバー、枠線）が
適用されます。色はCosense風の配色から取り、関連領域の地の色に合わせた`--text-normal`
などの影響を受けません。カードの大きさは、両プラグインの同じ初期値をそのまま使います。

## Privacy

このCSSは、外部フォント、外部画像、解析サービス、テレメトリーを読み込みません。`@import`、外部URL、`url()`によるネットワーク参照も使用していません。

リンクのアイコンは、SVGを `data:` URL としてCSSに埋め込んでいます。表示のために外部へ通信することはありません。

### リンクのアイコンの出典

- ブランドのマーク：[Simple Icons](https://simpleicons.org/)（CC0。Twitter の鳥は Simple Icons 10 から）。各マークの権利は、それぞれの権利者にあります。
- 一般のアイコン（PDF、画像、本、メールなど）：[Lucide](https://lucide.dev/)（ISC License。全文は `scripts/link-icons/LICENSE-lucide.txt`）。
- アイコンとドメインの対応は `scripts/build-link-icons.mjs` の表で決め、`node scripts/build-link-icons.mjs` で CSS の該当部分を作り直します。
- Live Preview の通常のリンクには URL の属性がないため、アイコンが出るのは閲覧モード、プレビュー、Live Preview の囲み（callout）と表の中です。

## Updating

新しい`cosense-scrapbox-style.css`で既存ファイルを置き換え、ObsidianのCSSスニペットを再読み込みしてください。更新前のCSSを残しておくと、問題が起きた場合にすぐ戻せます。

## English summary

An unofficial Obsidian CSS snippet inspired by the visual language of Cosense, formerly Scrapbox. It supports light and dark modes, desktop and mobile layouts, note-card styling, compact link previews, link-state colors, tabs, sidebars, and code blocks.

Install `cosense-scrapbox-style.css` into `<Vault>/.obsidian/snippets/`, then enable it in **Settings → Appearance → CSS snippets**.

This project is not affiliated with Nota Inc., Cosense, Scrapbox, Obsidian, or Dynalist Inc.

## License

MIT License. See [LICENSE](LICENSE).
