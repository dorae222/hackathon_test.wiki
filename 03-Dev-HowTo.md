# 03 Dev HowTo

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 공통 개발 환경 세팅
1. 환경 변수 파일 복사
   ```bash
   cp .env.example .env
   ```
2. 전체 서비스 빌드 및 실행
   ```powershell
   docker compose build
   docker compose up -d
   ```
3. 서비스 상태 확인
   ```powershell
   docker compose ps
   ```

## 2. Docker 빠른 안내 (초보자용)
| 개념 | 설명 |
|------|------|
| 이미지(Image) | 실행에 필요한 파일/의존성을 패키징한 템플릿 |
| 컨테이너(Container) | 이미지를 바탕으로 실행 중인 프로세스 단위 |
| 볼륨(Volume) | 컨테이너 재시작 후에도 유지되는 데이터 저장소 |
| 네트워크(Network) | 컨테이너 간 통신을 위한 가상 네트워크 |

### 자주 쓰는 명령어
```bash
# 전체 서비스 로그
docker compose logs -f
# 특정 서비스 로그
docker compose logs -f spring
# 컨테이너 재시작
docker compose restart ai-vision
# 중지 및 삭제
docker compose down
# 볼륨/네트워크까지 제거
docker compose down -v
```

## 3. 프론트엔드 개발
| 단계 | 설명 |
|------|------|
| 수정 | `frontend/` 내 파일 편집 |
| 반영 | 브라우저 새로고침 |
| 문제 발생 | 브라우저 개발자도구 Network/Console 확인 |

## 4. 백엔드(Spring Boot) 개발
```bash
cd backend-spring
mvn -q -e -B spring-boot:run
```
- API 문서 확인(Compose): http://localhost:8081/swagger

## 5. AI 서비스(FastAPI) 개발
```powershell
cd ai-vision-service/app
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
헬스체크:
```powershell
curl http://localhost:8000/health
```

### CPU/GPU 실행 (Docker Compose)
- CPU (기본)
   ```powershell
   docker compose build ai-vision
   docker compose up -d ai-vision
   ```
- GPU (Linux/WSL2, NVIDIA)
   - 전제: NVIDIA 드라이버 + nvidia-container-toolkit 설치
   ```powershell
   docker compose -f docker-compose.yml -f docker-compose.gpu.yml build ai-vision
   docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d ai-vision
   ```

## 6. 품질 체크 (권장)
| 항목 | 도구/방법 |
|------|-----------|
| 코드 스타일 (Python) | black / isort (추가 가능) |
| 의존성 업데이트 | requirements.txt / pom.xml 주기 점검 |
| 로그 정합성 | 공통 requestId 포함 여부 |
| 오류 재현 | 에러 상황 재현 후 문서화 |

## 7. 공통 문제 시나리오
| 증상 | 원인 | 해결 |
|------|------|------|
| 502 Bad Gateway | FastAPI 다운/지연 | AI 컨테이너 로그 확인 후 재시작 |
| 이미지 업로드 실패 | 파일 크기 초과 | Nginx/Spring 제한 상향 조정 |
| 모델 추론 느림 | 초기 로딩 지연 | 첫 요청 워밍업, 모델 경량화 |
| OpenAI 실패 | 네트워크/쿼터 초과 | 재시도 로직 + Fake 모드 임시 전환 |
| 포트 8085 충돌 | Windows에서 다른 프로세스(TNS Listener 등) 사용 | `.env`의 `NGINX_PORT`를 8090 등 다른 값으로 변경 후 `docker compose up -d` |

## 8. 로그/모니터링 기초
```bash
# 전체 tail
docker compose logs -f --tail=200
# 특정 키워드 grep
docker compose logs spring | grep ERROR
```

## 9. CLI 치트시트
```bash
# 새로 빌드 후 재실행
docker compose build --no-cache && docker compose up -d
# dangling 이미지 정리
docker image prune -f
# 사용 중지 볼륨 정리
docker volume prune -f
```

## 10. 트러블슈팅 & 팁
- 포트 충돌: `.env` 포트 변경 후 재시작
- 메모리 부족: 불필요 컨테이너/이미지 정리
- 의존성 미적용: Python `pip install -r requirements.txt` 후 이미지 재빌드
- Maven 캐시 문제: `mvn -U -e -B dependency:purge-local-repository`

## 11. 협업 권장 워크플로우
| 단계 | 설명 |
|------|------|
| Branch 생성 | `feat/`, `fix/`, `docs/` 접두사 사용 |
| Pull Request | 변경 요약 + 테스트 결과 포함 |
| 코드 리뷰 | 최소 1명 승인 |
| 병합 | Squash 권장 (히스토리 단순화) |

## 12. 마무리 체크리스트
- [ ] 로컬 모든 서비스 기동 OK
- [ ] API 기본 3종(분류/검색/문구) 정상 호출
- [ ] README/위키 최신화
- [ ] 에러 로그 없는지 확인

(문제/개선 사항 발견 시 위키 즉시 업데이트)
