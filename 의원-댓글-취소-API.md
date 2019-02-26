#### URL

[POST] ~/reply/notify

| 메소드 | 파라미터명    | 설명             |
| ------ | ------------- | ---------------- |
| header | token | 유저 token            |
| header | Content-Type  | application/json |
| body | reply_idx  | 댓글 인덱스 |



#### 응답예시

```json
{
    "status": 3200,
    "success": true,
    "message": "신고하기 성공"
}
```

#### 응답예시 - 이미 신고했을 때

```json
{
    "status": 3420,
    "success": false,
    "message": "이미 신고하셨습니다"
}
```

#### 신고하기 트렌젝션 에러
````json
{
    "status": 3640,
    "success": false,
    "message": "신고하기 트렌젝션 에러"
}
````