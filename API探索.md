## V3
### 基本
`https://note.com/api/v3/`

### ユーザー情報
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



918783da3b49c2b5dcb7f316e3801a4d/followers