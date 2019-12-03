## Error1

```
Traceback (most recent call last):  
  File "/usr/bin/pip3", line 9, in <module>  
    from pip import main  
ImportError: cannot import name 'main'  
```

sudo pip install pip –upgrade 같은 명령으로 무심코 시스템 pip를 업그레이드 한 것이 원인.  
pip 10.x은 내부적으로 위치해야 할 곳을 정하게 되어 있으며,   
pip3 명령은 pip에 의해 관리되는 파일이 아니라 패키지 관리자에 의해 제공되는 파일.  

시스템 pip를 업그레이드 하지 않고 virtualenv를 사용하고 싶다면 아래의 명령으로 pip3를 복구해야 함.
```
sudo python3 -m pip uninstall pip && sudo apt install python3-pip --reinstall
```

## Error2
![pip_error](https://user-images.githubusercontent.com/50273050/70045138-f1c42580-1606-11ea-8b59-0e5399f39512.JPG)  

* 해결방안
1. 재부팅
1. 위 방법이 안될 시 삭제  
```
rm -rf /var/lib/dpkg/lock-frontend
```


### Ref   
https://devlog.jwgo.kr/2018/05/26/pip3-error-on-ubuntu/  
https://kwange.tistory.com/217#recentComments