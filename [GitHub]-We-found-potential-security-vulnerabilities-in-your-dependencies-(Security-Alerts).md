## GitHub에서 Insights > Dependency Graph 에서 보이는 화면

![githubSecurityError](https://user-images.githubusercontent.com/50273050/80952123-20536000-8e34-11ea-83b3-49d372352204.JPG)

![githubSecurityError_2](https://user-images.githubusercontent.com/50273050/80952131-221d2380-8e34-11ea-834b-fc065701e124.JPG)

## Git Bash에서 Push할 때 보이는 화면

![image](https://user-images.githubusercontent.com/50273050/80952088-10d41700-8e34-11ea-951e-3f548b4c9cf4.png)

## 발생 이유
"Security alerts" 기능은 Dependency Graph에서 얻은정보를 토대로  
외부 라이브러리중 보안이슈가 있는 라이브러리를 표시하고 버전 업그레이드해야할 내용을 알려줌 

## 해결 방법 
Insights > Dependency Graph 에 가서 두 번째 사진에서 Known security vulnerability in 부분을 클릭하여  
어떤 부분을 어떻게 upgrade해야 하는지 확인 후 pom.xml를 수정  

![solve](https://user-images.githubusercontent.com/50273050/80952147-29443180-8e34-11ea-93bb-d44c3b8bbd3f.JPG)