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
- [draw.io](https://www.draw.io)
<mxfile userAgent="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_6) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/11.1.2 Safari/605.1.15" version="9.0.8" editor="www.draw.io" type="device"><diagram id="b29eb25d-864a-db5e-7d46-b0877995e6e0" name="Page-1">tZXJkpswEIafhjsge4Y5epkkh6TiKh9ylqENqjQ0JcSA8/QRlkBmcY0PHg6U+HuR9HVLeGyXt98lL7NflAB6oZ+0Htt7Yfj65ut3J1yMEARhZJRUisRqTjiKf2BFG5jWIoFq5KiIUIlyLMZUFBCrkcalpGbsdiYcz1ryFGbCMeY4V/+IRGVGjcJXp/8AkWb9zMHLm7GcePw3lVQXdj4vZOfrY8w573PZjVYZT6i5kdi7x3aSSJlR3u4AO7Y9NhP37Y51WLeEQj0SEJqAD4419Cu+rktdehZ6iWU31Ek5IiClkuce25YgRQ4K5NR2cIZtkwkFx5LHXYZGN4vWMpWj/gr00M4OUkF7dwfBwEX3G5BOLS/axQZElmTfan3vNa5uQU87u6nZi9W4bZV0yOxw6YEltkyPPU5PFBpIwfGoSF6b7zM0rpN+1wpFAc9DxthqzGw9ZxYtIIuegGw1Q7aJNZK73OocjQPbdnsW+oz+5CfAA1VCCSq0y4mUoq4jsTNsB247wi5u786gy7FBkXaxiibYycDeDReL/yzm4z5d+XPm7IvadP14m54R2k13gepdQ5HY4T5GXlUiHqM6C8QlxiY5JLMr9lNWNyzWCyx6TQJyJT7G6ZcA2RkOpE+fK0UwaX/mTxhXVMsYbNTt5TlJND1HQwH7RIrLFNQs0bVew7aXSqg/3T/AuLsfLXv/Dw==</diagram></mxfile>

    - 使い方は[こちら](https://desk.draw.io/support/solutions/articles/16000042371-how-to-use-draw-io-in-github-markdown-)
    -


- [Mermaid Live Editor](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbkFbQ2hyaXN0bWFzXSAtLT58R2V0IG1vbmV5fCBCKEdvIHNob3BwaW5nKVxuQiAtLT4gQ3tMZXQgbWUgdGhpbmt9XG5DIC0tPnxPbmV8IERbTGFwdG9wXVxuQyAtLT58VHdvfCBFW2lQaG9uZV1cbkMgLS0-fFRocmVlfCBGW2ZhOmZhLWNhciBDYXJdXG4iLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9fQ)
![Mermaid_flowChart](https://github.com/tacNakadai/myProgram/wiki/images/2018/08/Screen Shot 2018-08-26 at 08.33.16.png)

- How to take a screenshot on Mac
https://support.apple.com/en-sg/HT201361
Press `Shift-Command-4` to take a screenshot.

##　markdown-writerの追加設定
また、Settings>Packages>markdown-writer>Settings から Site Images Directory を ./ と設定します。(.mdと同じディレクトリにペーストした画像を保存したい場合)

これで、任意の画像を作成するツール／サイトで作成した画像をコピーして（Mac であれば Cmd + Shift + Ctrl + 4 で任意の画面上の矩形をコピー可能)、編集中の Markdown で、上記で指定したキーバインドでの貼り付けを行えば OK です。

参考にしたページ
- https://qiita.com/alt-core/items/491357aadcd856c7ea5a
- https://guides.github.com/features/mastering-markdown/
