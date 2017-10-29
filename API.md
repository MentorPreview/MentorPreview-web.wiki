## endpoints
base URL

https://mentor-preview.herokuapp.com

|path|parameters|method|
|:---:|:---:|:---:|
|/course/mentors|`"identifier": <コースのidentifier(下に書いているもの)>`|POST|
|/mentors|なし|POST|
|/camps|なし|POST|

## 詳細
### /course/mentors
Method: POST

Parameters: 
```
{
  "identifier": <コースのidentifier(下に書いているもの)>
}
```
Response:
```
{
  "response":{
    "course": <コース名>,
    "mentors"[
      {
        "name": <メンターの名前>,
        "img_url": <メンターの画像のURL(画像サイズは200*200だいたい、URLはサイトのベースURLからの相対パス)>
       }
     ]
   }
}
```


### /mentors
Method: POST

Parameter: なし

Response
```
 {
  "response" : {
    "mentors" : [
      {
        "id" : ,
        "courses" : [
          <identifier一覧にあるもの>
        ],
        "name" : <メンター名>,
        "img_url" : <メンター画像のURL>
      }
    ]
  }
}
```

## /camps
Method: POST

Parameter: なし

response:
```
{
  "response" : {
    "camps" : [
      {
        "end_date" : "2017-07-13T00:00:00.000Z",
        "campus" : {
          "id" : 157,
          "official_name" : "青山学院大学 相模原キャンパス",
          "created_at" : "2017-10-26T18:40:48.187Z",
          "img_url" : ".\/assets\/images\/campus\/aoyama.jpg",
          "lat" : 35.566699999999997,
          "address" : "神奈川県相模原市中央区淵野辺5-10-1",
          "university_name" : "青山学院",
          "campus_name" : "相模原キャンパス",
          "common_name" : "青山",
          "updated_at" : "2017-10-26T18:40:48.187Z",
          "postal_code" : "",
          "lng" : 139.402253
        },
        "name" : "7工学院大学附属",
        "start_date" : "2017-07-11T00:00:00.000Z",
        "img_url" : "https:\/\/mentor-preview.herokuapp.com\/assets\/images\/camp\/summer2017.png"
      }
    ]
  }
}
```


## コースidentifier一覧

- iphone
- android
- unity
- webd
- webs
- movie
- anime
- design
- mediaart
- 2d
- minecraft
- dtm
- maya
- miku
- line
- iot
- camera
