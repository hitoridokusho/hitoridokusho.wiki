# ひとり読書会 番外編 Ruby on Rails Guides (12)

## 日時

- 2014-10-04T12:00:00+0900/2014-10-04T09:20:00+0900

## 書籍・範囲

[Ruby on Rails Guides の Action Controller Overview][book]

## 進行方法

[@bouzuya][] が勝手に読みます。

## メモ

- ログはこのへんから http://lingr.com/room/hitoridokusho/archives/2014/10/04#message-20330908
- Twtter の #hitoridokusho で記録しているので、漏れあり。
- Strong Parameters で mass assignment 脆弱性対策をする。
- Session は個人的に使わないので割愛。
- 無効化設定は調べておく。
- Cookies は個人的に使わないので割愛。
- XML and JSON data の描画の説明が雑すぎる。respond_to の例出しておしまい、とか。
- フィルター。これはよく使う。 `before_action` とかのあれ。
- around_action で Transaction でくくったりできる。
- CSRF 対策。JSON API だと普通いらなさそうなので割愛。
- path_parameters, query_parameters, request_parameters を使えば params とはちがって、パラメーターの指定を明確に区別できる。
- HTTP Basic / Digeest Authentication 個人的に使わないので割愛。
- send_data / send_file でバイナリデータを送れる。
- ActionController::Live は個人的に使わないので割愛。
- `config.filter_parameters` でログからパラメーターを隠すことができる。password とかが隠れているアレ。
- `rescue_from` で例外時の動作を制御できる。
- `force_ssl` で HTTPS を強制できる。


## ふりかえり

### K

- 連続開催できている。

### P

- あんまり書くことがない。
- 英語の量が多いような。

### T

- (特になし)

[book]: http://guides.rubyonrails.org/action_controller_overview.html
[@bouzuya]: https://twitter.com/bouzuya
