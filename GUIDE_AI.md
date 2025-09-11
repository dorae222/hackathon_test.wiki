# AI (FastAPI) 담당자 가이드

## 역할
- Fake/Real 모드 제공
- Real 모드: PyTorch `.pth` 모델 + OpenAI API

## 실행
```bash
docker compose up -d ai
curl http://localhost:8000/health
```

## 개발 핫리로드
docker-compose.override.yml 작성:
```yaml
services:
  ai:
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    volumes:
      - ./ai-service/app:/app/app
      - ./ai-service/models:/app/models
      - ./ai-service/index:/app/index
```
```bash
docker compose up -d ai
```

## 환경 변수 (.env)
```
AI_MODE=fake|real
MODEL_PTH_PATH=/app/models/dog_resnet50_120.pth
CLASS_MAP_PATH=/app/models/id2label_120.json
OPENAI_API_KEY=sk-xxxx
OPENAI_MODEL=gpt-4o-mini
TOPK=5
```

## 체크리스트
- [ ] Fake/Real 정상 전환
- [ ] pth/클래스맵 로딩 확인
- [ ] OpenAI 키 .env에서만
