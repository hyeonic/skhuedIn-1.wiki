### **DB 설정**

우선 h2 Database를 다룬로드한다.

spring boot 2.4.4 기준으로 h2의 version은 1.4.200이 권장된다.

[www.h2database.com/html/main.html](https://www.h2database.com/html/main.html)

윈도우 버전을 기준으로, 다운이 완료되면 압축을 풀어준다.

![https://blog.kakaocdn.net/dn/dFZd7x/btqWU8nZ013/N4uDEEsYM50jm03tlbyi1K/img.png](https://blog.kakaocdn.net/dn/dFZd7x/btqWU8nZ013/N4uDEEsYM50jm03tlbyi1K/img.png)

압축이 풀린 h2 파일

bin 디렉토리의 h2.bat 파일을 실행시켜주면 연결을 위한 창이 뜬다.

![https://blog.kakaocdn.net/dn/cBvFrV/btqWVSLXVw9/B1uheeLq4fmUuxspsdP1j1/img.png](https://blog.kakaocdn.net/dn/cBvFrV/btqWVSLXVw9/B1uheeLq4fmUuxspsdP1j1/img.png)

database 생성을 위해 JDBC URL을 위와 같이 적어준다.

- **jdbc:h2:~/{파일이름}**

최소 한번은 작성해야 해당 user 디렉토리에 파일이 생성된다.

~ 이 의미하는 것은 윈도우나 리눅스의 user 디렉토리를 의미하는 ~ 이다. ~ 디렉토리 하위에 db파일을 생성한다는 의미이다.

![https://blog.kakaocdn.net/dn/yjwCP/btqWX4rjFuZ/66xhy7W4XQYxBGhh3SqJFK/img.png](https://blog.kakaocdn.net/dn/yjwCP/btqWX4rjFuZ/66xhy7W4XQYxBGhh3SqJFK/img.png)

등록된 user 디렉토리안에 생성된 파일을 확인 할 수 있다.

이후 부터는 **jdbc:h2:tcp://localhost/~/{파일이름}** 를 통하여 접속한다.

application.yml에 datasource를 채워준다.
```yml 
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/skhuedin
    username: sa
    password:
    driver-class-name: org.h2.Driver
```

