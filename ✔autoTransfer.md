| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| POST | /capital | 자동이체 관련 정보 출력 |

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
        "date": STRING,
        "userName": STRING,
        "userAccount": STRING,
        "otherName": STRING,
        "otherAccount": STRING,
        "flag": INT,
        "dueDate": STRING,
        "content": STRING
    }
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "자동이체 내역 조회 성공",
    "data": [
        {
            "date": "2020년 05월 16일 토요일",
            "userName": "박세곤",
            "userAccount": "123-**-424324",
            "otherName": "김형호",
            "otherAccount": "016-**-333333",
            "flag": 0,
            "dueDate": "2020.02.04",
            "content": "월세"
        },
        {
            "date": "2020년 05월 16일 토요일",
            "userName": "박세곤",
            "userAccount": "123-**-424324",
            "otherName": "이희수",
            "otherAccount": "945-**-131432",
            "flag": 1,
            "dueDate": "2020.02.04",
            "content": "전기세"
        },
        {
            "date": "2020년 05월 17일 일요일",
            "userName": "박세곤",
            "userAccount": "123-**-424324",
            "otherName": "조현아",
            "otherAccount": "233-**-645356",
            "flag": 1,
            "dueDate": "2020.02.13",
            "content": "휴대폰요금"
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