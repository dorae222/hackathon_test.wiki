# 프론트엔드 담당자 가이드

[Home](Home) · [Architecture](01-Architecture) · [API](02-API-Spec) · [Dev HowTo](03-Dev-HowTo) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)

## 1. 역할 및 개요
Bootstrap 기반 정적 페이지로 사용자 입력(이미지 업로드)을 받아 API 결과(분류/유사 검색/문구)를 시각화.

## 2. 디렉터리 구조
```
frontend/
  index.html
  css/
    custom.css
  js/
    app.js
  img/
    placeholder-dog.png
```

## 3. 실행 방법
```bash
docker compose up -d nginx
# Windows는 브라우저에서 직접 입력
# macOS는 'open' 명령 사용 가능
open http://localhost:8085
```

## 4. 주요 기능 흐름
| 기능 | 사용자 동작 | API 호출 | 결과 처리 |
|------|-------------|----------|-----------|
| 품종 분류 | 이미지 선택 → 업로드 | POST /api/v1/dogs/classify | breed + confidence 표시 |
| 유사 검색 | 이미지 선택 → 업로드 | POST /api/v1/dogs/search-similar | 썸네일 리스트 렌더 |
| 문구 생성 | 폼 입력 | POST /api/v1/text/adoption-copy | copy 텍스트 표시 |

## 5. 상태 관리 (경량)
- DOM 기반 단순 상태 (현재 업로드 파일, 응답 결과)
- 전역 객체 예:
```js
window.APP_STATE = { currentImage: null, lastResult: null };
```

## 6. 에러 처리 패턴
```js
fetch(url, opts)
  .then(r => { if(!r.ok) throw new Error('API_FAIL'); return r.json(); })
  .then(data => render(data))
  .catch(err => showError(err.message));
```

## 7. 접근성(Accessibility) 권장
| 항목 | 설명 |
|------|------|
| 대체텍스트 | 이미지 결과 썸네일에 alt 속성 |
| 키보드 탭 순서 | form 요소 순서 자연스럽게 |
| 색 대비 | Bootstrap 기본 대비 유지 |

## 8. 성능 최적화 팁
| 문제 | 해결 |
|------|------|
| 큰 이미지 업로드 지연 | 클라이언트 리사이즈(캔버스) 후 전송 (선택) |
| 잦은 중복 호출 | 업로드 중 버튼 비활성화 |
| 불필요 DOM 리렌더 | innerHTML 최소화, 필요 영역만 갱신 |

## 9. 간단 테스트 시나리오
| 시나리오 | 기대 결과 |
|----------|-----------|
| JPG 업로드 분류 | breed/confidence 노출 |
| PNG 유사 검색 | 썸네일 리스트 1개 이상 |
| 문구 생성 | copy 필드 문장 출력 |
| 잘못된 파일 업로드 | 오류 메시지 표시 |

## 10. 체크리스트 (확장)
- [ ] API 호출 전 로딩 인디케이터 노출
- [ ] 실패 시 사용자 친화적 메시지
- [ ] 버튼 다중 클릭 방지
- [ ] 모바일 화면(375px) 레이아웃 깨짐 없음
- [ ] placeholder 이미지 대체 정상

## 11. 트러블슈팅
| 증상 | 원인 | 해결 |
|------|------|------|
| 404 /api 호출 실패 | Nginx 라우팅 미기동 | nginx 컨테이너 상태 확인 |
| 응답 JSON 파싱 오류 | 백엔드 에러 HTML 반환 | Network 탭 응답 본문 확인 |
| 업로드 후 멈춤 | 파일 너무 큼 | 파일 크기 제한/압축 |

## 12. 향후 개선 아이디어
| 영역 | 제안 |
|------|------|
| UI | 진행률 표시 Progress Bar |
| UX | Drag & Drop 업로드 지원 |
| 코드 | 모듈화 (ES Modules) |
| 상태 | 경량 store 패턴 적용 |

## 13. 참고 링크
- Bootstrap: https://getbootstrap.com/
- MDN Fetch: https://developer.mozilla.org/ko/docs/Web/API/Fetch_API
- 접근성: https://webaim.org/

## 14. 최종 점검
- [ ] 3대 기능(분류/검색/문구) 정상 동작
- [ ] 에러 케이스 수동 테스트 완료
- [ ] 레이아웃/스타일 깨짐 없음
