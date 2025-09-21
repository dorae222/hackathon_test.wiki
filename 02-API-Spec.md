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

### 4.1 품종 분류 (Spring Boot API)
- **POST** `/api/v1/dogs/classify`
- **실제 구현:** `/classify` (Spring ImgController)
- 설명: 업로드된 강아지 이미지를 분석하여 품종을 분류 (Spring → FastAPI 연동)
- 요청: `multipart/form-data` (필드명: `image`)
- 응답 예시:
```json
{ "top": ["Poodle", "Golden Retriever", "Labrador"], "scores": [0.98, 0.85, 0.72], "probs": [0.98, 0.85, 0.72] }
```
- 에러 케이스:
  - 400: 파일 누락
  - 415: 지원되지 않는 확장자
  - 500: 모델 추론 실패
  
### 4.2 체크리스트 제출 (Spring Boot API)  
- **POST** `/api/v1/checklist`
- **실제 구현:** `/checklist` (Spring ChecklistController)
- 설명: 사용자 반려동물 체크리스트를 제출하고 맞춤형 추천을 받음
- 요청: `application/json`
```json
{
  "gender": "남성",
  "housing": "yard",
  "family": "혼자",
  "time_with_pet": "4-6시간",
  "walking_freq": "매일"
}
```
- 응답: Vision 및 Chatbot API 결과 조합

## 5. AI 서비스 API (직접 접근)

### 5.1 동물 목록 조회 (FastAPI)
- **GET** `/ai/animals` 
- 설명: 보호소 동물 목록을 stable ID와 함께 조회
- 응답 예시:
```json
[{
  "id": 0,
  "info": [["이름", "멍멍이"], ["품종", "믹스견"], ["성별", "수컷"]],
  "gallery": ["/ai/images/240109163101.jpg"],
  "thumbnail": "/ai/images/240109163101.jpg"
}]
```

### 5.2 특정 동물 정보 (FastAPI)
- **GET** `/ai/animals/{animal_id}`
- 설명: 특정 동물의 상세 정보 조회
- 응답: 위와 동일한 단일 객체

### 5.3 이미지 서빙 (FastAPI)  
- **GET** `/ai/images/{filename}`
- 설명: 로컬 이미지 파일 서빙 (FileResponse)

### 5.4 품종 분류 (FastAPI 직접)
- **POST** `/ai/classify`
- 요청: `multipart/form-data` (필드명: `image`)
- 쿼리: `top_k` (기본값: 3)
- 응답 예시:
```json
{ "top": ["Poodle", "Golden Retriever"], "scores": [0.98, 0.85], "probs": [0.98, 0.85] }
```

## 6. 챗봇 API

### 6.1 체크리스트 저장
- **POST** `/ai/chat/checklist`
- 설명: 사용자 체크리스트를 메모리에 저장 (개발용)

### 6.2 일반 채팅
- **POST** `/ai/chat`
- 요청 예시:
```json
{
  "system_prompt": "당신은...",
  "messages": [{"role": "user", "content": "안녕하세요"}],
  "model": "gpt-4o-mini"
}
```

### 6.3 동물별 맞춤 채팅
- **POST** `/ai/chat/animal/{animal_id}`
- 설명: 특정 동물 정보를 바탕으로 시스템 프롬프트 자동 생성
- 요청 예시:
```json
{
  "messages": [{"role": "user", "content": "이 아이는 어떤 성격인가요?"}]
}
```

## 7. 에러 코드 표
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

### Spring Boot API 테스트
```bash
# 품종 분류 (through Nginx)
curl -X POST -F "image=@dog.jpg" http://localhost:8085/api/v1/dogs/classify

# 체크리스트 제출
curl -X POST -H "Content-Type: application/json" \
  -d '{"housing":"yard","gender":"남성","family":"혼자"}' \
  http://localhost:8085/api/v1/checklist
```

### AI 서비스 직접 테스트
```bash  
# 동물 목록
curl http://localhost:8085/ai/animals

# 특정 동물 정보
curl http://localhost:8085/ai/animals/0

# 품종 분류 (직접)
curl -X POST -F "image=@dog.jpg" -F "top_k=5" http://localhost:8085/ai/classify

# 헬스체크
curl http://localhost:8085/ai/health
```

### 챗봇 API 테스트
```bash
# 일반 채팅
curl -X POST -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"안녕하세요"}]}' \
  http://localhost:8085/ai/chat

# 동물별 맞춤 채팅  
curl -X POST -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"이 아이 성격은?"}]}' \
  http://localhost:8085/ai/chat/animal/0
```

## 9. 프론트엔드 페이지 매핑

| 페이지 | 파일 | 주요 API 호출 |
|--------|------|---------------|
| 메인 | `index.html` | - |
| 업로드 | `upload.html` | POST `/api/v1/dogs/classify` |
| 분석 중 | `analyzing.html` | - |
| 목록 | `listpage.html` | GET `/ai/animals` |
| 체크리스트 | `checklist.html` | POST `/api/v1/checklist` |
| 채팅 | `chatbot.html` | POST `/ai/chat/animal/{id}` |
| 메인 대시보드 | `main.html` | 종합 뷰 |

## 10. 개발/디버깅 팁

### 서비스별 로그 확인
```bash
# 전체 로그
docker compose logs -f

# 서비스별 로그
docker compose logs -f spring
docker compose logs -f ai-vision  
docker compose logs -f ai-chatbot
docker compose logs -f nginx
```

### API 응답 시간 측정
```bash
curl -w "@curl-format.txt" -o /dev/null -s http://localhost:8085/ai/health
```
`curl-format.txt` 내용:
```
     time_namelookup:  %{time_namelookup}\n
        time_connect:  %{time_connect}\n
     time_appconnect:  %{time_appconnect}\n
    time_pretransfer:  %{time_pretransfer}\n
       time_redirect:  %{time_redirect}\n
  time_starttransfer:  %{time_starttransfer}\n
                     ----------\n
          time_total:  %{time_total}\n
```

# 유사 이미지 검색
curl -F "file=@dog.jpg" http://localhost:8085/api/v1/dogs/search-similar

# 입양 문구 생성
curl -H 'Content-Type: application/json' -d '{"name":"초코","breed":"푸들","age":2}' http://localhost:8085/api/v1/text/adoption-copy
```
