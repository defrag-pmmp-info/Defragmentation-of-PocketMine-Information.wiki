# DPMI-Wikiへようこそ
編集するうえで役に立つ情報を日本語でまとめておきます。

## 編集規則
- ファイル名/ディレクトリ名は現在のところ**英数字と_**のみが使用できます(その他使いたい記号があれば連絡をください、見逃してるかも)

## 導入しているGitHub Actionsについて
https://github.com/ldeluigi/markdown-docs を導入しています。
Markdown形式で書いたテキストをhtmlに変換しmkdocsで表示するために利用しています。

## mkdocsの拡張機能
https://ldeluigi.github.io/markdown-docs/#supported-markdown-extensions の記述のとおりのMarkdown拡張をサポートしています。以下は略訳です。
- **markdown_include** マークダウンを埋め込めます。[ドキュメント](https://github.com/cmacmackin/markdown-include/)参照
- **plantuml_markdown** [ドキュメント](https://github.com/mikitex70/plantuml-markdown#readme)参照
- **admonitionとdetails** テキストをハイライトできます。[admonitionドキュメント](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)および[detailsドキュメント](https://facelessuser.github.io/pymdown-extensions/extensions/details/)参照
- **keys** 埋め込みのキーボードシンボルを追加できます。[ドキュメント](https://facelessuser.github.io/pymdown-extensions/extensions/keys/)参照
- **tabs** コンテンツタブを有効化できます [ドキュメント](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)参照
- **tasklist** GitHub上のものと同じタスクリストを追加できます。[ドキュメント](https://facelessuser.github.io/pymdown-extensions/extensions/tasklist/)参照
- **abbreviations** 略語の説明が追加できます。`<abbr>`タグに対応。[ドキュメント](https://python-markdown.github.io/extensions/abbreviations/)参照
- **footnotes** 脚注を追加できます。[ドキュメント](https://python-markdown.github.io/extensions/footnotes/)参照

そのほかはシステムにかかわるものです。

## 編集時のTips
編集時に役立つツールを記述していきます。
- [AsciiTree](https://codogue.com/asciitree/) ディレクトリ構造や木構造を手軽に書けます。
- [VScode](https://azure.microsoft.com/ja-jp/products/visual-studio-code/) Markdownプレビュー、git関連の操作が一括で行えます。GitHub上で`.`を押しても同様のエディタが開けます。