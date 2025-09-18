# 02 API Spec

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 개요
이미지 업로드 기반 품종 분류, 유사 이미지 검색, 그리고 텍스트 기반 입양 문구 생성을 제공하는 REST API.
모든 응답은 JSON이며 표준 응답 래퍼 적용을 권장합니다.

### 표준 응답 형태(제안)
```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": { "requestId": "uuid", "tookMs": 120 }
}
```
에러 시:
```json
{
  "success": false,
  "data": null,
  "error": { "code": "AI_MODEL_LOAD_FAIL", "message": "모델 로딩 실패" },
  "meta": { "requestId": "uuid" }
}
```

## 2. 인증
현재 해커톤 단계로 별도 인증 없음. 추후 API Key / JWT 적용 가능.

## 3. 공통 헤더
| 헤더 | 설명 | 필수 |
|------|------|------|
| Content-Type | 요청 컨텐츠 타입 | 엔드포인트별 |
| X-Request-Id | 클라이언트 생성 요청 추적 ID | 선택 |

## 4. 엔드포인트 상세

### 4.1 품종 분류
- **POST** `/api/v1/dogs/classify`
- 설명: 업로드된 강아지 이미지를 분석하여 품종을 분류
- 요청: `multipart/form-data` (필드명: `file`)
- 응답 예시:
```json
{ "breed": "Poodle", "confidence": 0.98 }
```
- 에러 케이스:
  - 400: 파일 누락
  - 415: 지원되지 않는 확장자
  - 500: 모델 추론 실패

### 4.2 유사 이미지 검색
- **POST** `/api/v1/dogs/search-similar`
- 설명: 업로드된 이미지와 유사한 강아지 이미지 목록 반환 (Top-K)
- 요청: `multipart/form-data` (필드명: `file`)
- 응답 예시:
```json
{ "results": [ { "id": 1, "img_url": "https://.../1.jpg", "score": 0.92 } ] }
```
- 에러 케이스: 위와 동일 + 404(인덱스 비어있음)

### 4.3 입양 문구 생성
- **POST** `/api/v1/text/adoption-copy`
- 설명: 강아지 정보(JSON)로 홍보 문구 자동 생성
- 요청 예시:
```json
{ "name": "초코", "breed": "푸들", "age": 2 }
```
- 응답 예시:
```json
{ "copy": "초코는 사랑스러운 2살 푸들이에요!" }
```
- 에러 케이스:
  - 400: 필드 누락
  - 502: OpenAI API 호출 실패 (폴백 메시지)

### 4.4 내부 헬스체크
- **GET** `/ai/health`
- 설명: AI 서비스 상태 확인
- 응답 예시:
```json
{ "status": "ok" }
```

## 5. 에러 코드 표 (제안)
| 코드 | HTTP | 설명 |
|------|------|------|
| INVALID_FILE | 400 | 파일 누락/손상 |
| UNSUPPORTED_MEDIA | 415 | 지원하지 않는 확장자 |
| MODEL_LOAD_FAIL | 500 | 모델 로딩 실패 |
| INFERENCE_FAIL | 500 | 추론 실패 |
| OPENAI_FAIL | 502 | OpenAI 호출 중 오류 |
| INDEX_EMPTY | 404 | 유사 검색 인덱스 없음 |

## 6. 추적/로깅 필드 (제안)
| 필드 | 용도 |
|------|------|
| requestId | 전체 요청 체인 추적 |
| tookMs | 처리 시간 밀리초 |
| service | 처리 서비스 명 (spring/ai) |

## 7. 향후 추가 예정
| 기능 | 설명 |
|------|------|
| 다중 이미지 배치 분류 | 여러 이미지 동시 처리 |
| 비동기 처리 | 대기 시간 긴 작업 큐 처리 |
| WebSocket 진행률 | 실시간 처리 상태 전송 |

## 8. 테스트 예시 (curl)
```bash
# 품종 분류 (through Nginx)
echo "curl classify" && curl -F "file=@dog.jpg" http://localhost:8080/api/v1/dogs/classify

# 유사 이미지 검색
curl -F "file=@dog.jpg" http://localhost:8080/api/v1/dogs/search-similar

# 입양 문구 생성
curl -H 'Content-Type: application/json' -d '{"name":"초코","breed":"푸들","age":2}' http://localhost:8080/api/v1/text/adoption-copy
```
