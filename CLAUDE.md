# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

COMPILE은 암호화폐 모의투자 플랫폼입니다. 백엔드는 Spring Boot, 프론트엔드는 React(CRA)입니다. 신규 사용자는 가상 자산 10,000,000 KRW로 시작하며, CoinGecko 상위 20개 코인을 원화 시세로 거래합니다. 코드 주석, UI 문구, README는 한국어로 작성되어 있습니다.

앱 코드는 중첩 폴더인 `Crypto_Project/` 안에 있습니다. 저장소 루트에는 `README.md`와 `docs/`(스크린샷, ERD, 발표 PDF)만 있습니다.

## 명령어

백엔드 (`Crypto_Project/backend`, Java 17, Gradle wrapper):
```bash
./gradlew bootRun          # Windows: gradlew.bat bootRun — :8080에서 실행
./gradlew build
./gradlew test             # 아직 src/test 없음
./gradlew test --tests 'crypto.demo.SomeTest.method'   # 단일 테스트
```

프론트엔드 (`Crypto_Project/frontend`, react-scripts 5 / React 19):
```bash
npm install
npm start                  # :3000
npm run build
npm test                   # Jest watch 모드; 단일 파일: CI=true npm test -- src/App.test.js
```
ESLint는 CRA(`react-app` 설정)를 통해 실행됩니다. 별도의 lint 스크립트는 없습니다.

## 로컬 실행

- **Oracle XE가 필요합니다.** 데이터소스: `jdbc:oracle:thin:@//localhost/XEPDB1`, 사용자 `compiles`. `ddl-auto=none`이라 Hibernate가 테이블을 만들지 않습니다. `USERS`, `TRADES`, `PORTFOLIO`, `TOTALPORTFOLIO` 테이블이 미리 있어야 합니다(`docs/images/erd.png` 참고). 엔티티를 바꾸면 스키마도 직접 맞춰 바꿔야 합니다.
- **비밀 값:** `backend/src/main/resources/application-secret.properties.example`을 `application-secret.properties`로 복사합니다(gitignore 대상). `application.properties`가 이 파일을 불러옵니다. 여기에 DB 비밀번호와 CoinGecko, 한국수출입은행 환율 API(`exchange.api.key`), CoinDesk, Gemini 키를 넣습니다. Gemini 키는 두 이름으로 읽힙니다: `gemini.api.key`(GeminiService)와 `GEMINI_API_KEY`(AnalysisController).

## 아키텍처

**백엔드** (`crypto.demo`): 일반적인 Controller → Service → Repository 계층 구조입니다. 패키지 이름 표기가 일관되지 않습니다. `Entity`와 `Service`는 대문자로 시작하고, `controller`, `dto`, `repository`, `config`는 소문자입니다. 각 파일은 지금 쓰는 패키지에 그대로 두세요.

- **인증을 강제하지 않습니다.** `SecurityConfig`는 모든 요청을 허용하고 CSRF를 끕니다. 실제 역할은 `BCryptPasswordEncoder` 빈 등록뿐입니다. 로그인(`/auth`)은 사용자 정보를 반환하고, 이후 프론트엔드가 요청 경로와 본문에 `userId`를 직접 넣어 보냅니다. CORS는 `SecurityConfig`와 `WebConfig` 양쪽에 설정되어 있고(origin `localhost:3000`), 일부 컨트롤러에는 `@CrossOrigin`도 붙어 있습니다.
- **시세:** `MarketService`가 가격의 단일 기준입니다. `@Scheduled` 작업이 5분마다 CoinGecko에서 상위 20개 코인을 가져와 USD·KRW 가격을 메모리 맵에 보관합니다. 모든 포트폴리오 평가에는 `getCurrentPriceKRW(symbol)`(소문자 심볼)을 씁니다. USD→KRW 환율은 `ExchangeService`/`ExchangeRateCacheService`가 제공합니다. 이와 별개로 `CoinController`는 WebClient `Mono` 결과를 Caffeine으로 캐싱합니다(`coins` 캐시, TTL 5분; `CacheConfig`가 리액티브 타입용 비동기 캐시 모드를 켭니다). 캐싱의 대부분은 외부 API 호출 제한을 넘지 않기 위한 것입니다.
- **거래 흐름:** `TradeService.createTrade`는 하나의 `@Transactional`로 실행됩니다. `Users.balance`를 확인·갱신하고 `Trade`를 저장한 뒤 `PortfolioService.processTrade`를 호출합니다. 이 메서드가 코인별 `Portfolio` 행을 생성하거나 갱신합니다(복합 키 `PortfolioId` = 사용자 + 코인 심볼). `orderType` 값은 한국어 문자열 `"매수"`와 `"매도"`입니다.
- **총 자산:** `TotalPortfolioManagerService`가 `TOTALPORTFOLIO`(총 매수금액, 평가금액, 손익, 초기 자본 1천만 원 대비 수익률)를 다시 계산합니다. `PortfolioService.getPortfolioByUserId`의 부수 효과로 실행되므로, GET 요청도 DB에 씁니다.
- **랭킹:** `RankingController`는 JPA가 아니라 `JdbcTemplate` raw SQL과 Oracle `RANK()`/`NVL`을 씁니다.
- **AI·뉴스:** `GeminiService`/`AnalysisController`가 AI 코인 분석을 만듭니다. `NewsService`는 CoinDesk 뉴스를 가져오고 제목을 Gemini로 번역합니다.

**프론트엔드** (`src/`): React Router 라우트는 `App.jsx`에, 페이지는 `pages/`에, 공용 UI는 `components/`에, 데이터 조회는 `hooks/`(`useCoinData`, `useAIAnalysis` 등)와 `api/marketApi.js`에 있습니다. 스타일은 CSS Modules(`*.module.css`)를 씁니다.
- 로그인 상태는 `context/AuthContext.jsx`에서 관리하고 `sessionStorage`(`loginId`, `userId`, `userName`, `balance`)에 저장합니다.
- 대부분의 컴포넌트는 axios나 fetch로 `http://localhost:8080/...`을 직접 호출합니다. `setupProxy.js`도 `/api`를 :8080으로 프록시하지만, 코드에서는 상대 URL을 거의 쓰지 않습니다.
- 용어 사전 기능과 일부 대체 데이터는 정적 JSON(`utils/DictionaryData.json`, `db/*.json`, `utils/data.json`)입니다.
