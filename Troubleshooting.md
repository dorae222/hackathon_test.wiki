# Troubleshooting

자주 발생하는 문제와 빠른 해결 방법을 정리했습니다. 로그 확인 → 원인 파악 → 서비스별 재기동 순으로 점검하세요.

## 공통 점검 순서
- 컨테이너 상태: `docker compose ps`
- 개별 서비스 로그: `docker compose logs -f <service>` (예: `nginx`, `backend-spring`, `ai-vision-service`, `ai-chatbot`)
- 헬스체크/Swagger로 직접 확인
  - Nginx: http://localhost:8080 (변경 시 `.env`의 NGINX_PORT 참고)
  - Spring Swagger: http://localhost:8081/swagger (변경 시 `.env`의 SPRING_PORT 참고)
  - ai-vision: http://localhost:8000/health (변경 시 `.env`의 AI_PORT 참고)

## 증상별 가이드

### 1) 502 Bad Gateway (Nginx)
원인
- 백엔드 서비스 비정상 (다운/부팅지연/포트미스매치)
- 업스트림 주소 변경 미반영
조치
- 대상 서비스 로그 확인 후 재시작: `docker compose restart backend-spring`
- 포트/환경변수 확인: `.env`의 `SPRING_PORT`, `AI_PORT`, `AI_CHATBOT_PORT`, `NGINX_PORT`
- 의심 시 Nginx 재시작: `docker compose restart nginx`

### 2) 포트 충돌: 8080/8081/8000/8001 already in use
원인
- 로컬에 다른 프로세스가 포트를 선점
조치
- Windows PowerShell에서 포트 점유 확인: `netstat -ano | findstr :8080`
- 해당 PID 종료 또는 `.env`에서 포트 변경 후 `docker compose up -d` 재기동
 - Nginx 기본 포트(호스트 8080) 충돌 시: `.env`의 `NGINX_PORT=8085` 등으로 변경

### 3) Spring 접속 불가 또는 404
확인
- http://localhost:8081/swagger 열리는지 확인
- `backend-spring` 로그에서 부팅 완료 메시지 확인
조치
- 실패 시 재빌드: `docker compose build backend-spring`
- 재기동: `docker compose up -d backend-spring`

### 4) ai-vision 추론 실패 또는 500
확인
- http://localhost:8000/health 200 여부
- `ai-vision-service` 로그: 모델 파일/경로 에러 확인
조치
- 모델/데이터 경로가 컨테이너에 포함됐는지 확인 (`ai-vision-service/app/data`, `models`)
- 필요 시 다시 빌드 후 기동
 - GPU 모드인 경우:
   - `nvidia-smi`가 호스트에서 정상 동작하는지 확인
   - `nvidia-container-toolkit` 설치 및 Docker 재시작
   - Compose 오버레이 사용 여부 확인: `-f docker-compose.gpu.yml`
   - 컨테이너 내부 `python -c "import torch; print(torch.cuda.is_available())"` 결과 확인
 - macOS의 Docker는 GPU에 접근할 수 없으므로 CPU로만 동작합니다.

### 5) ai-chatbot 응답 지연/오류
확인
- `ai-chatbot` 로그에서 OpenAI 관련 에러 확인
조치
- `OPENAI_API_KEY`가 `.env`에 설정되어 있는지 확인
- 네트워크 프록시/방화벽 이슈 점검

### 6) Docker Compose up 시 의존성 문제
현상
- 일부 서비스가 먼저 떠서 연결 실패
조치
- 재시작 순서 조정: `docker compose restart <의존 서비스>`
- 헬스체크 통과 후 Nginx 재시작

---
더 추가되면 이 문서에 누적합니다. 재현 절차와 해결책을 간단히 남겨 주세요.
