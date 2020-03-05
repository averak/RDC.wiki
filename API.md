## エンジン
### ダジャレか判定するAPI
#### URI
/joke/judge
#### method
GET
#### query
* joke: String, // ダジャレと思われる１文
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  is_joke: Boolean
}
```

### ダジャレを評価するAPI
#### URI
/joke/evaluate
#### method
GET
#### query
* joke: String, // ダジャレ
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  score: Number
}
```

### ダジャレをカタカナに変換するAPI
#### URI
/joke/reading
#### method
GET
#### query
* joke: String,
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  reading: String
}
```

### ダジャレを登録するAPI
#### URI
/joke/evaluate
#### method
POST
#### headers
```
'Content-Type':'application/json'
```
#### body
```json
{
  joke: String,
  author: String,
  score: Number
}
```
#### Response
None

### ダジャレを検索するAPI
#### URI
/joke/search
#### method
GET
#### query
* keyword: String, // 検索するキーワード
* author: String, // 検索対象人物
* score: Number, // スコア（0.0~5.0）
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  jokes: [
    {
      joke: String,
      author: String,
      score: Number
    }
  ]  
}
```