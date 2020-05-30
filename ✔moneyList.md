| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | user/moneyList | 입출금 정보 출력 |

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
    "data" :
    {
        "moneylistIdx" : INT,
        "flag" : INT,
        "account" : STRING,
        "sender" : STRING,
        "money" : STRING,
        "time" : STRING,
        "balance" : STRING
    }
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "거래 내역 조회 성공",
    "data": {
        "result": [
            {
                "moneyListIdx": 0,
                "flag": 0,
                "account": "0000-123-111111",
                "other": "현아",
                "amount": "50,000",
                "balance": "230,000",
                "time": "15:36:13",
                "date": "2020.05.30",
                "userIdx": 0
            },
            {
                "moneyListIdx": 1,
                "flag": 1,
                "account": "0000-321-222222",
                "other": "세영",
                "amount": "50,000",
                "balance": "280,000",
                "time": "17:12:57",
                "date": "2020.05.30",
                "userIdx": 0
            },
            {
                "moneyListIdx": 2,
                "flag": 2,
                "account": "0000-456-777777",
                "other": "우리",
                "amount": "20,000",
                "balance": "260,000",
                "time": "18:00:34",
                "date": "2020.05.31",
                "userIdx": 0
            }
        ]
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
    "message": "필요한 값이 없습니다."
}
```

- 서버 내부 오류
```json
{
    "status": 500,
    "success": false,
    "message": "입출금 내역 조회 실패"
}
```