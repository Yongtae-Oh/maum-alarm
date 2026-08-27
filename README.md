# maum-alarm

생체신호 기반 감정 평형 회복 앱. 태그라인: **마음이 보내는 첫 번째 신호**

이 저장소는 Replit에서 만든 모노레포를 Cursor / GitHub에서 이어서 개발할 수 있게 옮긴 것입니다.

## 구성

| 패키지 | 경로 | 설명 |
| --- | --- | --- |
| Expo 모바일 앱 | `artifacts/biosense-mobile` | Polar H10 BLE 또는 데모 모드로 HR·HRV 모니터링 |
| API 서버 | `artifacts/api-server` | Express 5 + Drizzle + PostgreSQL |
| DB 스키마 | `lib/db` | Drizzle 스키마 |
| OpenAPI | `lib/api-spec` | API 계약 → React Query / Zod 코드젠 |

데모 모드는 API·DB 없이 앱만으로 동작합니다. BLE 실기기 연결은 Expo Go가 아니라 네이티브 빌드에서만 가능합니다.

## 요구 사항

- Node.js 22+
- [pnpm](https://pnpm.io/) 10+
- (API 서버를 띄울 때만) PostgreSQL

## 설치

```bash
pnpm install
```

환경 변수는 `.env.example`을 복사해 `.env`로 사용합니다.

```bash
cp .env.example .env
```

## 실행

모바일 앱 (Expo Go QR / 시뮬레이터):

```bash
pnpm dev:mobile
```

웹 미리보기:

```bash
pnpm dev:mobile:web
```

API 서버 (기본 포트 8080, `DATABASE_URL` 필요):

```bash
pnpm --filter @workspace/db run push   # 스키마 적용 (개발용)
pnpm dev:api
```

## 기타 명령

```bash
pnpm typecheck
pnpm --filter @workspace/api-spec run codegen
```

## Replit에서 가져올 때 달라진 점

- Expo `dev` 스크립트가 Replit 전용 도메인 변수 없이 로컬에서 동작합니다. Replit에서 다시 돌리려면 `pnpm --filter @workspace/biosense-mobile run dev:replit`을 사용하세요.
- API는 `PORT`가 없어도 8080에서 뜹니다.
- 앱은 `EXPO_PUBLIC_API_URL`(없으면 개발 모드에서 `http://localhost:8080`)로 API를 호출합니다.
- GitHub에 없던 `artifacts/api-server`를 히스토리에서 복원했습니다.
- Replit 디자인 캔버스용 `mockup-sandbox`와 피치덱(`mind-alarm-pitch`)은 이 저장소에 없습니다.

## 제품 메모

자세한 아키텍처·화면 위치는 `replit.md`를 참고하세요.
