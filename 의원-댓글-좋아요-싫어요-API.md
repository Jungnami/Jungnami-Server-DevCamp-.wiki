#### URL
[POST] ~/like/:isLike/:comment_idx

#### 예시 URL
[POST] ~/1/3

| 메소드 | 파라미터명    | 설명             |
| ------ | ------------- | ---------------- |
| header | Content-Type  | application/json |
| header | token         | user token       |
| params | :isLike       | 좋아요 / 싫어요     |
| params | :comment_idx  | 댓글 idx          |

#### 응답예시
````json
{
    "status": 3210,
    "success": true,
    "message": "좋아요/싫어요 성공"
}
````

#### ERROR 
#### 좋아요 내역 불러오기 실패
````json
{
    "status": 3610,
    "success": false,
    "message": "좋아요 읽기 에러"
}
````

#### 이미 좋아요/싫어요 되어 있는 경우
````json
{
    "status": 3400,
    "success": true,
    "message": "이미 좋아요 되어있습니다"
}
````

#### 좋아요 실패한 경우
````json
{
    "status": 3610,
    "success": false,
    "message": "좋아요 삽입 에러"
}
````

###좋아요/싫어요 취소

#### 응답 예시
````json
{
    "status": 3210,
    "success": true,
    "message": "좋아요/싫어요 취소 성공"
}
````

#### 좋아요/싫어요 취소 실패한 경우
{
    "status": 3210,
    "success": true,
    "message": "좋아요/싫어요 취소 성공"
}