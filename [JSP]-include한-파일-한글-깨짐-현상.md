아래와 같이 include 된 파일(header.jsp)의 한글이 깨질 경우,
```jsp
<%@ include file="header.jsp" %> 
```

include된 파일(header.jsp)의 인코딩이 다르기 때문에 해당 파일에 한 번 더 적용해줘야 함.
 
include 된 파일(header.jsp)의 최상단에 아래 인코딩 코드 추가.
```jsp 
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
```