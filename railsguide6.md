# ひとり読書会 番外編 Ruby on Rails Guides (6)

## 日時

2014-09-28T09:35:00+0900/2014-09-26T11:00:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Active Record Migrations][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/09/28#message-20287821
- ツイッターで #hitoridokusho で記録しているので、漏れあり。
- migration の change の中で reversible を使えば change を使いつつ、up / down のときのみの処理を追加できる。https://twitter.com/bouzuya/status/516041477877555200
- `rails generate migration` でのごちゃごちゃしたサポートは諦めて手で書けば良い、と bouzuya は思う。
- HABTM (has_and_belongs_to_many) はあとで情報持つようになって破綻するので HMT (has_many through) でつくるほうが良い、と bouzuya は思う。https://twitter.com/bouzuya/status/516038073453248512
- それもあって create_join_table は HABTM 用のテーブルをつくるが、あまり使わない。
- migration に適宜 say を入れることで `rake db:migrate` 時の出力を変えられる。手でデータ追加などをしている場合には say で説明を出したほうが良い。https://twitter.com/bouzuya/status/516039555678367744
- change と up とがともにある場合は change が優先され、up は無視される。

## ふりかえり

### K

- 間に本編をはさんだが、連続開催できている。このまま毎日進めるべき。
- 目次をつくったので進捗がわかりやすくなった。 https://github.com/hitoridokusho/hitoridokusho/wiki/railsguide
- change と up とがともにあるときなど、一部で手を動かして確認できた。実際に動かしてみるのは良い傾向。

### P

- #rebuildfm 聞きながらは良くなかった。

### T

- (特になし)

[book]: http://guides.rubyonrails.org/migrations.html
[@bouzuya]: https://twitter.com/bouzuya
