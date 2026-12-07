# 全サイト共通制作ルール — 2026年11月23日

## 安全な変更・公開手順

1. 公開中の main ブランチを直接編集しない。
2. 最新の main から作業用ブランチを作成する。
3. 指示された箇所だけを変更する。
4. プルリクエストを作成し、変更前後の差分を確認する。
5. 既存の文章、デザイン、機能、リンク、言語切り替え等に意図しない変更がないことを確認する。
6. 必要に応じて、公開前の表示や動作を確認する。
7. 確認が済んでから main にマージする。
8. 公開後、実際のサイトで反映状況と動作を確認する。

確認できない項目がある場合は、その旨を報告すること。

この手順は変更の大小を問わず適用する。リンク一つの追加でも省略しない。

各サイト固有の既存制作ルールも引き続き遵守する。

## Authoritative typography rules — all OHLUCINDA pages

- Japanese text must use **Hiragino Mincho ProN only**.
- English text must use **Adobe Caslon Pro only** (adobe-caslon-pro).
- The sole typeface exception is **Jimbo Std Expanded**, used only for the top-level **OHLUCINDA** wordmark/title on OHLUCINDA HOME pages. It must not be used for any other logo, heading, navigation item, body text, or page element.
- No other typeface, fallback family, generic serif/sans-serif family, or substitute is permitted. Do not add fallback fonts to font-family declarations. If the required font cannot be loaded or rendered, report the issue; do not substitute another typeface.
- Apply the language-specific font to each text run, including mixed-language navigation, labels, links, headings, descriptions, domain names, and footer text. Japanese text remains Hiragino Mincho ProN; English text remains Adobe Caslon Pro.
- Preserve all separately specified non-font properties. A font correction must not alter size, weight, line height, letter spacing, position, spacing, underline, or layout unless explicitly requested.
- Before changing typography, inspect CSS loading order, selector specificity, !important, inline styles, language attributes, font loading, and the final computed rule for each affected element.
- Do not force one font onto all descendants with broad selectors or blanket !important rules. Do not let a language-wide rule override the sole OHLUCINDA wordmark exception.
- Verify both font loading and actual application to the intended elements. If browser-level verification is unavailable, state that it remains unverified.

## Navigation underline and language availability

For the current authoritative rules on language-switch states, hover underlines, unavailable translations, color behavior, device behavior, and cross-page verification, read the latest section titled **「言語切り替え・ナビゲーションの下線表示（2026-12-03 確定・最新ルール）」** in `README.md` before changing OHLUCINDA navigation. That section supersedes older underline behavior descriptions in README.md. Do not reintroduce page-specific differences or color changes.

# 全サイト共通制作ルール — 2026年11月23日

## 安全な変更・公開手順

1. 公開中の main ブランチを直接編集しない。
2. 最新の main から作業用ブランチを作成する。
3. 指示された箇所だけを変更する。
4. プルリクエストを作成し、変更前後の差分を確認する。
5. 既存の文章、デザイン、機能、リンク、言語切り替え等に意図しない変更がないことを確認する。
6. 必要に応じて、公開前の表示や動作を確認する。
7. 確認が済んでから main にマージする。
8. 公開後、実際のサイトで反映状況と動作を確認する。

確認できない項目がある場合は、その旨を報告すること。

この手順は変更の大小を問わず適用する。リンク一つの追加でも省略しない。

各サイト固有の既存制作ルールも引き続き遵守する。

## Authoritative typography rules — all OHLUCINDA pages

