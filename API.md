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