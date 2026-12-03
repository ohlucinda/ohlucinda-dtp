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

## English typography rule — OHLUCINDA HOME

- On both the Japanese and English OHLUCINDA HOME pages, all English-language text must use Adobe Caslon Pro, with exactly one exception: the top-level `OHLUCINDA` wordmark/title may use its separately specified display font.
- This rule applies to every other English text element, including headings, descriptions, navigation and links, labels, domain names, and footer text.
- Do not use system-ui, Georgia, or another fallback as the intended English typeface. Keep the Adobe Caslon Pro font loading and apply the font consistently across English text, including on mobile breakpoints.
- Japanese-language text may continue to use its designated Japanese font stack.

## Navigation underline and language availability

For the current authoritative rules on language-switch states, hover underlines, unavailable translations, color behavior, device behavior, and cross-page verification, read the latest section titled **「言語切り替え・ナビゲーションの下線表示（2026-12-03 確定・最新ルール）」** in `README.md` before changing OHLUCINDA navigation. That section supersedes older underline behavior descriptions in README.md. Do not reintroduce page-specific differences or color changes.

