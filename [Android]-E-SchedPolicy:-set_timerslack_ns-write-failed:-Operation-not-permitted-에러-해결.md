GoogleMap 사용 중 다른 Activity를 띄웠을 경우 아래와 같은 에러 메시지가 발생한다.  
```
E/SchedPolicy: set_timerslack_ns write failed: Operation not permitted  
```

AndroidManifest.xml의 Application 아래에 아래 코드를 추가한다.  
```xml
<uses-library
      android:name="org.apache.http.legacy"
      android:required="false"/>
```

* Ref  
https://onemask514.tistory.com/28