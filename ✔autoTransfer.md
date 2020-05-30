| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | capital | 자동이체 관련 정보 출력 |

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
        "date" : STRING,
        "flag" : INT,
        "dueDate" : STRING,
        "senderName" : STRING,
        "account" : STRING,
        "receiverName" : STRING,
        "content" : STRING

    }
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "자동이체 정보 출력 성공",
    "data" : [
        {
        "date" : "2020년 05월 16일 토요일",
        "flag" : 0,
        "dueDate" : "2020.02.04",
        "userName" : "이희수",
        "userAccount" : "43553-**-***902",
        "otherName" : "김형호",
        "otherAccount" : "016-21-0***",
        "content" : "월세"

    },
    {
        "date" : "2020년 05월 16일 토요일",
        "flag" : 1,
        "dueDate" : "2020.02.04",
        "userName" : "이희수",
        "userAccount" : "43553-**-***902",
        "otherName" : "예스코",
        "otherAccount" : "946-81-7***",
        "content" : "전기세"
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