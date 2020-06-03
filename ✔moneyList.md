| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| POST | /user/moneyList | 최근 n개월 내 입출금 정보 출력 |

### 
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body
#### 1) 1개월 내 거래 내역 확인

```json
{
  "userIdx": 0,
  "periodFlag": 1
}
```

#### 2) 3개월 내 거래 내역 확인
```json
{
  "userIdx": 0,
  "periodFlag": 3
}
```

#### 3) 6개월 내 거래 내역 확인
```json
{
  "userIdx": 0,
  "periodFlag": 6
}
```

#### 4) 1년 내 거래 내역 확인
```json
{
  "userIdx": 0,
  "periodFlag": 12
}
```
* userIdx : 사용자 인덱스
* periodFlag : 기간 필터링을 위한 flag (1,3,6,12 중 하나)



#### ㅤ
## Response

### < Response Datatype >
```json
{
    "data" :[
        {
            "flag": INT,
            "account": STRING,
            "other": STRING,
            "amount": STRING,
            "balance": STRING,
            "time": STRING,
            "date": STRING
        }
    ]
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "거래 내역 조회 성공",
    "data": [
        {
            "flag": 0,
            "account": "0000-123-111111",
            "other": "현아",
            "amount": "50,000",
            "balance": "230,000",
            "time": "15:36:13",
            "date": "2019년 06월 30일 일요일"
        },
        {
            "flag": 1,
            "account": "123-22-424324",
            "other": "세영",
            "amount": "50,000",
            "balance": "280,000",
            "time": "17:12:57",
            "date": "2019년 07월 13일 토요일"
        },
        {
            "flag": 2,
            "account": "0000-456-777777",
            "other": "우리",
            "amount": "20,000",
            "balance": "260,000",
            "time": "18:00:34",
            "date": "2020년 01월 28일 화요일"
        },
        {
            "flag": 1,
            "account": "123-22-424324",
            "other": "아영",
            "amount": "20,000",
            "balance": "130,000",
            "time": "12:23:34",
            "date": "2020년 03월 17일 화요일"
        },
        {
            "flag": 2,
            "account": "0011-333-777777",
            "other": "현세",
            "amount": "30,000",
            "balance": "260,000",
            "time": "18:00:34",
            "date": "2020년 05월 03일 일요일"
        }
    ]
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

- 존재하지 않는 periodFlag 값 입력
```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 기간 설정값입니다."
}
```