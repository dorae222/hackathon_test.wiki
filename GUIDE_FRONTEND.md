# 프론트엔드 담당자 가이드

## 역할
- Bootstrap 기반 업로드/버튼/결과 표시 UI 구현
- API는 `/api/...` 호출 (Nginx가 Spring으로 프록시)

## 작업 위치
- `frontend/index.html`
- `frontend/css/custom.css`
- `frontend/js/app.js`

## 개발 방법
도커 실행 후 저장/새로고침으로 반영:
```bash
docker compose up -d nginx
open http://localhost/
```

## 체크리스트
- [ ] 업로드 미리보기/로딩 스피너
- [ ] `/api/v1/...` 호출 성공
- [ ] 실패 시 사용자 메시지
