## ✔️ 목표

→ Sequelize에 다양한 옵션 알아보기

## 📖 옵션 설정

→ config.password 밑에 옵션을 설정할 수 있음

→ **timezone** : DB 시간은 기본적으로 UTC 기준이라, 한국 시간은 여기에 9시간을 더해주어야함

→ **logging** : 서버 실행 시, SQL문이 실행되는 로그를 제거할 수 있음  

```tsx
// model
sequelize = new Sequelize(
    config.database,
    config.username,
    config.password,


    {
      host: config.host,   // host 주소
      dialect: 'mysql',    // db 종류
      timezone: '+09:00',  // 한국시간 설정
      logging: false       // 디버깅시 log 제거
    },
    config
  );
```

> 참고 자료  

https://sequelize.org/master/manual/getting-started.html