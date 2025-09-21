# 01 Architecture

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 시스템 개요
**멍글멍글**은 AI 기술을 활용한 반려견 입양 매칭 플랫폼입니다. 강아지 품종 분류, 사용자 맞춤형 반려견 추천, AI 챗봇을 통한 입양 상담 등의 기능을 제공합니다. 모든 구성요소는 Docker Compose로 오케스트레이션되며 Nginx가 외부 진입점(Reverse Proxy) 역할을 수행합니다.

**주요 기능:**
- 🐕 **품종 분류**: 이미지 기반 AI 품종 자동 분류 (PyTorch 모델)
- 📋 **맞춤형 추천**: 사용자 라이프스타일 체크리스트 기반 반려견 매칭
- 💬 **AI 챗봇**: 각 반려견별 개별 프로필 기반 맞춤형 상담  
- 📊 **보호소 연동**: 실제 보호소 데이터와 이미지 연동 관리
- 🗄️ **데이터 관리**: MySQL 기반 구조화된 반려견 정보 저장

## 2. 컴포넌트 개요
| 컴포넌트 | 기술 스택 | 주요 역할 | 컨테이너 포트 | 호스트 포트 |
|----------|-----------|-----------|---------------|-------------|
| **Nginx** | Nginx | 정적 파일 서빙, 리버스 프록시, 라우팅 | 80 | 8085 |
| **Frontend** | HTML/CSS/JS, Bootstrap | 사용자 인터페이스, SPA | - | (Nginx 서빙) |
| **Spring Boot** | Java, Maven, JPA | 비즈니스 로직, API 게이트웨이, DB ORM | 8080 | 8081 |
| **AI Vision** | FastAPI, PyTorch | 이미지 분류, 동물 데이터 서빙 | 8000 | 8000 |
| **AI Chatbot** | FastAPI, OpenAI API | 맞춤형 대화, 입양 상담 챗봇 | 8001 | 8001 |
| **MySQL** | MySQL 8.0 | 동물 정보, 사용자 데이터 저장 | 3306 | 3308 |

## 3. 네트워크 및 요청 흐름

### 3.1 전체 아키텍처 다이어그램
```
[사용자 브라우저]
        ↓ HTTP
    [Nginx :80 → :8085]
        ↓ (리버스 프록시)
┌──────────────────────────────────────────┐
│ /api/* → [Spring Boot :8080 → :8081]    │ ←→ [MySQL :3306 → :3308]
│ /ai/chat → [AI Chatbot :8001]           │
│ /ai/* → [AI Vision :8000]               │
│ /* → [Static Files (frontend/)]          │
└──────────────────────────────────────────┘
```

### 3.2 주요 요청 흐름
**1. 품종 분류 요청:**
```
[사용자] → [Nginx] → [Spring Boot] → [AI Vision] → [PyTorch 모델]
   ↑          ↓           ↓             ↓              ↓
   └── JSON 응답 ← JSON 조합 ← 비즈니스 로직 ← 분류 결과 ← 추론 결과
```

**2. 맞춤형 추천 요청:**  
```
[체크리스트] → [Spring Boot] → [MySQL 쿼리] + [AI Chatbot 호출]
                    ↓                ↓              ↓
               [결과 조합] ← [추천 동물 목록] ← [OpenAI API]
```

**3. AI 챗봇 대화:**
```
[사용자 메시지] → [Nginx] → [AI Chatbot] → [AI Vision (동물 정보)] + [OpenAI API]
                    ↓           ↓                ↓                     ↓
                [브라우저] ← [JSON 응답] ← [프롬프트 생성] ← [대화 생성]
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
