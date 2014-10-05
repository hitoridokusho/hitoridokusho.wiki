# ひとり読書会 番外編 Ruby on Rails Guides (13)

## 日時

- 2014-10-05T17:00:00+0900/2014-10-05T18:00:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Action Controller Overview][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/10/05#message-20338947
- Twtter の #hitoridokusho で記録しているので、漏れあり。
- `GET /patients/17` に対応するルーティングを次のように定義できる。`get '/patients/:id', to: 'patients#show'` 
- `resources` を使えば、リソースに対する定義を一括で行える。
- ルーティングの設定次第で `xxx_path` / `xxx_url` というヘルパーも定義される
- 複数のリソースの一括定義が可能。知らなかった。 `resources :photos, :books, :videos` http://t.co/uV8AnzkL16 
- Singular Resources はうまく使えていない。使おう。 http://t.co/MErUy0Q0OC 
- namespace は path および module を変更できる。
- scope に path / module オプションをつけることで path を変えずに module を変えたり、module を変えずに path を変えられる。
- 入れ子はしすぎないほうがいい。1 階層までにすべきらしい。http://weblog.jamisbuck.org/2007/2/5/nesting-resources
  > Resources should never be nested more than 1 level deep.
- 1階層のみにしたい場合などには shallow nesting が良いかも。
- concern で似たようなルーティングをつけれる。images とかは確かにありそう。 http://t.co/hcUZXGoVvi 
- member とか collection とか。知らなかった。 http://t.co/QxlL3HMzWS
- as: option で helper 生成できる。 http://t.co/ZoAaBt4lk8
- routing parameter には制約をつけられる。
- 制約クラスもつくれる。
- 制約クラスとかつくれる。知らなかった。 http://t.co/O0xuHnIhWc 
- ワイルドカードを指定できる。 http://t.co/0UqiziLjHs 
- リダイレクトを指定できる。知らなかった。使えそう。 http://t.co/OJFByBEiDi
- Controller のかわりに Rack Middleware ? を使える。知らなかった。http://t.co/cVhCIFQgAw
- おなじみ root 。 http://t.co/l7UfjcyvV5
- resources もいろいろオプションとれる、と。http://t.co/1nki50Emqh
- テストの話題。まあ、こんだけごちゃごちゃ書いたらテスト書きたくもなるだろうな。 http://t.co/mNJCdDSptn 

## ふりかえり

### K

- 連続開催できている。
- 使うかは分からないけど、いろいろ情報あった。

### P

- (特になし)

### T

- (特になし)

[book]: http://guides.rubyonrails.org/routing.html
[@bouzuya]: https://twitter.com/bouzuya
