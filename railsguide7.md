# ひとり読書会 番外編 Ruby on Rails Guides (7)

## 日時

2014-09-29T08:25:00+0900/2014-09-29T08:55:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Active Record Associations][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/09/28#message-20293658
- ツイッターで #hitoridokusho で記録しているので、漏れあり。
- `@customer.orders.create(order_date: Time.now)` こういう書きかたができる。
- migration でも belongs_to を使える。
- Polymorphic Associations 。なんてのもある。 http://guides.rubyonrails.org/association_basics.html#polymorphic-associations
- as で指定すると STI のように type を使って 1 テーブルを複数の Model から使い分けられる。
- キャッシュの制御ができる。http://guides.rubyonrails.org/association_basics.html#controlling-caching
- inverse_of なんてのもあるが、制約が多くわかりにくい気がする。http://guides.rubyonrails.org/association_basics.html#bi-directional-associations
- 次回は、続きである http://guides.rubyonrails.org/association_basics.html#detailed-association-reference から。 

## ふりかえり

### K

- 連続開催できている。

### P

- HABTM は当たり前のように書いてあるけど、実際には HMT を使うほうが無難な気がする。
- inverse_of とか要るのだろうか。

### T

- (特になし)

[book]: http://guides.rubyonrails.org/association_basics.html
[@bouzuya]: https://twitter.com/bouzuya
