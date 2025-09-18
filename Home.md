# Home

프로젝트 위키에 오신 것을 환영합니다. 이 문서는 빠르게 시작하고, 필요한 정보를 빠르게 찾을 수 있도록 구성되었습니다.

## 빠른 시작 (Quick Start)
1) `.env.example`를 `.env`로 복사합니다.
2) 아래 명령으로 전체 스택을 빌드/실행합니다.
	```bash
	docker compose build
	docker compose up -d
	```
3) 접속 URL
	- Web (Nginx): http://localhost:8080 (변경시 `.env`의 NGINX_PORT)
	- Spring Swagger: http://localhost:8081/swagger (변경시 `.env`의 SPRING_PORT)
	- AI Vision Health: http://localhost:8000/health (변경시 `.env`의 AI_PORT)

포트 요약
| 구성 | 컨테이너 | 호스트 기본(.env) |
|------|----------|-------------|
| Nginx | 80 | 8080 |
| Spring | 8080 | 8081 |
| ai-vision | 8000 | 8000 |
| ai-chatbot | 8001 | 8001 |
| ai-chatbot | 8001 | 8001 |

## 문서 네비게이션
- [[01-Architecture]]: 전체 시스템 구조/기술 스택/흐름
- [[02-API-Spec]]: API 엔드포인트, 응답 포맷, curl 예시
- [[03-Dev-HowTo]]: 개발 환경 세팅, Docker 사용법, 팁
- [[GUIDE_SPRING]]: Spring(백엔드) 가이드 (Maven 기반)
- [[GUIDE_AI]]: AI(FastAPI) 가이드 (모델 파일/헬스체크, CPU/GPU 실행)
- [[GUIDE_FRONTEND]]: 프론트엔드 가이드 (정적 자원/연동)

## 트러블슈팅 (Troubleshooting)
- 502 Bad Gateway: 대상 서비스 로그 확인 → 컨테이너 재시작
- 포트 충돌(8080/8081/8000): `.env`에서 포트 변경 후 재기동
- OpenAI 오류: `OPENAI_API_KEY` 설정 여부, 네트워크 상태 점검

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
