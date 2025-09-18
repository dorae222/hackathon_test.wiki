# 01 Architecture

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 시스템 개요
강아지 품종 분류, 유사 이미지 검색, 입양 문구 생성 등 AI 기능을 제공하는 웹 서비스. 모든 구성요소는 Docker Compose로 오케스트레이션되며 Nginx가 외부 진입점(Reverse Proxy) 역할을 수행.

## 2. 컴포넌트 개요
| 컴포넌트 | 기술 | 역할 | 주요 포트 |
|----------|------|------|-----------|
| Nginx | Nginx | 정적 자원 서빙, 리버스 프록시 | 80 (host 8080) |
| Web (Browser) | HTML/CSS/JS (Bootstrap) | 사용자 인터페이스 | - |
| Spring API | Spring Boot (Java) | 비즈니스 로직, API 게이트웨이 | 8080 (host 8081) |
| AI Service | FastAPI (Python) | 이미지 분류, 유사 검색, 문구 생성 | 8000 |
| 모델/인덱스 | PyTorch, 임베딩 인덱스 | 추론 및 유사도 검색 | - |

## 3. 네트워크 및 요청 흐름
```
[Browser]
   ↓ (HTTP /api/...)
[Nginx]
   ↓ (프록시)
[Spring Boot] --(gRPC/HTTP 내부 호출 대체 가능)--> [FastAPI]
   ↑ 결과 조립
[Browser]
```
1. 사용자가 이미지를 업로드 (multipart/form-data)
2. Nginx → Spring 전달
3. Spring이 AI 필요 시 FastAPI 호출 (HTTP POST)
4. FastAPI: (모델 로딩 → 추론 → 결과 JSON) 반환
5. Spring: 응답 스키마 가공 후 최종 응답

### 시퀀스 다이어그램(논리)
```
User -> Nginx: POST /api/v1/dogs/classify
Nginx -> Spring: /api/v1/dogs/classify
Spring -> FastAPI: /internal/classify (image)
FastAPI -> Model: infer(image)
Model --> FastAPI: breed, confidence
FastAPI --> Spring: {breed, confidence}
Spring --> User: {breed, confidence, requestId}
```

## 4. 데이터 처리 파이프라인
| 단계 | Spring | FastAPI | 비고 |
|------|--------|---------|------|
| 유효성 검사 | 파일 존재/확장자 체크 | 이미지 디코딩 | 415/400 처리 |
| 전처리 | (옵션) MIME 검증 | Resize/Normalize | GPU 가능 |
| 추론 | (없음) | 모델 forward | Torch no_grad |
| 후처리 | 스코어 필터링 | 소프트맥스/Top-K | TOPK=.env |
| 응답 구성 | 표준 JSON | - | 트레이싱 ID 포함 권장 |

## 5. 환경 변수 (요약)
| 변수 | 설명 | 예시 |
|------|------|------|
| MODEL_PTH_PATH | PyTorch 모델 경로 | /app/models/dog_resnet50_120.pth |
| CLASS_MAP_PATH | id→label 매핑 | /app/models/id2label_120.json |
| OPENAI_MODEL | 문구 생성 모델 | gpt-4o-mini |
| TOPK | 유사 검색 반환 개수 | 5 |

(전체 목록은 `GUIDE_AI.md` 참고)

## 6. 비기능 요구사항
| 구분 | 목표 |
|------|------|
| 성능 | 단일 추론 < 1s (CPU 기준), 캐싱 고려 |
| 가용성 | 재시작 후 30s 내 정상화 |
| 확장성 | AI, Spring 수평 확장 (로드밸런서 전제) |
| 보안 | 외부에서 AI 직접 접근 차단 (Nginx 라우팅 제한) |
| 관측성 | 요청 ID 로깅 + 에러율 추적 |

## 7. 보안 고려
- 업로드 파일 확장자/크기 제한 (Nginx + Spring 레벨)
- 추후 인증/인가(토큰, API Key) 미들웨어 삽입 용이한 구조 유지
- OpenAI Key는 절대 Git에 커밋 금지, `.env` / Secret Manager 사용

## 8. 확장/개선 아이디어
| 영역 | 제안 |
|------|------|
| 모델 서빙 | TorchScript 또는 ONNX 변환 후 최적화 |
| 캐싱 | 동일 이미지 해시 기반 결과 캐시 레이어 |
| 모니터링 | Prometheus + Grafana 지표 수집 (추론 시간, 오류율) |
| 트레이싱 | OpenTelemetry 적용하여 Spring ↔ FastAPI 연계 지연 추적 |
| 배포 | 개별 서비스 CI/CD 파이프라인 (GitHub Actions) |

## 9. 장애 시나리오 & 대응
| 상황 | 영향 | 대응 |
|------|------|------|
| AI 서비스 다운 | 분류/검색/문구 기능 불가 | Spring에서 폴백 메시지 + 503 |
| 모델 파일 손상 | 추론 실패 | 시작 시 해시 검증 및 예비 모델 유지 |
| OpenAI API 장애 | 문구 생성 불가 | Fake 모드 자동 폴백 (환경 플래그) |

## 10. 로그 & 추적 기본 형식 제안
```json
{
  "timestamp": "2025-09-11T09:30:12Z",
  "service": "spring-api",
  "requestId": "abc123",
  "path": "/api/v1/dogs/classify",
  "latencyMs": 732,
  "status": 200
}
```

## 11. 향후 멀티 서비스 구조 변환 시 고려
- API Gateway (Kong / Traefik) 도입 가능
- 이벤트 기반(메시 큐) 비동기 파이프라인으로 전환 (예: 이미지 처리 큐)
- 벡터 검색(FAISS / Qdrant) 외부화

## 12. 요약
현 구조는 소규모 해커톤 신속 개발을 위한 모놀리식-하이브리드 형태이며, 추후 트래픽 증가 시 수평 확장 및 전문화된 서빙 레이어 도입을 고려.
