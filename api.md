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
    score: Number // 1~5 のスコア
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
    name: String, // ダジャレを発言した人の名前
    sentence: String, // ダジャレ
    score: Number, // ダジャレのスコア（1~5）
}
```
#### Response
None