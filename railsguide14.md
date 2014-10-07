# ひとり読書会 番外編 Ruby on Rails Guides (14)

## 日時

- 2014-10-07T08:40:00+0900/2014-10-07T09:20:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Active Support Core Extensions][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/10/06#message-20351133
- Twtter の #hitoridokusho で記録しているので、漏れあり。
- require は 'active_support'
- gem は 'activesupport'
- 読み込みはメソッド・オブジェクト・ Core extension 全体・全体で単位を選べる。
  - require 'active_support/core_ext/object/blank'
  - require 'active_support/core_ext/object'
  - require 'active_support/core_ext'
  - require 'active_support/all'
- present? / blank? は 0 などは blank 扱いしない。{} や [] は blank 扱いする。
- presence は blank? かを判定して true なら nil を、そうでなければ値を返す。
- 次回は http://guides.rubyonrails.org/active_support_core_extensions.html#duplicable-questionmark

## ふりかえり

### K

- 連続開催できている(昨日は Lean UX の読書会があったためノーカウント)。

### P

- 実際に動かしながらだったのと、別のことをしていて、進まなかった。

### T

- 集中する。

[book]: http://guides.rubyonrails.org/active_support_core_extensions.html
[@bouzuya]: https://twitter.com/bouzuya
