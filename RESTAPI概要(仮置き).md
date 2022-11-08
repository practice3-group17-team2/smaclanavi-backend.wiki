# 目次
- [目次](#目次)
- [教室情報(class_infos)のAPI](#教室情報class_infosのapi)
  - [インスタンスの形式](#インスタンスの形式)
  - [URL](#url)
    - [`/class_infos/`](#class_infos)
    - [http methodについて](#http-methodについて)
    - [`/class_infos/<uuid>`](#class_infosuuid)
    - [http methodについて](#http-methodについて-1)
- [教室評価(reviews)のAPI](#教室評価reviewsのapi)
- [講義開催情報(lec_infos)のAPI](#講義開催情報lec_infosのapi)
- [講義日付(lec_infos/date)のAPI](#講義日付lec_infosdateのapi)


# 教室情報(class_infos)のAPI
## インスタンスの形式
```json
{
    "id": "12345678-1234-5678-1234-567812345678",
    "class_name": "皇居",
    "organizer": "個人",
    "phone_number": "123-4567-8910",
    "city": {
        "prefecture": "東京都",
        "city_name": "千代田区"
    },
    "address": "東京都千代田区千代田1番1号",
    "lecture": [
        "lec1 python",
        "lec2 html, css"
    ],
    "evaluation": 0,
    "price": 10000,
    "site_url": "https://www.kunaicho.go.jp/",
    "reviews": [
        {
            "id": "2de04071-2026-fcbb-d730-79a13d39c173",
            "class_info": "12345678-1234-5678-1234-567812345678",
            "review_text": "nice!",
            "faves": 0,
            "author": "user1"
        },
    ]
}
```
それぞれについての説明  
`id`：教室情報(class_info)のuuid  

`class_name`：教室の名称  

`organizer`：
- 教室を開いてる団体、三大キャリアとか、個人とか  

`phone_number`：str型、教室の電話番号  

`city`：存在するエリアの情報

- `prefecture`：  
prefectureクラスのインスタンス、県の名称
  
- `city_name`：街の名称

`address`：住所

`lecture`：扱っている講義

`evaluation`：いいねボタンの評価数

`price`：教室の価格

`site_url`：教室のwebサイトのURL

`reviews`：教室に付いた教室評価(reviews)インスタンスのリスト

## URL
### `/class_infos/`
### http methodについて
> ### get
> 教室情報(class_infos)のインスタンスのリストを返す
> ### post
> 教室情報(class_infos)のインスタンスを追加作成する  
> 
> 最低限の送信例
> ```json
> {
>     "class_name": "",
>     "organizer": <organizerインスタンス>,
>     "phone_number": "",
>     "city": {
>         "prefecture": <prefectureインスタンス>,
>         "city_name": ""
>     },
>     "address": "",
>     "lecture": [],
>     "evaluation": 0,
>     "price": 0,
>     "site_url": ""
> }
> ```


### `/class_infos/<uuid>`
### http methodについて
> patchは実装してるのかしてないのかよくわからないです。すまん。
> ##### get
> \<uuid\>の教室情報(class_info)インスタンスを返す
> ##### put
> \<uuid\>の教室情報(class_info)インスタンスを更新する
> ##### delete
> \<uuid\>の教室情報(class_info)インスタンスを削除する



# 教室評価(reviews)のAPI
# 講義開催情報(lec_infos)のAPI
# 講義日付(lec_infos/date)のAPI

