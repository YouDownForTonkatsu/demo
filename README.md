# Spring Boot + MyBatis 연습 프로젝트

Spring Boot에서 MyBatis로 MariaDB에 연결해 CRUD를 연습한 프로젝트입니다.

## 내용

- JSP · Thymeleaf 화면 연결 (`/home`, `/homehtml`, `/TestJsp`)
- MyBatis Mapper XML로 사용자 목록 조회 · 추가 · 삭제 (`/Test`)
- Controller → Service → Mapper 계층 구조

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| Backend | Java 17 · Spring Boot · MyBatis |
| Database | MariaDB |
| View | JSP · Thymeleaf |

## 실행 방법

DB 접속 정보는 환경 변수로 넣습니다.

```bash
export DB_URL=jdbc:mariadb://localhost:3306/test
export DB_USERNAME=root
export DB_PASSWORD=비밀번호
./mvnw spring-boot:run
```
