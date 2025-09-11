# Spring Boot 담당자 가이드

## 역할
- 프론트 요청을 `/api/*` 에서 수신 → FastAPI 포워딩 → 응답 반환
- Swagger 제공(`/swagger`)
- 예외 처리 및 로깅

## 실행
```bash
cd backend-spring
./gradlew bootRun
```
Swagger: http://localhost:8080/swagger

## 도커 실행
```bash
docker compose up -d spring
```

## 체크리스트
- [ ] `/swagger` 정상 동작
- [ ] 업로드 사이즈 제한 Nginx(25m)
- [ ] FastAPI 연결 오류시 502 반환
