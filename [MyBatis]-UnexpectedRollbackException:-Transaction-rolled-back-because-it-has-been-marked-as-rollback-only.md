```
UnexpectedRollbackException: Transaction rolled back because it has been marked as rollback-only
```

나의 경우 위와 같은 에러가 발생했을 때, **다중 쿼리를 transaction으로 실행하려고 했을 때** 발생했다.  
다중 쿼리를 다른 메소드로 **쪼개주니** 정상적으로 transaction이 실행되었다.