- Japanese text must use **Hiragino Mincho ProN only**.
- English text must use **Adobe Caslon Pro only** (adobe-caslon-pro).
- The sole typeface exception is **Jimbo Std Expanded**, used only for the top-level **OHLUCINDA** wordmark/title on OHLUCINDA HOME pages. It must not be used for any other logo, heading, navigation item, body text, or page element.
- No other typeface, fallback family, generic serif/sans-serif family, or substitute is permitted. Do not add fallback fonts to font-family declarations. If the required font cannot be loaded or rendered, report the issue; do not substitute another typeface.
- Apply the language-specific font to each text run, including mixed-language navigation, labels, links, headings, descriptions, domain names, and footer text. Japanese text remains Hiragino Mincho ProN; English text remains Adobe Caslon Pro.
- Preserve all separately specified non-font properties. A font correction must not alter size, weight, line height, letter spacing, position, spacing, underline, or layout unless explicitly requested.
- Before changing typography, inspect CSS loading order, selector specificity, !important, inline styles, language attributes, font loading, and the final computed rule for each affected element.
- Do not force one font onto all descendants with broad selectors or blanket !important rules. Do not let a language-wide rule override the sole OHLUCINDA wordmark exception.
- Verify both font loading and actual application to the intended elements. If browser-level verification is unavailable, state that it remains unverified.

## Navigation underline and language availability

For the current authoritative rules on language-switch states, hover underlines, unavailable translations, color behavior, device behavior, and cross-page verification, read the latest section titled **「言語切り替え・ナビゲーションの下線表示（2026-12-03 確定・最新ルール）」** in `README.md` before changing OHLUCINDA navigation. That section supersedes older underline behavior descriptions in README.md. Do not reintroduce page-specific differences or color changes.

## 全サイト共通・フォント運用ルール（2026-12-03確定）

### 日本語
- 日本語の標準フォントは、『白い朝』本文と同じ次のフォントスタックを使用する。
  `"Hiragino Mincho ProN", "Yu Mincho", "Noto Serif CJK JP", serif`
- 「明朝体なら何でもよい」と置き換えない。Hiragino Sansなどのゴシック体を代用しない。
- 日本語の見出し・本文・リンク・ナビゲーションなど、対象ページの日本語テキストに一貫して適用する。ただし、ユーザーが個別に指定したロゴ・装飾書体などの例外は維持する。

### 英語
- 英語の標準フォントは Adobe Caslon Pro（`adobe-caslon-pro`）とする。
- 英語ページ全体だけでなく、日本語ページ内にある英語表記にも適用する。例：ナビゲーション、フッター、リンク、作品名、ラベル、ドメイン名など。
- 日本語と英語が混在する箇所では、英語部分だけを英語フォントにし、日本語部分のフォントを巻き込まない。

### 個別指定・例外の優先順位
- 日本語・英語の標準フォントルールよりも、ユーザーが明示した個別指定・例外を優先する。
- 個別指定がある要素には、言語別の標準フォント指定を上書き適用しない。共通CSSや広範囲セレクターによって、個別指定を潰さない。
- 例外は、指定されたフォントだけでなく、ユーザーが指定したサイズ・太さ・字間・行間・装飾・配置などの属性もそのまま維持する。依頼がない限り変更しない。
- 例：OHLUCINDAのトップレベルのロゴ／タイトルは、標準の日本語・英語フォントとは別の個別指定（Jimbo Std Expanded）を維持する。言語別フォントの共通指定よりロゴの個別指定を優先する。
- 例外を変更・解除するのは、ユーザーが明示的に変更を依頼した場合だけとする。

### 実装上の禁止事項と確認
- `body *` などで全要素へ単一フォントを強制し、日本語・英語の指定を一括上書きしない。
- `!important` を使った全体指定で、ページ・言語ごとの正しいフォント指定を潰さない。
- フォントを追加・変更する前に、既存CSS、後勝ちの読み込み順、詳細度、`!important`、インライン指定、言語属性（`:lang(en)` 等）を調査する。
- フォントファイル／Adobe Fontsキットの読み込みと、実際の要素への適用指定の両方を確認する。読み込んだだけで適用済みと判断しない。
- 日本語と英語の両方について、ページ単位・要素単位で最終的にどの指定が勝つかを確認する。
- フォント変更では、依頼がない限り文字サイズ・太さ・行間・字間・配置・余白・レイアウトを変更しない。
- 判断できない場合は推測で変更せず、ソースを確認してから作業する。

