# 🐶 멍글멍글 - 반려견 입양 매칭 서비스

프로젝트 위키에 오신 것을 환영합니다. 이 문서는 빠르게 시작하고, 필요한 정보를 빠르게 찾을 수 있도록 구성되었습니다.

## 프로젝트 개요
멍글멍글은 AI 기술을 활용한 반려견 입양 매칭 서비스입니다:
- **품종 분류**: 사용자가 업로드한 이미지로 강아지 품종을 AI가 자동 분류
- **맞춤형 추천**: 체크리스트를 통해 사용자 라이프스타일에 맞는 반려견 추천  
- **AI 챗봇**: 각 반려견별 맞춤형 대화 및 입양 상담 제공
- **보호소 연동**: 실제 보호소 동물 데이터 기반 매칭

## 빠른 시작 (Quick Start)
1) `.env.example`를 `.env`로 복사합니다.
2) 아래 명령으로 전체 스택을 빌드/실행합니다.
	```bash
	docker compose build
	docker compose up -d
	```
3) 접속 URL
	- **웹 서비스**: http://localhost:8085 (변경시 `.env`의 NGINX_PORT)
	- **Spring API 문서**: http://localhost:8081/swagger (변경시 `.env`의 SPRING_PORT)  
	- **AI 서비스 헬스체크**: http://localhost:8000/health (변경시 `.env`의 AI_PORT)

## 서비스 아키텍처
```
[사용자] → [Nginx (8085)] 
           ↓
         [Spring Boot (8081)] ← → [MySQL DB (3308)]
           ↓
         [AI Vision (8000)] + [AI Chatbot (8001)]
```

**주요 구성 요소:**
- **Nginx**: 정적 파일 서빙 + 리버스 프록시  
- **Spring Boot**: 비즈니스 로직 API 게이트웨이
- **AI Vision**: FastAPI 기반 이미지 분류 및 동물 데이터 서비스
- **AI Chatbot**: FastAPI 기반 OpenAI 연동 대화형 서비스
- **MySQL**: 보호소 동물 정보 및 사용자 데이터 저장

## 문서 네비게이션
- **[[01-Architecture]]**: 전체 시스템 구조, 기술 스택, 데이터 흐름
- **[[02-API-Spec]]**: REST API 엔드포인트, 응답 포맷, curl 테스트 예시  
- **[[03-Dev-HowTo]]**: 개발 환경 세팅, Docker 사용법, 개발 팁
- **[[GUIDE_SPRING]]**: Spring Boot 백엔드 가이드 (Maven, 컨트롤러, 서비스)
- **[[GUIDE_AI]]**: AI 서비스 가이드 (모델 파일, 헬스체크, CPU/GPU 실행)
- **[[GUIDE_FRONTEND]]**: 프론트엔드 가이드 (HTML 페이지, API 연동)
- **[[FAQ]]**: 자주 묻는 질문과 답변
- **[[Troubleshooting]]**: 문제 해결 가이드

## 주요 기능 페이지
| 기능 | URL | 설명 |
|------|-----|------|  
| 메인 페이지 | `/` | 서비스 소개 및 시작 |
| 이미지 업로드 | `/upload.html` | 품종 분류를 위한 이미지 업로드 |
| 체크리스트 | `/checklist.html` | 사용자 맞춤형 반려견 추천 |
| 동물 목록 | `/listpage.html` | 입양 가능한 반려견 목록 |
| AI 챗봇 | `/chatbot.html` | 반려견별 맞춤 상담 |

## 트러블슈팅 (Troubleshooting)
- **502 Bad Gateway**: 대상 서비스 로그 확인 → 컨테이너 재시작
- **포트 충돌**: `.env`에서 포트 변경 후 `docker compose down && docker compose up -d`
- **OpenAI 오류**: `OPENAI_API_KEY` 설정 여부 확인, 네트워크 상태 점검
- **모델 로딩 실패**: 모델 파일 경로 및 권한 확인
- **MySQL 연결 실패**: `wait-for-it.sh` 스크립트로 DB 준비 대기

## 환경 설정 요약
주요 환경 변수 (`.env` 파일):
```bash
# 포트 설정
NGINX_PORT=8085
SPRING_PORT=8081  
AI_PORT=8000
AI_CHATBOT_PORT=8001

# AI 설정
OPENAI_API_KEY=your-api-key-here
OPENAI_MODEL=gpt-4o-mini
MODEL_PTH_PATH=/app/models/dog_breed_classifier.pth

# DB 설정
SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/hackathon
SPRING_DATASOURCE_USERNAME=team25
SPRING_DATASOURCE_PASSWORD=team25
```

## 협업 규칙 (간단 요약)
- 브랜치: `feat/`, `fix/`, `docs/`, `chore/`
- 커밋: `<type>: <요약>` (예: `feat: add classify api`)
- PR: 변경 요약, 테스트 방법, (프론트) 스크린샷 포함

## 참고 링크
- FastAPI: https://fastapi.tiangolo.com/
- Spring Boot: https://spring.io/projects/spring-boot
- Bootstrap: https://getbootstrap.com/
- PyTorch: https://pytorch.org/docs/stable/index.html

---
항상 문서를 실제 코드 상태와 동기화해 주세요. 개선 제안은 위키 수정이나 PR로 바로 환영합니다.
