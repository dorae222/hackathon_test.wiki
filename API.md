# API Guide

본 문서는 프론트 ←→ Spring Boot ←→ FastAPI 간 REST 계약을 정의합니다.

## 공통 규칙
- Content-Type: JSON (`application/json`) 또는 `multipart/form-data`
- 성공: 200 OK, 실패: 4xx/5xx + `{ "error": { "code", "message", "details" } }`
- 타임아웃 권장: 15초(프론트), 30초(백엔드→AI)

## 1) 품종 분류
POST `/api/v1/dogs/classify?top_k=5`

Response:
```json
{
  "top1": { "label": "Beagle", "score": 0.92 },
  "topk": [
    { "label": "Beagle", "score": 0.92 },
    { "label": "Pug", "score": 0.05 }
  ],
  "inference_ms": 123
}
```

## 2) 유사 이미지 검색
POST `/api/v1/dogs/search-similar?top_k=8`

Response:
```json
{
  "results": [
    { "image_id": "123", "breed": "Beagle", "url": "https://...", "similarity": 0.91 }
  ]
}
```

## 3) 입양 문구 생성
POST `/api/v1/text/adoption-copy`

Response:
```json
{ "copy": "비글 친구, 활발한 성격으로 금방 친해져요. 따뜻한 가족을 기다립니다." }
```

## FastAPI 디버그 엔드포인트
GET `/ai/health` → `{ "status": "ok", "mode": "fake|real" }`
