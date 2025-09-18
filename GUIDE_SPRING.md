# Spring Boot 담당자 가이드

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 역할 및 구조
- 프론트 요청 수신(`/api/*`) → 필요 시 AI 서비스 연계 → 응답 가공
- 공통 예외 처리, 로깅, Swagger 문서 제공

## 2. 추천 레이어 구조(논리)
| 레이어 | 역할 |
|--------|------|
| Controller | 요청 DTO 수신/검증, Service 위임 |
| Service | 비즈니스 로직, AI 호출 조립 |
| Client (AiClient) | FastAPI 연동 HTTP 클라이언트 |
| Model/DTO | 요청/응답/도메인 구조 정의 |
| Config | CORS, Swagger, Bean 설정 |

## 3. 요청 흐름 (품종 분류)
```
Controller -> Service -> AiClient(HTTP) -> FastAPI
                                ↓
                        응답(JSON) 매핑
Service -> Controller -> 사용자 응답
```

## 4. 실행 방법
```bash
cd backend-spring
mvn -q -e -B spring-boot:run
```
Swagger: http://localhost:8081/swagger (Docker Compose 사용 시)

## 5. 예외 처리 전략 (제안)
| 유형 | 예시 | HTTP | 대응 |
|------|------|------|------|
| 검증 실패 | 파일 누락 | 400 | 메시지 + 에러코드 반환 |
| 다운스트림 오류 | AI 5xx | 502 | 폴백/안내 메시지 |
| 내부 오류 | NPE 등 | 500 | requestId 포함 로그 |

## 6. 표준 에러 응답(예시)
```json
{
  "success": false,
  "error": { "code": "INVALID_FILE", "message": "파일이 필요합니다." },
  "meta": { "requestId": "uuid" }
}
```

## 7. 로깅 & 추적
| 항목 | 설명 |
|------|------|
| requestId | 필터/인터셉터에서 UUID 생성 후 MDC 저장 |
| latency | 요청 종료 시 ms 단위 기록 |
| 외부호출 | AI 호출 URL/시간/상태코드 기록 |

MDC 예:
```java
MDC.put("requestId", uuid);
```

## 8. AiClient 구현 팁
- 타임아웃 설정 (예: 3s)
- 재시도: OpenAI/AI 일시 오류 시 1~2회 재시도
- 실패 시 구조화된 예외 throw → Service에서 변환

## 9. 테스트 전략
| 종류 | 대상 | 도구 |
|------|------|------|
| 단위 | Service, 변환 로직 | JUnit5 + Mockito |
| 통합 | Controller + Mock AI | SpringBootTest + WireMock |
| 성능(선택) | 다중 분류 호출 | JMeter / Gatling |

## 10. 성능 최적화 포인트
| 영역 | 아이디어 |
|------|----------|
| 업로드 처리 | 스트림 기반 처리 |
| AI 호출 | 비동기/서킷 브레이커 (resilience4j) |
| 공통 JSON | Jackson ObjectMapper 재사용 |

## 11. 구성/설정 (application.yml) 권장 항목
| 항목 | 설명 |
|------|------|
| 서버 포트 | 8080 (container) / 8081 (host) |
| 업로드 크기 제한 | spring.servlet.multipart.max-file-size |
| 타임아웃 | WebClient / RestTemplate 설정 |

## 12. 향후 개선 아이디어
| 영역 | 제안 |
|------|------|
| Observability | Prometheus + Micrometer 노출 |
| API Versioning | /api/v2 구조 준비 |
| 서킷 브레이커 | resilience4j 적용 |
| Rate Limiting | Gateway 레이어 도입 |

## 13. 체크리스트
- [ ] Swagger 엔드포인트 정상 동작
- [ ] 주요 API 3종 수동 호출 OK
- [ ] 오류 상황(파일 누락, AI 실패) 처리 확인
- [ ] requestId 로그 출력
- [ ] README/위키 최신화 반영
