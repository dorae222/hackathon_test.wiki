# 01 Architecture

## 구성요소
- Nginx: 정적 서빙 + 프록시
- Spring Boot: 게이트웨이(`/api/*`)
- FastAPI: AI 기능 (분류, 검색, 문구)
- Bootstrap: 프론트 UI

## 포트
- Nginx: 80
- Spring: 8080
- FastAPI: 8000

## 데이터 흐름
Browser → `/api/v1/...` → Spring → FastAPI → Spring → Browser
