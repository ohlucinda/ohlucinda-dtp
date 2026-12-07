# 全サイト共通制作ルール — 2026年11月23日

## 必須バックアップ手順

- **ファイルを変更する前に、必ず変更前の公開中 main の状態をバックアップする。** 変更の大小を問わず省略しない。
- バックアップは、変更開始時点の main のコミットを指す専用の保護ブランチ（または同等の復元可能なGit参照）として作成する。
- バックアップブランチが作成され、その参照先コミットが変更前の main と一致することを確認してから、作業ブランチを作成・編集する。
- 既存のバックアップを上書きしない。作業ごとに日付と作業内容が分かる新しい名前を付ける。
- PRの作成・マージ後も、変更前バックアップを保持する。必要に応じて公開後の状態も別のバックアップとして保存する。
- バックアップを作成・確認できない場合は、ファイル変更を開始せず、その理由を報告する。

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
