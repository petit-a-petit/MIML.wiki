# 친구
## 기능명
```JavaScript
POST /pet/profile
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Request Body

```json
{
    "type": "양이",
    "name" : "뀨류류륭",
    "age" : 37,
    "sex" : "MALE",
    "bio" : "holy",
    "startTempProtectedDate" : "1999-11-07"
}
```

|Name|Type|Description|Constraint
|:----:|:----:|:---:|:--:|
|**type**|String|반려동물 종류|Not Null<br>현재 자유형식(변경 가능)<br>가이드라인 : 강아지, 고양이, ETC...|
|**name**|String|반려동물 이름|Not Null<br>한/영 30자 이내 특수문자 불가능|
|**age**|Integer|반려동물 나이|Not Null<br> 1 ~ 100 사이의 양의 정수|
|**sex**|String|반려동물 성별|Not Null<br>`MALE` 또는 `FEMALE` 중 하나로 요청|
|**startTemp<br>ProtectedDate**|LocalDateTime|임시보호 시작일|Not Null<br>`yyyy-MM-dd` 형식 요청|
|**bio**|String|반려동물 소개|Nullable<br>300자 이내 요청|

### Response

```json
{
    "petId": 2,
    "petName": "뀨류류륭",
    "isSuccess": true,
    "timestamp": "2023-08-04T11:19:32.595023"
}
````

# 아티스트
## 사용자가 좋아요 한 아티스트 조회
```text
get /artist/liked
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Request Body

```json
{
    
}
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

### Request Body

```json
{

}
```

### Response

```json
200 OK
{

}
````

## 아티스트 좋아요 취소
```text
DELETE /artist/like/{artistId}
Host : localhost:8080
Authorization : Bearer ${ACCESS_TOKEN}
Content-type : application/json
```

### Request Body

```json
{

}
```

### Response

```json
200 OK
{

}
````
