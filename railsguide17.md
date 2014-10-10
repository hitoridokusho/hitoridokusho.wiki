# ひとり読書会 番外編 Ruby on Rails Guides (17)

## 日時

- 2014-10-10T08:45:00+0900/2014-10-10T09:20:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Active Support Core Extensions][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/10/09#message-20371632
- Twtter の #hitoridokusho で記録しているので、漏れあり。
- `redefine_method` 。既に定義されていたら、削除して定義しなおしてくれる。
- `class_attribute`
- `subclasses` / `descendants` 子・孫をたどる。`parents` とかと同じ系統な気がする。
- `html_safe?` / `html_safe` 。 dirty かどうかを確認するフラグを文字列に追加。
- `remove` 。`"Hello World".remove(/Hello /) => "World"` 
- `truncate` 。:omission / :separator を組み合わせて、"..." をつけたりできる。
- `starts_with?` / `ends_with?` 。
- `strip_heredoc` ヒアドキュメントのインデントを消す。`indent` インデントをつける。
- `at` 。 charAt 的な。むしろ、標準にないの？
- 次回は http://guides.rubyonrails.org/active_support_core_extensions.html#from-position から。

## ふりかえり

### K

- 連続開催できている。

### P

- 単調。

### T

(特になし)

[book]: http://guides.rubyonrails.org/active_support_core_extensions.html
[@bouzuya]: https://twitter.com/bouzuya
