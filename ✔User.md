| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| POST | /user | 사용자 기본 정보 출력 |

### 
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
  "userIdx": 0
}
```
* userIdx : 사용자 인덱스


#### ㅤ
## Response

### < Response Datatype >
```json
{
    "data" :{
        "account" : STRING,
        "balance" : STRING
    }
}
```


### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "사용자 조회 성공",
    "data": {
        "account": "123-22-424324",
        "balance": "280,000"
    }
}
```

#### ㅤ
### < Fail >

- 데이터 누락
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

- 존재하지 않는 idx 값 입력
```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```