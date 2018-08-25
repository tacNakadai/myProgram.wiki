Git上のWikiをCloneする。
引っかかったのは、まずは初期ページを作ること。そうしないとCloneするためのURLがアクティベートしない。

Markdownを編集するためのPackageのインストール。
Markdown編集用にインストールしたPackageは以下の通り。
- [markdown-writer](https://atom.io/packages/markdown-writer)
  *Markdownの編集時に便利な機能を追加してくれるパッケージ*
- [markdown-scroll-sync](https://atom.io/packages/markdown-scroll-sync)
  *Markdown PreviewがDefault機能であるが、コーディング部分をスクロールすると同時にスクロールできる方がいいのでインストールした*
- [atom-csv-markdown](https://atom.io/packages/atom-csv-markdown) *csv形式のテキストから表を作成できるパッケージ*
- [markdown-table-editor](https://atom.io/packages/markdown-table-editor) *Markdown形式の表作成を支援してくれる便利パッケージ。*

## フローチャート図を貼り付けるための設定


##　markdown-writerの追加設定
また、Settings>Packages>markdown-writer>Settings から Site Images Directory を ./ と設定します。(.mdと同じディレクトリにペーストした画像を保存したい場合)

これで、任意の画像を作成するツール／サイトで作成した画像をコピーして（Mac であれば Cmd + Shift + Ctrl + 4 で任意の画面上の矩形をコピー可能)、編集中の Markdown で、上記で指定したキーバインドでの貼り付けを行えば OK です。

参考にしたページ
- https://qiita.com/alt-core/items/491357aadcd856c7ea5a
- https://guides.github.com/features/mastering-markdown/
