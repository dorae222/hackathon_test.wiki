# FAQ

자주 묻는 질문을 모았습니다. 더 필요한 항목이 있으면 자유롭게 추가해 주세요.

## 1) 처음 무엇을 보면 되나요?
- [[01-Architecture]]로 전체 구조 파악 → [[03-Dev-HowTo]]의 빠른 시작을 따라 실행하세요.

## 2) 포트는 어디서 바꾸나요?
- `.env`에서 NGINX_PORT(8080), SPRING_PORT(8081), AI_VISION_PORT(8000), AI_CHATBOT_PORT(8001)를 필요에 맞게 변경 후 `docker compose up -d`로 재기동합니다.

## 3) Swagger 주소가 뭐죠?
- Spring Swagger: http://localhost:8081/swagger (Docker Compose로 실행 시)

## 4) 모델 파일/클래스 맵은 어디에 있나요?
- `ai-vision-service/models/`와 `ai-vision-service/app/models/` 경로를 확인하세요. 필요 시 `.env`의 `MODEL_PTH_PATH`, `CLASS_MAP_PATH`로 오버라이드합니다.

## 5) OpenAI는 어떻게 설정하나요?
- `.env`에 `OPENAI_API_KEY`를 설정하고, `ai-chatbot` 컨테이너를 재시작하세요. 일시적으로 호출을 끄고 싶으면 서비스 내 Fake 모드를 활용할 수 있습니다(가이드 참조).

## 6) 502 Bad Gateway가 떠요
- [[Troubleshooting]] 문서를 따라 Nginx 업스트림 대상 서비스(spring/ai) 로그를 확인하고, 필요한 서비스만 재시작하세요.

## 7) 이미지 업로드가 실패합니다
- 파일 확장자/크기 제한을 확인하세요. Spring과 Nginx의 업로드 제한 값을 조정해야 할 수 있습니다. 자세한 내용은 [[02-API-Spec]]의 에러 케이스를 참고하세요.

## 8) 컨테이너는 잘 떴는데 화면이 안 보입니다
- 정적 파일 경로(Nginx 설정) 혹은 브라우저 캐시 문제일 수 있습니다. 강력 새로고침(Shift+F5) 후 재시도하고, `nginx` 로그를 확인하세요.

## 9) 로컬에서만 개발하고 싶어요
- 각 디렉터리에서 개별 실행도 가능합니다. 예) `backend-spring`은 `mvn spring-boot:run`, `ai-vision-service`는 `uvicorn` 개발 서버를 사용하고, 프론트는 Nginx 없이 로컬 파일로도 확인할 수 있습니다.

## 10) 문서는 어디서 찾나요?
- 홈: [[Home]]
- 아키텍처: [[01-Architecture]]
- API: [[02-API-Spec]]
- 개발 가이드: [[03-Dev-HowTo]]
- 백엔드: [[GUIDE_SPRING]]
- AI: [[GUIDE_AI]]
- 프론트엔드: [[GUIDE_FRONTEND]]
- 트러블슈팅: [[Troubleshooting]]
