![InkedScreenshot_1577354282_LI](https://user-images.githubusercontent.com/50273050/71471129-f1880600-2811-11ea-8513-b3aa42e7e72f.jpg)

```java
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    getSupportActionBar().setDisplayHomeAsUpEnabled(true); // 버튼 만들기
}

@Override
public boolean onOptionsItemSelected(MenuItem item)
{
    switch (item.getItemId()){
        case android.R.id.home:
            onBackPressed(); // 버튼 기능 만들기
            return true;
    }
    return super.onOptionsItemSelected(item);
}
```

* **Ref**  
**Action Bar에 대한 여러가지 사용법을 잘 담아낸 블로그이다.**  
https://itpangpang.xyz/326