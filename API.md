## エンジン
### ダジャレか判定するAPI
#### URI
/joke/judge
#### method
GET
#### query
* sentence: String, // ダジャレと思われる１文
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
* sentence: String, // ダジャレ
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
  name: String,
  sentence: String,
  score: Number
}
```
#### Response
None

### ダジャレを検索するAPI
#### URI
/joke/find
#### method
GET
#### query
* keyword: String, // 検索するキーワード
* name: String, // 検索対象人物
* score: Number, // スコア（1~5）
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  ranks: [
    {
      rank: Number,
      joke: String,
      name: String,
      score: Number
    }
  ]  
}
```