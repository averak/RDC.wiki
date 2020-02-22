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
    score: Number,
}
```
#### Response
None