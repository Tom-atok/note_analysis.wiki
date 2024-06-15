## V1
2024/06/15現在で動作しなかった．

## V2
### ユーザー情報
`creators/{urlname}`で検索できる
- userkeyは取得しづらいので，urlnameからサクッとuserkeyを確認したい時とか便利
```
https://note.com/api/v2/creators/diehardtales
```

### ハッシュタグ
`hashtags/{ハッシュタグ名}`
- 関連するハッシュタグが返ってくる
- ハッシュタグのIDとタグ数
```
https://note.com/api/v2/hashtags/有機農法
```
レスポンス
```
{
  "data": {
    "id": 88981,
    "name": "#有機農法",
    "count": 174,
    "relatedHashtags": [
      {
        "name": "#農業",
        "count": 35372
      },
      {
        "name": "#自然農法",
        "count": 1879
      },
      {
        "name": "#オーガニック",
        "count": 12384
      },
      {
        "name": "#自然栽培",
        "count": 4365
      },
      {
        "name": "#家庭菜園",
        "count": 20890
      },
      {
        "name": "#有機農業",
        "count": 3481
      }
    ],
    "relatedContests": [
      
    ],
    "layoutInfraSectionKeys": [
      
    ]
  }
}
```

## V3
### 基本
`https://note.com/api/v3/`
- searches
- notes
- users
- //hashtagsもありそうなんだけどな....

この後に，keyを入れるイメージ．さらにその下にエンドポイントが用意されているようだ．
### 検索
`serches`の後にクエリを入れるイメージ
- `context={}`でどこを検索するのかを決めるのかな．
  - 必須 
  - コンテキストは単数形！！ `note`, `user`, `hashtag`
- `q={}`は検索語
  - 必須
  - 半角スペース(%20)で繋ぐことで，and検索ができる
- `size={}`で取得数を決める
- `start={}`でスタート位置を決める
  - 0から計測される

```
https://note.com/api/v3/searches?context=user&q=%E6%BC%AB%E7%94%BB&size=10&start=0
```
#### good practice
- `searches?context=user&q={}`でユーザー情報に検索語を含むものを取得できる．これでユーザーをタグ付けできそう．


### 記事
`notes/{記事key}`
```
https://note.com/api/v3/notes/n18e8fd5001c1
```


### ユーザー情報
#### 基本情報
`users/{ユーザーkey}`でユーザーについての基本情報が返ってくる．
例えばnote公式のアカウント（ユーザーkeyは`ebb1de3c7b1b301e26ea53cc3b57906f`）の情報をとった場合
エンドポイント
```
https://note.com/api/v3/users/ebb1de3c7b1b301e26ea53cc3b57906f
```
レスポンス
```json
// 20240615091454
// https://note.com/api/v3/users/ebb1de3c7b1b301e26ea53cc3b57906f

{
  "data": {
    "id": 120,
    "key": "ebb1de3c7b1b301e26ea53cc3b57906f",
    "nickname": "note公式",
    "urlname": "info",
    "profile": "ミッションは「だれもが創作をはじめ、続けられるようにする」。noteの最新情報や新機能（カイゼン）を紹介します。\n編集部アカウント : https://note.com/notemag || イベントアカウント : https://note.com/events",
    "is_no_urlname_user": false,
    "original_header_image_url": "https://assets.st-note.com/production/uploads/images/93752743/c9be102ff9ad5be42984feb99222c1c3.png",
    "header_image_url": "https://assets.st-note.com/production/uploads/images/93752743/wallpaper_landscape_c9be102ff9ad5be42984feb99222c1c3.png",
    "user_profile_image_url": "https://assets.st-note.com/production/uploads/images/93752369/profile_ae0f62081ec839762d6e066ef222a3d6.png?fit=bounds&format=jpeg&quality=85&width=330",
    "is_me": false,
    "follower_count": 7348570,
    "custom_domain": null
  }
}
```

### フォロー
### フォロワー
`users/{ユーザーkey}/followers`
- 12人まで返ってくる
- note公式アカウントは特別なアカウントになっているようで，フォロワーの確認ができない

`page=`でページ数を指定できる．例えば
```
https://note.com/api/v3/users/142b77fda6ca9f8ce6d40986caa13658/followers?page=2
```
レスポンスの中に`is_last_page`という要素がある．これをみて最後まで探索できる
- といいつつ，page=21で必ず`"is_last_page": true`となってしまう．
- なので，12*20 = 240人のフォローしか取れない．
- スクレイピングするにしても，20*50= 1000人が限界

```
//12人分返ってくるけど1人だけ
{
  "data": {
    "follows": [
      {
        "id": 9544817,
        "key": "8d7841ef5cf96a176cc6abbbeb1de7a9",
        "name": "サボテン",
        "nickname": "サボテン",
        "urlname": "humble_elk6234",
        "profile": null,
        "user_profile_image_path": "https://d2l930y2yx77uc.cloudfront.net/assets/default/default_profile_3-39088fff430aa9ec11d6e2a385dbcad45c8b79bde6c0c9ded10cd7abb960174f.png",
        "withdrawal": false,
        "is_following": false,
        "is_followed": false,
        "custom_domain": null,
        "follower_count": 0,
        "recommend_source": "",
        "is_twitter_followee": false
      },
    ],
    "total_count": 54033,
    "is_last_page": false
  }
}
```
#### 記事
ユーザーごとの記事一覧を取得できないだろうか...

### ハッシュタグ
- ありそうなのに見つからない．．．
- 傾向からして，`hashtags/{key}`でありそうだけど，まずhashtagにはidはあるがkeyが割り当てられていない
  - `hashtag{,s}/{id, {#}タグ名, }`で検索したけど，出てこず...


