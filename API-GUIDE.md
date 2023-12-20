# ✅ 친구
## 친구 신청하기
- 다른 회원에게 친구를 신청할 수 있는 엔드포인트입니다.

```JavaScript
POST /friendship
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Request Body

```json
{
    "toMemberId": 1
}
```

|Name|Type|Description|Constraint
|:----:|:----:|:---:|:--:|
|**toMemberId**|Long|친구 신청 보낼 회원의 ID|Not Null|

## 친구 신청 수락하기
- 다른 회원이 보낸 친구 신청을 수락할 수 있는 엔드포인트입니다.
- 수락 시, 친구 상태로 관계가 갱신됩니다.

```JavaScript
POST /friendship/manage
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Request Body

```json
{
    "fromMemberId": 1
}
```

|Name|Type|Description|Constraint
|:----:|:----:|:---:|:--:|
|**fromMemberId**|Long|나에게 친구 신청을 보낸 회원의 ID|Not Null|

## 내가 친구 신청한 회원 조회하기
- 내가 친구 신청을 보낸 회원을 조회할 수 있는 엔드포인트입니다.
- 상대방이 아직 수락하지 않아, 아직 친구가 아닌 회원만 조회합니다.

```JavaScript
POST /friendship/to-members
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response
```json
{
    [
        {
            "memberId": 1,
            "memberName": "name11",
            "createdAt": 2023-12-18
        },
        {
            "memberId": 2,
            "memberName": "name22",
            "createdAt": 2023-12-07
        }
    ]   
}
````

## 나에게 친구 신청한 회원 조회하기
- 나에게 친구 신청을 보낸 회원을 조회할 수 있는 엔드포인트입니다.
- 내가 아직 수락하지 않아, 아직 친구가 아닌 회원만 조회합니다.

```JavaScript
POST /friendship/from-members
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response
```json
{
    [
        {
            "memberId": 1,
            "memberName": "name11",
            "createdAt": 2023-12-18
        },
        {
            "memberId": 2,
            "memberName": "name22",
            "createdAt": 2023-12-07
        }
    ]   
}
````

## 친구인 회원 조회하기
- 나와 친구 관계인 회원을 조회할 수 있는 엔드포인트입니다.
- 나 혹은 상대방이 수락하여, 현재 친구인 회원을 조회합니다.

```JavaScript
POST /friendship/friends
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response
```json
{
    [
        {
            "memberId": 1,
            "memberName": "name11",
            "createdAt": 2023-12-18
        },
        {
            "memberId": 2,
            "memberName": "name22",
            "createdAt": 2023-12-07
        }
    ]   
}
````
# ✅ 노래
## 저장된 노래 정보 조회
```text
get /track?page=0&size=10
Host : localhost:8080
Content-type : application/json
```

### Response
```json
[
    {
        "id": 1,
        "rank": 1,
        "uri": "spotify:track:6b2oQwSGFkzsMtQruIWm2p",
        "name": "Track Name 1",
        "source": "SM"
    },
    {
        "id": 2,
        "rank": 2,
        "uri": "spotify:track:4y4spB9m0Q6026KfkAvy9C",
        "name": "Track Name 2",
        "source": "JYP"
    }
]
```


# ✅ 아티스트
## 사용자가 좋아요 한 아티스트 조회
```text
get /artist/liked
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response

```json
200 OK
{
    [
        {
            "artistId": 1,
            "artistName": "BTS"
        },
        {
            "artistId": 6,
            "artistName": "IVE"
        }
    ]   
}
````

## 아티스트 좋아요
```text
POST /artist/like/{artistId}
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response

```json
200 OK
````

## 아티스트 좋아요 취소
```text
DELETE /artist/like/{artistId}
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Response

```json
200 OK
````
