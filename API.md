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
