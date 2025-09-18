# AI (FastAPI) 담당자 가이드

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 역할 및 구조
- 이미지 분류, 유사 이미지 검색, 입양 문구 생성 담당
− 모델: PyTorch 기반 분류 + OpenAI(문구 생성)

## 2. 디렉터리 구조
```
ai-vision-service/
  app/
    main.py          # FastAPI 엔트리
    model.py         # PyTorch 모델 로딩/추론
    train.py         # 간단 학습 스크립트(데모)
  models/            # .pth, 클래스 맵 JSON (Compose 볼륨)
  index/             # (선택) 유사 검색 인덱스/캐시 (Compose 볼륨)
```

## 3. 실행 & 헬스체크
CPU(기본, 모든 OS)와 GPU(Linux/WSL2, NVIDIA) 실행을 분리합니다.

### CPU (기본)
```powershell
docker compose build ai-vision
docker compose up -d ai-vision
curl http://localhost:8000/health
```

### GPU (Linux/WSL2, NVIDIA)
사전 준비: NVIDIA 드라이버 + nvidia-container-toolkit 설치
```powershell
docker compose -f docker-compose.yml -f docker-compose.gpu.yml build ai-vision
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d ai-vision
curl http://localhost:8000/health
```
참고: macOS의 Docker는 호스트 GPU에 접근할 수 없으므로 CPU로 자동 동작합니다.

## 4. 개발 핫리로드 설정
`docker-compose.override.yml` 예시:
```yaml
services:
  ai-vision:
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    volumes:
      - ./ai-vision-service/app:/app/app
      - ./ai-vision-service/models:/app/models
      - ./ai-vision-service/index:/app/index
      - ./ai-vision-service/data:/app/data:ro
```

## 5. 환경 변수 (.env)
| 변수 | 설명 | 예시 |
|------|------|------|
| MODEL_PTH_PATH | PyTorch 모델 경로 | /app/models/dog_resnet50_120.pth |
| CLASS_MAP_PATH | id-label 맵 | /app/models/id2label_120.json |
| OPENAI_API_KEY | OpenAI Key | sk-xxxx |
| OPENAI_MODEL | 문구 생성 모델명 | gpt-4o-mini |
| TOPK | 유사 검색 반환 개수 | 5 |

추론 디바이스는 코드에서 자동 선택됩니다: CUDA > MPS(맥 네이티브) > CPU

## 6. 추론 파이프라인 (분류)
| 단계 | 내용 | 구현 위치 |
|------|------|-----------|
| 입력 수신 | multipart 이미지 수신 | `app/main.py` 엔드포인트 |
| 디코딩/전처리 | PIL 변환, Resize(456), Normalize | `app/model.py` (`predict_image`) |
| 모델 추론 | no_grad() forward | `app/model.py` |
| 후처리 | Sigmoid 확률, Top-1 선택 | `app/model.py` |
| 매핑 | 클래스 ID → 텍스트 | CLASS_MAP_PATH 로딩 |
| 응답 구성 | breed, confidence | main.py |

## 7. 유사 이미지 검색 개요
(추정 구조) 임베딩 추출 → 벡터 거리 계산(코사인/유클리드) → Top-K
- 인덱스 크기 커질 경우 FAISS / Qdrant 전환 고려

## 8. 성능 최적화 팁
| 영역 | 방법 |
|------|------|
| 모델 로딩 | 애플리케이션 시작 시 1회 로딩 (전역 singleton) |
| Warm-up | 첫 더미 이미지로 추론 수행 |
| Batch | (향후) 다중 이미지 batch 처리 |
| Precision | FP16 변환 (GPU 사용 시) |
## 8.5 이미지 경량화 전략
- CPU 이미지: `python:3.11-slim` + CPU 전용 PyTorch 휠
- GPU 이미지: `nvidia/cuda:12.1.1-cudnn8-runtime` + cu121 휠
- `.dockerignore`로 `app/dog_breed/`, `models/`, `index/` 제외 (Compose 볼륨으로 제공)
- OpenCV는 headless, apt는 `--no-install-recommends` 사용
 - 캐싱: 동일 이미지 해시(MD5) → 결과 캐시

