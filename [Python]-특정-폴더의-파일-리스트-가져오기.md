#### 다음과 같이 실행하는 .py 파일과 불러오는 폴더는 같은 폴더에 존재한다고 가정한다.  
![image](https://user-images.githubusercontent.com/50273050/71320283-6c88ae00-24ec-11ea-8ec9-d76d8848c0c5.png)

#### testDigits 폴더의 내부는 다음과 같다.  
![image](https://user-images.githubusercontent.com/50273050/71320301-b4a7d080-24ec-11ea-9fc8-526f43d538e4.png)

#### Student20170995.py
```python
from os import listdir

fileNameList = listdir('testDigits')
m = len(fileNameList)

for i in range(m): # 파일의 개수만큼 반복
  fileNameStr = fileNameList[i]
  answer = int(fileNameStr.split('_')[0]) # 파일 이름의 일부 가져오기
...
```

Ref
https://itholic.github.io/python-listdir-glob/