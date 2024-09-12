# Index

ここではリポジトリ、およびライブラリ全体の共通の情報について纏めます。

## TOC

- [TOC](#toc)
- [File Prefix](#file-prefix)
- [Injecting CSS Styles](#injecting-css-styles)
- [Naming between File and Tag](#naming-between-file-and-tag)

## File Prefix

ライブラリは公開するとき、WebComponentファイル全てに接頭辞を付けます。例としては、`pure`、`pre-styled`などが挙げられます。また接頭辞とコンポーネントの名前の区切りにはアンダースコアが使われます。具体的には、`pre-styled_animated-details.js`のようになります。  
接頭辞はコンポーネントのグループを意味します。グループには特定の実装の傾向があり、`pure`ではラッパー前提の最低限のスクリプトやCSSのみが含まれますし、`pre-styled`ではインポートしてすぐ使えるようある程度のスタイリングが為されています。  
グループの詳細を知りたい場合は、サイドバーから各グループのaboutページを参照してください。  

## Injecting CSS Styles

外部からCSSをWebComponentに充てるには、`part`属性を使ったCSSセレクタを使います。もし実装例などが必要な場合、実質的に`pure`のラッパーである`pre-styled`の実装が役に立つでしょう。

## Naming between File and Tag

WebComponentのファイル名とHTML上でのタグ名には関連性があり、ファイル名はアンダースコアをハイフンに入れかえることでタグ名と一致します。もし`pure_animated-details.js`を使うなら`<pure-animated-details></pure-animated-details>`となります。  
この命名規則は実装や利用においてはあまり意味がありませんが、scriptのsrcからタグ名を推察するときに役立ちますし、ファイル名を一べつするだけでそのコンポーネントの傾向が分かるため、セマンティクス的側面から実施されています。
