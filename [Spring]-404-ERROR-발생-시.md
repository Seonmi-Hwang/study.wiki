index.html -> web.xml  
아래 사항들을 확인하자.


#### 설정파일에 중복된 코드가 없는지
welcome file이 중복되어서 문제가 생긴 적이 있다.

#### index.html의 url이 잘 설정되었는지
1. url=/index 이렇게 하면 절대경로이므로 주의 (url=index로 바꿔보자)
2. url=/index.do 는 안됨. 아마 index.html이 index.do url로 요청되는 듯함. 