## 9. 테스트 절차
```bash
# 1. 헬스체크
curl http://localhost:8000/health
# 2. 품종 분류 (직접)
curl -F "file=@dog.jpg" http://localhost:8000/classify
# 3. 동물 목록/상세/이미지 (직접)
curl http://localhost:8000/animals | head -c 300
curl http://localhost:8000/animals/0
curl -I http://localhost:8000/images/240719152359.jpg
# 4. (프록시 경유) 챗봇
curl -H 'Content-Type: application/json' -d '{"messages":[{"role":"user","content":"안녕"}]}' http://localhost:8085/ai/chat
```

## 10. 에러 코드(제안)
| 코드 | 설명 |
|------|------|
| MODEL_LOAD_FAIL | 모델 파일 로딩 실패 |
| PREPROCESS_FAIL | 이미지 전처리 실패 |
| INFERENCE_FAIL | 추론 실패 |
| OPENAI_FAIL | OpenAI 호출 오류 |
| INVALID_FILE | 잘못된/누락된 파일 |

## 11. 트러블슈팅
| 증상 | 원인 | 해결 |
|------|------|------|
| 500 모델 로딩 실패 | 경로/파일 손상 | 경로 재확인 + 예비 파일 교체 |
| confidence 0 근처 | 잘못된 전처리 | Normalize 파이프라인 점검 |
| OpenAI timeout | 네트워크/쿼터 | 재시도 + Fake 모드 전환 |
| 응답 지연 | 초기 로딩 | Warm-up 또는 경량 모델 |

## 12. 향후 로드맵
| 항목 | 설명 |
|------|------|
| 벡터 DB 연동 | FAISS/Qdrant 도입 |
| 모델 버저닝 | MLflow 또는 S3 경로 버저닝 |
| A/B 추론 | 다중 모델 비교 실험 |
| Observability | Prometheus 지표(export latency, fail rate) |

## 13. 참고 링크
- FastAPI: https://fastapi.tiangolo.com/
- PyTorch: https://pytorch.org/docs/stable/index.html
- OpenAI API: https://platform.openai.com/docs

## 14. 체크리스트(최종)
- [ ] 모델/클래스맵 로딩 로그 출력
- [ ] 헬스엔드포인트 200
- [ ] 3개 주요 기능 테스트 통과
- [ ] 에러 발생 시 코드/메시지 표준화

## 15. 모델 버저닝 전략 (제안)
| 항목 | 방법 |
|------|------|
| 버전 태깅 | 파일명에 v숫자 (`model_v1.pth`) |
| 변경 기록 | 위키/CHANGELOG 섹션 추가 |
| 롤백 | 이전 버전 파일 유지 후 심볼릭 링크 전환 |

## 16. 관측성(Observability)
| 지표 | 설명 |
|------|------|
| inference_latency_ms | 단일 추론 소요 시간 |
| inference_fail_total | 실패 횟수 누적 |
| openai_latency_ms | 외부 API 호출 시간 |
| mode_active | fake=0 / real=1 상태 |

## 17. 보안 & 데이터 정책
| 항목 | 원칙 |
|------|------|
| API Key 관리 | .env / Secret Manager, Git 미커밋 |
| 업로드 파일 보존 | 추론 후 즉시 메모리 해제, 디스크 미저장 권장 |
| 로그 개인정보 | 사용자 이미지/민감정보 기록 금지 |
| Rate Limit (추후) | IP/토큰 기반 제한 적용 |

## 18. 운영 체크 플로우(일일)
1. AI 컨테이너 로그 에러율 확인
2. 헬스엔드포인트 상태 200
3. 추론 1회 수동 테스트
4. OpenAI 사용량 모니터링 (쿼터 임계치 확인)

## 19. 긴급 대응 프로세스(예시)
| 상황 | 조치 |
|------|------|
| 모델 추론 전면 실패 | Fake 모드 전환 + 알림 |
| OpenAI 연속 타임아웃 | 재시도 로직 축소 + 임시 비활성 안내 |
| 메모리 누수 의심 | 컨테이너 재시작 + 메모리 사용량 기록 |

## 20. 문서 동기화
- 본 가이드 갱신 시 Home.md 변경 로그 업데이트 권장
- 환경 변수 추가 시 Dev-HowTo/Architecture 반영
