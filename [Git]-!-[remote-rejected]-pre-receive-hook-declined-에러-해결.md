### Push Error  
본격적인 유니티 프로젝트를 push하려는 순간 에러 발생  

![image](https://user-images.githubusercontent.com/50273050/71324074-c8b7f600-251d-11ea-98aa-e648543f90cf.png)

위와 같은 에러가 이 전에는 이런 에러가 없었으나 갑자기 생겼음.  
pull을 하지 않고 push를 해서 그런건가 싶어서 pull을 하고 다시 했는데 역시 같은 에러가 발생.  

### 해결방안  
프로젝트 Settings > Repository > Protected Branches 설정 > master 브랜치 설정 부분에 Unprotect를 설정.