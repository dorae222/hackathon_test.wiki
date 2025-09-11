# Home

해커톤 프로젝트 위키에 오신 것을 환영합니다!

이 위키는 프로젝트의 전체 구조, API 명세, 개발 방법, 트러블슈팅 등 실무에 필요한 모든 정보를 제공합니다.

## 1. 목차 (핵심)
- [[01-Architecture]] : 전체 시스템 구조와 기술 스택
- [[02-API-Spec]] : API 엔드포인트 및 예시
- [[03-Dev-HowTo]] : 개발 환경 세팅, 실행 방법, 문제 해결 팁
- [[GUIDE_AI]] : AI 서비스 담당 가이드
- [[GUIDE_FRONTEND]] : 프론트엔드 담당 가이드
- [[GUIDE_SPRING]] : Spring 백엔드 가이드

## 2. 확장 목차 (운영 & 품질)
| 분류 | 문서/섹션 |
|------|-----------|
| 운영 | Docker, 로그, 헬스체크, 배포 전략(향후) |
| 품질 | 테스트 전략, 에러 코드 표준, 로깅 규칙 |
| 협업 | 브랜치 전략, 커밋 메시지, PR 리뷰 체크리스트 |
| 개선 | 성능/확장/보안 로드맵 (아키텍처 문서 8~12절) |

## 3. 빠른 시작
1. `.env.example` → `.env` 복사
2. `docker compose build && docker compose up -d`
3. 브라우저에서 `http://localhost/` 접속
4. 이미지 업로드 → 결과 확인

## 4. Docker 초보자 안내
| 명령 | 설명 |
|------|------|
| docker compose build | 이미지(실행 템플릿) 생성 |
| docker compose up -d | 컨테이너(실행 프로세스) 실행 |
| docker compose ps | 실행 중 컨테이너 목록 |
| docker compose logs -f <svc> | 실시간 로그 추적 |
| docker compose restart <svc> | 특정 서비스 재시작 |
| docker compose down | 중지 + 네트워크 제거 |
| docker compose down -v | + 볼륨 데이터 제거 (주의) |

## 5. 자주 묻는 질문(FAQ)
| 질문 | 답변 |
|------|------|
| 처음 무엇을 읽나요? | 01-Architecture → 03-Dev-HowTo 순 |
| API 테스트 어떻게 하나요? | 02-API-Spec curl 예시 활용 |
| 모델이 안 돌아가요 | GUIDE_AI 체크리스트 참고 |
| 502 에러가 나요 | AI 컨테이너/로그 확인 후 재시작 |

## 6. 협업 규칙
| 항목 | 규칙 |
|------|------|
| 브랜치 네이밍 | feat/, fix/, docs/, chore/ 접두어 |
| 커밋 메시지 | 형식: <type>: <요약> (예: feat: add classify api) |
| PR 필수 항목 | 변경 요약, 테스트 방법, 스크린샷(프론트 변경 시) |
| 리뷰 기준 | 기능 정상, 사이드이펙트 없음, 문서 최신화 |

## 7. 변경 로그 (요약)
| 날짜 | 내용 |
|------|------|
| 2025-09-11 | 위키 구조 대폭 정비, 가이드 상세화 |

## 8. 용어집(Glossary)
| 용어 | 설명 |
|------|------|
| 추론(Inference) | 학습된 모델로 예측 수행 |
| 임베딩(Embedding) | 고차원 의미를 벡터로 표현 |
| Top-K | 점수 상위 K개 결과 |
| Fake 모드 | 실제 추론 없이 더미 응답 생성 |
| 헬스체크 | 서비스 정상 여부 확인용 엔드포인트 |

## 9. 참고 자료
- GitHub Wiki: https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis
- Markdown: https://guides.github.com/features/mastering-markdown/
- FastAPI: https://fastapi.tiangolo.com/
- Spring: https://spring.io/projects/spring-boot
- Bootstrap: https://getbootstrap.com/
- PyTorch: https://pytorch.org/docs/stable/index.html

## 10. 유지보수 원칙
| 상황 | 실행 |
|------|------|
| 기능 추가 | 관련 위키 문서 즉시 업데이트 |
| 에러 발견 | 재현 절차/로그 위키 기록 |
| 성능 저하 | 측정치 + 병목 원인 기록 |
| 의존성 변경 | 버전 및 영향 요약 |

---
모든 팀원이 위키를 적극 활용하고 개선해주세요. 발견한 개선점은 바로 PR 또는 위키 수정으로 반영 바랍니다.
