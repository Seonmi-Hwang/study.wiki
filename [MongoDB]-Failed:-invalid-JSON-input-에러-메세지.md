## 에러 메세지
![image](https://user-images.githubusercontent.com/50273050/80918513-63fc8a00-8da0-11ea-8b2d-0daf186b2052.png)

## 해결방안
**1. key에 모두 ""를 붙여준다.**

* **원본**
![image](https://user-images.githubusercontent.com/50273050/80918565-9efebd80-8da0-11ea-84de-55f149a728b5.png)

* **수정본**
![image](https://user-images.githubusercontent.com/50273050/80918551-927a6500-8da0-11ea-877b-12bbd083be4d.png)

* **결과**
![image](https://user-images.githubusercontent.com/50273050/80918584-b2118d80-8da0-11ea-8b59-8f37f51c6c09.png)

<hr>

**2. 원본 파일 상태에서 명령어에 --legacy를 추가한다.**  (So 간단..!)  

* **결과**
![image](https://user-images.githubusercontent.com/50273050/80918714-5b588380-8da1-11ea-9e99-de8a1450543d.png)

## 이유
mongodb 4.2의 Json v2.0의 기본 인식은 다음과 같은 형식이어야 함.
```json
"_id" : {"$oid" : "5be19b932ab79c00013074ed"}
```
그러나 원래 데이터 형식이 아래와 같은 형식이었기 때문에 에러가 났던 것.
```json
"_id" : ObjectId("5be19b932ab79c00013074ed")
```

### REF
https://www.codeleading.com/article/42542778012/;jsessionid=66B1DF3BA8A3E430CED6CA19A9DEBD01