# ひとり読書会 番外編 Ruby on Rails Guides (8)

## 日時

2014-09-30T08:40:00+0900/2014-09-30T09:20:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Active Record Associations][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/09/29#message-20301619
- ツイッターで #hitoridokusho で記録しているので、漏れあり。
-  `has_one` / `belongs_to` の場合は `@order.build_customer()` のように build_xxx / create_xxx でつくれる。
- scope ってもっと使わないといけない機能のような気がする。 http://t.co/GOnhrZmVUE
- `has_many` における `delete` は外部キーを NULL にするだけ。http://t.co/q0LiyMzGfM
- `has_many` では `@customer.orders.map(&:id)` とかせずに `@customer.order_ids` する。
- `has_many` の scope の :limit は使える気がする。
- ほとんどリファレンス。
- コールバックもある。before_xxx は例外投げれば、キャンセルできる。 http://t.co/WIYn8y7PrC
- proxy objects は自作できる。あまり使わなさそう。 http://t.co/tqoeGj64Cf

## ふりかえり

### K

- 連続開催できている。
- 進め方が安定してきた。
- scope は活用できそう。

### P

- (特になし)

### T

- scope を実際に使ってみる。

[book]: http://guides.rubyonrails.org/association_basics.html
[@bouzuya]: https://twitter.com/bouzuya
