# 03 Dev HowTo

## 공통
```bash
cp .env.example .env
docker compose build
docker compose up -d
```

## 프론트
- `frontend/` 수정 → 새로고침

## Spring
```bash
cd backend-spring
./gradlew bootRun
```

## AI
- override: uvicorn --reload
- `curl http://localhost:8000/health`

## 트러블슈팅
- 로그: `docker compose logs -f nginx|spring|ai`
- 포트 충돌 시 .env 수정
