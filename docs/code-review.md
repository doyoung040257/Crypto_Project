# COMPILE 코드 리뷰

- 리뷰 일자: 2026-12-30
- 대상: `main` 브랜치 (`d5af3b0`)
- 범위: 백엔드 거래·포트폴리오·인증 흐름(`crypto.demo`), 프론트엔드 모의투자·마이페이지·로그인 화면
- 이번 리뷰에서는 소스 코드를 수정하지 않았습니다. 이 문서만 추가했습니다.

## 리뷰 기준 적용 방법

받은 기준은 업무 관리 시스템(팀, 담당자, 업무 상태) 기준이라 이 프로젝트에 그대로 들어맞지 않습니다. 아래처럼 바꿔 적용했습니다.

| 기준 | 이 프로젝트에서 확인한 내용 |
|---|---|
| 요구사항 | 별도 API 명세 문서가 없습니다(`README.md`, `docs/`에도 없음). 그래서 **프론트엔드가 실제로 보내고 기대하는 요청·응답**과 **백엔드 구현**을 서로 맞대어 비교했습니다. |
| 비즈니스 로직 | 팀 소속 → **요청한 사람이 그 계정의 주인인가**, 담당자 → **그 코인을 실제로 보유했는가, 잔액이 충분한가**, 업무 상태 → **주문 유형(`매수`/`매도`), 가격, 수량이 정책에 맞는가** |
| 데이터 | 실패한 주문이 `USERS.balance`, `TRADES`, `PORTFOLIO`, `TOTALPORTFOLIO`를 바꾸지 않는가 |
| 코드 구조 | 현재 기능에 쓰이지 않는 클래스, 엔드포인트, 쿼리, 중복 설정 |
| 예외 처리 | 서비스에서 던진 예외가 알맞은 HTTP 상태와 메시지로 화면까지 전달되는가 |
| 프론트엔드 | API 실패 시 화면이 성공했거나 데이터가 비어 있는 것처럼 보이지 않는가 |

### 상태 표기

- **확인됨**: 코드 경로만으로 결과가 정해집니다. 실행하지 않아도 결론이 바뀌지 않습니다.
- **조건부 확인**: 코드상 문제는 분명하지만, 특정 조건(외부 API 실패, 실제 DB 스키마 등)에서만 나타납니다.
- **미확인**: 가능성이 높지만 실행이나 DB 확인이 있어야 판단할 수 있습니다.

이번 리뷰에서 서버와 DB를 실제로 띄워 재현하지는 않았습니다(Oracle XE, 외부 API 키 필요). 항목마다 적은 **확인 방법**으로 재현할 수 있습니다. 예시의 `curl`은 백엔드가 `localhost:8080`에서 실행 중이라고 가정합니다.

### 수정 필요성

- **필수**: 잔액, 보유 수량, 계정 같은 핵심 데이터가 잘못되거나 다른 사람 계정을 조작할 수 있습니다. 배포 전에 고쳐야 합니다.
- **권장**: 사용자가 잘못된 정보를 보거나 오류 원인을 알 수 없습니다. 가까운 시일 안에 고치는 것이 좋습니다.
- **선택**: 정리 차원의 개선입니다.

---

## 요약

| ID | 기준 | 문제 | 상태 | 수정 |
|---|---|---|---|---|
| B-1 | 비즈니스 로직·데이터 | 보유하지 않은 코인을 매도하면 잔액이 늘고 보유 수량도 생긴다 | 확인됨 | 필수 |
| B-2 | 비즈니스 로직 | 체결 가격을 클라이언트가 정한다 | 확인됨 | 필수 |
| B-3 | 비즈니스 로직·데이터 | 음수·0 수량과 가격을 막지 않는다 | 확인됨 | 필수 |
| B-4 | 비즈니스 로직 | 요청자가 계정 주인인지 확인하지 않는다 | 확인됨 | 필수 |
| B-5 | 비즈니스 로직 | `userId`만 알면 누구의 비밀번호든 바꿀 수 있다 | 확인됨 | 필수 |
| B-6 | 비즈니스 로직·데이터 | 거래할 때마다 매입금액을 현재 시세로 덮어써 손익이 사라진다 | 확인됨 | 필수 |
| B-7 | 비즈니스 로직 | 전량 매도 등으로 총 매수금액이 0 이하가 되면 수익률이 0%로 고정된다 | 확인됨 | 필수 |
| B-8 | 데이터 | 시세가 없으면 0원으로 계산한다 | 조건부 확인 | 필수 |
| E-1 | 예외 처리 | 모든 업무 예외가 500으로 나가고 메시지가 빠진다 | 확인됨 | 권장 |
| E-2 | 예외 처리·요구사항 | 실패해도 200 OK와 문자열을 반환하는 엔드포인트가 있다 | 확인됨 | 권장 |
| E-3 | 요구사항 | 거래가 없는 신규 사용자의 총 포트폴리오 조회가 500이다 | 확인됨 | 권장 |
| D-1 | 데이터 | GET 요청이 트랜잭션 없이 DB에 쓴다 | 확인됨 | 권장 |
| D-2 | 데이터 | 동시 주문 시 잔액 갱신이 유실될 수 있다 | 미확인 | 권장 |
| D-3 | 데이터 | 거래 수량 소수 자릿수가 2자리로 선언되어 있다 | 미확인 | 권장 |
| D-4 | 보안·데이터 | 로그인 시 평문 비밀번호와 해시를 콘솔에 출력한다 | 확인됨 | 필수 |
| F-1 | 프론트엔드 | 마이페이지 조회가 실패하면 "보유 종목 없음" 화면이 뜬다 | 확인됨 | 권장 |
| F-2 | 프론트엔드 | 비밀번호 재설정 실패 시 아무 반응이 없다 | 확인됨 | 권장 |
| F-3 | 프론트엔드 | 주문 화면의 잔액·보유 조회 실패를 0으로 표시한다 | 확인됨 | 권장 |
| F-4 | 프론트엔드 | 랭킹 조회가 실패하면 "로딩 중"이 계속된다 | 확인됨 | 권장 |
| F-5 | 프론트엔드·요구사항 | 서버가 계산한 순위를 덮어써 동점 처리가 사라진다 | 확인됨 | 선택 |
| F-6 | 프론트엔드 | 매도 가능 검사가 총액이 아니라 단가와 비교한다 | 확인됨 | 권장 |
| S-1 | 코드 구조 | 잔액 검사를 우회하는 중복 거래 엔드포인트 `/api/portfolio/execute` | 확인됨 | 필수 |
| S-2 | 코드 구조 | 쓰이지 않는 클래스·쿼리·엔드포인트·주석 코드 | 확인됨 | 선택 |
| S-3 | 코드 구조 | CORS 설정이 세 군데에 있다 | 확인됨 | 선택 |
| S-4 | 코드 구조 | 주석·DTO 설명이 실제 값과 다르다 | 확인됨 | 선택 |

---

## 1. 비즈니스 로직·데이터

### B-1. 보유하지 않은 코인을 매도하면 잔액이 늘고 보유 수량도 생긴다

- **상태**: 확인됨 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/Service/TradeService.java:83-84` `createTrade`
  - `backend/src/main/java/crypto/demo/Service/PortfolioService.java:90-91, 98, 137-140` `processTrade`
- **근거**
  - `createTrade`는 `매도`일 때 보유 여부를 보지 않고 바로 잔액을 더합니다.
    ```java
    } else if (dto.getOrderType().equalsIgnoreCase("매도")) {
        user.setBalance(user.getBalance().add(totalPrice));
    ```
  - `processTrade`는 기존 포트폴리오가 없으면 주문 유형과 상관없이 `createNewPortfolio`를 호출합니다. 매도인데도 **양수 수량의 보유 행이 생깁니다.**
    ```java
    if (existingPortfolio != null) { ... }
    else {
        createNewPortfolio(userId, cryptoName, cryptoSymbol, tradePrice, tradeQuantity);
    }
    ```
  - 보유 수량 초과 검사(`PortfolioService.java:115-117`)는 기존 행이 있을 때만 실행됩니다.
- **발생 조건**: 한 번도 사지 않은 코인으로 `POST /api/trades`에 `orderType: "매도"`를 보낼 때. 화면(`Trade_Board.jsx:86`)은 보유 수량 0이면 막지만, API를 직접 호출하면 그대로 통과합니다.
- **결과**: 잔액이 `가격 × 수량`만큼 늘고, 같은 수량의 코인을 보유한 것으로 기록됩니다. 돈과 코인이 동시에 생깁니다.
- **확인 방법**
  ```bash
  curl -X POST localhost:8080/api/trades -H "Content-Type: application/json" \
    -d '{"userId":1,"cryptoName":"Solana","cryptoSymbol":"sol","orderType":"매도","tradePrice":100000,"tradeQuantity":10}'
  curl localhost:8080/api/trades/users/1   # 잔액이 1,000,000 증가
  curl localhost:8080/api/portfolio/1      # sol 10개 보유로 표시
  ```
- **수정 제안**: `processTrade`에서 매도인데 기존 행이 없거나 수량이 부족하면 예외를 던집니다. 보유 검사를 잔액 변경보다 먼저 하면 흐름이 더 분명해집니다(같은 트랜잭션이라 지금도 예외 시 롤백은 됩니다).

### B-2. 체결 가격을 클라이언트가 정한다

- **상태**: 확인됨 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/Service/TradeService.java:72-73`
  - `frontend/src/pages/Simulated_Trading/Trade_Board.jsx:177-188, 94`
  - `frontend/src/pages/Simulated_Trading/Simulated_Trading.jsx:63-66`
- **근거**
  - 서버는 요청 본문의 `tradePrice`를 그대로 체결가로 씁니다. `MarketService.getCurrentPriceKRW`와 비교하지 않습니다.
    ```java
    BigDecimal totalPrice = dto.getTradePrice().multiply(dto.getTradeQuantity());
    ```
  - 화면에서도 가격 입력란이 편집 가능합니다(`<input type="number" ... onChange={(e) => setPrice(...)}>`).
  - 화면 기본 가격은 코인을 선택한 순간의 `coin.currentPrice × usdToKrw`로 고정됩니다. 목록은 1초마다 새로 받지만 `KRW`는 다시 계산하지 않습니다.
- **발생 조건**: 가격란에 1을 넣고 매수하거나, 시세보다 높은 가격으로 매도할 때. 프론트 검사는 `price <= 0`만 막습니다.
- **결과**: 비트코인을 1원에 사서 시세로 평가받는 식으로 자산을 무한히 불릴 수 있습니다. 랭킹이 의미가 없어집니다.
- **확인 방법**: 모의투자 화면에서 가격을 `1`로 바꾸고 매수한 뒤 마이페이지 수익률을 봅니다. 또는 `tradePrice: 1`로 `POST /api/trades`를 보냅니다.
- **수정 제안**: 시장가 주문이라면 서버가 `marketService.getCurrentPriceKRW(symbol)`로 체결가를 정하고 요청의 `tradePrice`는 무시합니다(시세가 없으면 거부, B-8 참고). 지정가 주문을 지원하려면 별도 정책이 필요합니다.

### B-3. 음수·0 수량과 가격을 막지 않는다

- **상태**: 확인됨 · **수정**: 필수
- **위치**: `backend/src/main/java/crypto/demo/Service/TradeService.java:65-67, 78-82`
- **근거**: null만 검사합니다. 부호 검사, `@Valid`, Bean Validation이 없습니다(백엔드 전체에서 `@Valid` 0건).
  ```java
  if (dto.getTradePrice() == null || dto.getTradeQuantity() == null) { throw ... }
  ```
- **발생 조건**: `orderType: "매수"`, `tradeQuantity: -1`을 보낼 때. `totalPrice`가 음수라 `balance.compareTo(totalPrice) < 0`이 거짓이 되고 `balance.subtract(음수)`로 **잔액이 늘어납니다.** 기존 보유가 없으면 음수 수량 보유 행이 생깁니다. 수량 0이면 금액 0짜리 거래가 저장됩니다.
- **확인 방법**
  ```bash
  curl -X POST localhost:8080/api/trades -H "Content-Type: application/json" \
    -d '{"userId":1,"cryptoName":"Bitcoin","cryptoSymbol":"btc","orderType":"매수","tradePrice":100000000,"tradeQuantity":-1}'
  ```
- **수정 제안**: 가격·수량이 0보다 큰지 서버에서 검사합니다. `cryptoSymbol`이 상위 20개 코인에 있는지도 함께 확인합니다(지금은 아무 문자열이나 저장됩니다).

### B-4. 요청자가 계정 주인인지 확인하지 않는다

- **상태**: 확인됨 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/config/SecurityConfig.java:50-54`
  - `backend/src/main/java/crypto/demo/controller/TradeController.java:24-41`
  - `PortfolioController.java:32-35`, `TotalPortfolioController.java:19-33`
- **근거**: 모든 요청을 `permitAll()`로 열어 두고, 대상 사용자를 경로나 본문의 `userId`로만 정합니다. 로그인(`/auth/login`)은 사용자 정보만 돌려주고 세션이나 토큰을 발급하지 않습니다. 프론트는 이 값을 `sessionStorage`에 두고(`AuthContext.jsx:26-29`) 그대로 보냅니다.
- **발생 조건**: 다른 숫자 `userId`로 요청을 보낼 때.
- **결과**: 다른 사람의 거래 내역·잔액·포트폴리오를 조회하고, 그 계정으로 주문할 수 있습니다. 개발자 도구에서 `sessionStorage.userId`만 바꿔도 됩니다.
- **확인 방법**: 사용자 A로 로그인한 뒤 `curl localhost:8080/api/trades/<B의 userId>`를 호출합니다.
- **수정 제안**: 로그인 시 세션(또는 JWT)을 발급하고, 서버가 인증 정보에서 사용자를 꺼내 쓰도록 바꿉니다. 경로·본문의 `userId`는 없애거나 인증된 사용자와 같은지 검사합니다. 학습용 프로젝트라 범위가 크다면 최소한 README에 "인증 미구현"을 명시하는 것이 좋습니다.

### B-5. `userId`만 알면 누구의 비밀번호든 바꿀 수 있다

- **상태**: 확인됨 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/controller/PasswordController.java:38-49` `resetPassword`
  - `backend/src/main/java/crypto/demo/Service/PasswordService.java:28-35` `updatePassword`
  - `frontend/src/pages/Login/ResetPassword/ResetPassword.jsx:11, 23-30`
- **근거**: 본인 확인(`/auth/findpassword`)과 변경(`/auth/resetpassword`)이 서버에서 연결되어 있지 않습니다. 변경 요청은 `{userId, newPassword}`만 받고, 앞 단계를 통과했는지 확인하는 토큰이 없습니다. `userId`는 순차 번호이고 `/api/rankings` 응답(`id` 필드)에도 모든 사용자 것이 그대로 나옵니다. 새 비밀번호 길이 등 규칙도 서버에서 검사하지 않습니다.
- **발생 조건**: 누구든 아래 요청을 보낼 때.
- **확인 방법**
  ```bash
  curl localhost:8080/api/rankings                     # 모든 사용자의 id 확인
  curl -X POST localhost:8080/auth/resetpassword -H "Content-Type: application/json" \
    -d '{"userId":1,"newPassword":"a"}'               # 200, 비밀번호 변경됨
  ```
- **수정 제안**: 본인 확인에 성공하면 짧은 유효시간의 일회용 토큰을 발급하고, 재설정은 그 토큰으로만 허용합니다. 비밀번호 규칙을 서버에서도 검사합니다.

### B-6. 거래할 때마다 매입금액을 현재 시세로 덮어써 손익이 사라진다

- **상태**: 확인됨 · **수정**: 필수
- **위치**: `backend/src/main/java/crypto/demo/Service/PortfolioService.java:94-118` `processTrade`
- **근거**: 기존 보유분이 있으면 원래 매입금액(`oldBuyPrice`)을 쓰지 않고 `기존 수량 × 현재 시세`를 새 기준으로 삼습니다. `oldBuyPrice`는 읽기만 하고 쓰지 않습니다.
  ```java
  BigDecimal currentTotalValue = oldQuantity.multiply(currentPrice);
  // 매수
  newBuyPrice = currentTotalValue.add(tradePrice.multiply(tradeQuantity));
  // 매도
  newBuyPrice = currentTotalValue.subtract(tradePrice.multiply(tradeQuantity));
  ```
- **발생 조건**: 이미 보유한 코인을 추가 매수하거나 일부 매도할 때.
- **예시**: BTC 1개를 1억에 샀고 시세가 1.2억이 됐습니다. 0.1개(1,200만 원)를 추가 매수하면 `buyPrice = 1.2억 + 0.12억 = 1.32억`이 됩니다. 원래 투자금은 1.12억인데, 화면의 손익은 2,000만 원에서 0원으로 바뀝니다. 매도 쪽도 같아서, 매도 가격이 시세보다 높으면 `buyPrice`가 음수가 될 수 있습니다.
- **영향**: 코인별 손익·손익률(`getPortfolioByUserId`)과 `TOTALPORTFOLIO.totalProfit`이 "마지막 거래 이후 손익"이 됩니다. 총 수익률은 초기 자본 기준이라 직접 영향은 없지만, B-7과 엮입니다.
- **확인 방법**: 같은 코인을 시세가 바뀐 뒤 두 번 매수하고, `PORTFOLIO.buy_price`가 두 매수 금액의 합과 같은지 비교합니다.
- **수정 제안**: 이동평균법을 쓴다면 매수는 `newBuyPrice = oldBuyPrice + 매수금액`, 매도는 `newBuyPrice = oldBuyPrice × (남은 수량 / 기존 수량)`(= 평균단가 × 남은 수량)로 계산합니다. `PortfolioRepository.updateForBuy`에 매수 쪽 식은 이미 있습니다(S-2 참고).

### B-7. 총 매수금액이 0 이하가 되면 수익률이 0%로 고정된다

- **상태**: 확인됨 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/Service/TotalPortfolioManagerService.java:59-63`
  - `backend/src/main/java/crypto/demo/controller/RankingController.java:23-25`
- **근거**: 수익률 식 자체는 초기 자본 1천만 원 기준인데, `totalInvested > 0`일 때만 계산합니다.
  ```java
  if (totalInvested.compareTo(BigDecimal.ZERO) > 0) {
      totalRate = totalEvaluation.add(userBalance).subtract(InitialCapital) ...
  }
  ```
- **발생 조건**: 전량 매도하면 B-6의 식 때문에 `buyPrice`가 0(시세로 팔면)이나 음수(시세보다 비싸게 팔면)가 됩니다. 수량 0인 행도 지워지지 않고 남습니다. 이때 잔액이 1,500만 원이어도 수익률은 0%로 저장됩니다.
- **영향**: 수익률 랭킹(`criteria=profitRate`)이 틀립니다. 수익을 실현하고 현금으로 들고 있는 사용자가 0%로 내려갑니다.
- **확인 방법**: 코인을 사고 시세가 오른 뒤 전량 매도합니다. 그다음 `GET /api/totalportfolio/{userId}`의 `totalRate`와 `/api/rankings?criteria=profitRate`를 봅니다.
- **수정 제안**: 수익률은 `totalInvested`와 상관없이 `(평가금액 + 잔액 − 초기 자본) / 초기 자본`으로 항상 계산합니다. 수량 0 행은 삭제하거나 계산에서 뺍니다.

### B-8. 시세가 없으면 0원으로 계산한다

- **상태**: 조건부 확인 · **수정**: 필수
- **위치**
  - `backend/src/main/java/crypto/demo/Service/MarketService.java:186-188` `getCurrentPriceKRW`
  - `backend/src/main/java/crypto/demo/Service/PortfolioService.java:94-96` (소문자 변환 없음)
  - `PortfolioService.java:45-46`, `TotalPortfolioManagerService.java:37-38` (소문자 변환 있음)
- **근거**: 시세 맵에 없는 심볼은 `getOrDefault(symbol, 0.0)`으로 0을 돌려줍니다. 호출하는 쪽은 0을 실제 가격처럼 씁니다. 같은 값을 조회하는데 `processTrade`만 `toLowerCase()`를 하지 않습니다.
- **발생 조건**
  1. 서버 기동 직후 첫 `@Scheduled` 실행이 끝나기 전, 또는 CoinGecko 호출이 실패해 캐시가 비어 있을 때(`MarketService.java:66-69`는 실패해도 예외 없이 return)
  2. 대문자 심볼(`"BTC"`)로 `POST /api/trades`나 `/api/portfolio/execute`를 호출할 때. 정상 화면은 CoinGecko 소문자 심볼을 보내므로 화면 경로에서는 나타나지 않습니다.
  3. 시가총액 순위가 바뀌어 상위 20개에서 빠진 코인을 보유하고 있을 때
- **결과**: 평가금액 0, 손익률 −100%가 저장되어 랭킹에 반영됩니다. 이 상태에서 추가 매수하면 B-6 식에 따라 `buyPrice = 0 + 새 매수금액`이 되어 **기존 투자금이 기록에서 사라집니다.**
- **확인 방법**: CoinGecko 키를 비우고 서버를 띄운 뒤 `GET /api/portfolio/{userId}`를 호출합니다. 또는 대문자 심볼로 기존 보유 코인을 추가 매수하고 `PORTFOLIO.buy_price`를 봅니다.
- **수정 제안**: 시세가 없으면 예외로 처리하고 주문을 거부합니다. 조회 화면에는 "시세 없음"으로 표시합니다. 심볼 정규화는 한 곳에서 합니다.

---

## 2. 예외 처리·요구사항

### E-1. 모든 업무 예외가 500으로 나가고 메시지가 빠진다

- **상태**: 확인됨(응답 본문 형태는 실행 확인 권장) · **수정**: 권장
- **위치**
  - 백엔드 전체: `@ControllerAdvice`·`@ExceptionHandler` 0건
  - `TradeService.java:66, 70, 80, 86`, `PortfolioService.java:116`, `AuthService.java:34-41, 76, 94`, `TotalPortfolioService.java:23, 44, 47`
  - `frontend/src/pages/Simulated_Trading/Trade_Board.jsx:117-120`
- **근거**: "잔액이 부족합니다", "아이디 또는 비밀번호가 틀렸습니다", "이미 사용중인 아이디입니다" 같은 예외가 `IllegalArgumentException`/`RuntimeException`으로 컨트롤러 밖까지 나갑니다. 처리기가 없어서 Spring Boot 기본 오류 응답(500)이 됩니다. Spring Boot 3.4(`build.gradle:3`) 기본값 `server.error.include-message=never`라 본문에 메시지가 없고, `application.properties`에서 바꾸지도 않습니다.
- **발생 조건과 결과**
  - 잔액 부족 매수 → 500. 화면은 `errorData.message`를 기대하지만 값이 없어 `res.statusText`로 넘어갑니다. HTTP/1.1에서 Tomcat은 사유 문구를 보내지 않아 보통 빈 문자열이므로 "주문내역 저장에 실패했습니다: "만 보입니다. 사용자는 원인을 모릅니다.
  - 잘못된 비밀번호 로그인 → 400/401이 아니라 500. 화면은 기본 문구로 대체해서 보이는 결과는 맞지만, 서버 장애와 구별할 수 없습니다.
  - 가입 시 전화번호 중복 → 500. 화면은 "회원가입에 실패하였습니다"만 표시합니다(`Signup.jsx:130`). 전화번호는 사전 중복 확인 API도 없습니다.
- **확인 방법**: 잔액보다 큰 금액으로 매수하고 브라우저 Network 탭에서 상태 코드와 본문을 봅니다.
- **수정 제안**: `@RestControllerAdvice`에서 입력·정책 위반은 400(또는 409), 없는 사용자는 404, 로그인 실패는 401로 바꾸고 `{ "message": "..." }` 형태로 통일합니다. 프론트는 그 `message`를 표시합니다.

### E-2. 실패해도 200 OK와 문자열을 반환하는 엔드포인트가 있다

- **상태**: 확인됨 · **수정**: 권장(S-1로 삭제하면 해결)
- **위치**
  - `backend/src/main/java/crypto/demo/controller/PortfolioController.java:21-29` `executeTrade`
  - `backend/src/main/java/crypto/demo/controller/TotalPortfolioController.java:19-27` `calculateTotalPortfolio`
  - 비슷한 형태: `PasswordController.java:44-48`(모든 예외를 400으로, 원인 숨김)
- **근거**
  ```java
  } catch (Exception e) {
      return "Error executing trade: " + e.getMessage();   // HTTP 200
  }
  ```
- **결과**: 호출하는 쪽은 `res.ok`로 실패를 알 수 없습니다. 예외 메시지가 그대로 노출됩니다.
- **확인 방법**: BTC를 보유한 사용자로 보유량보다 많은 매도를 보냅니다.
  ```bash
  curl -i -X POST localhost:8080/api/portfolio/execute -H "Content-Type: application/json" \
    -d '{"userId":1,"cryptoName":"Bitcoin","cryptoSymbol":"btc","orderType":"매도","tradePrice":1,"tradeQuantity":999999}'
  # HTTP/1.1 200, 본문: Error executing trade: 매도 수량이 보유 수량보다 많습니다.
  ```
  `/api/totalportfolio/calculate/{userId}`는 보유 코인이 없는 사용자에게도 아무것도 하지 않고 "successfully"를 반환합니다(`TotalPortfolioManagerService.java:28`의 조기 return).
- **수정 제안**: 예외를 잡지 말고 E-1의 공통 처리기에 맡깁니다.

### E-3. 거래가 없는 신규 사용자의 총 포트폴리오 조회가 500이다

- **상태**: 확인됨 · **수정**: 권장
- **위치**
  - `backend/src/main/java/crypto/demo/Service/TotalPortfolioService.java:46-47`
  - `backend/src/main/java/crypto/demo/Service/TotalPortfolioManagerService.java:28`
- **근거**: 보유 코인이 없으면 `calculateAndSaveTotalPortfolio`가 아무것도 저장하지 않고 return합니다. 그래서 `TOTALPORTFOLIO` 행이 없고, 조회는 `"총 포트폴리오 없음"` 예외 → 500이 됩니다.
- **발생 조건**: 가입 직후 모의투자 화면이나 마이페이지에 들어갈 때. 두 화면 모두 이 API를 호출합니다.
- **결과**: 정상 상태(아직 거래 안 함)가 서버 오류로 응답됩니다. 화면은 F-1, F-3처럼 실패를 숨기므로 겉으로는 드러나지 않지만, 로그에는 매번 500이 쌓입니다.
- **확인 방법**: 새 계정을 만들고 `curl -i localhost:8080/api/totalportfolio/<새 userId>`.
- **수정 제안**: 행이 없으면 0으로 채운 DTO(수익률 0%)를 200으로 반환합니다.

---

## 3. 데이터

### D-1. GET 요청이 트랜잭션 없이 DB에 쓴다

- **상태**: 확인됨 · **수정**: 권장
- **위치**
  - `backend/src/main/java/crypto/demo/Service/PortfolioService.java:34-37` `getPortfolioByUserId`
  - `backend/src/main/java/crypto/demo/Service/TotalPortfolioManagerService.java:25` (`@Transactional` 없음)
- **근거**: `GET /api/portfolio/{userId}`가 매번 `TOTALPORTFOLIO`를 다시 계산해 저장합니다. 메서드에 트랜잭션이 없어서, 조회 중간에 다른 요청이 잔액이나 보유 수량을 바꾸면 서로 다른 시점의 값이 섞여 저장됩니다. 마이페이지는 30초마다(`MyPage.jsx:144-149`), 모의투자 화면은 거래마다 이 GET을 호출합니다.
- **결과**: 랭킹 수치가 "누가 마지막으로 마이페이지를 열었는가"에 따라 바뀝니다. 한 번도 조회하지 않은 사용자의 총 자산은 시세가 변해도 갱신되지 않습니다.
- **확인 방법**: 사용자 A의 마이페이지를 열지 않은 채 시세 변동을 기다린 뒤 `TOTALPORTFOLIO.totalEvaluation`을 실제 계산값과 비교합니다.
- **수정 제안**: 조회는 계산만 하고 저장하지 않습니다. 랭킹용 값은 거래 시점과 스케줄러(시세 갱신 후)에서 갱신하거나, 랭킹 조회 시 계산합니다.

### D-2. 동시 주문 시 잔액 갱신이 유실될 수 있다

- **상태**: 미확인 · **수정**: 권장
- **위치**: `TradeService.java:69-88`, `Entity/Users.java` (`@Version` 없음), `PortfolioService.java:90-135`
- **근거**: 잔액을 읽고 → 검사하고 → 새 값을 쓰는 흐름에 행 잠금이나 낙관적 잠금이 없습니다. Oracle 기본 격리 수준(READ COMMITTED)에서는 두 요청이 같은 잔액을 읽을 수 있습니다.
- **발생 조건**: 같은 사용자가 거의 동시에 두 번 매수(더블 클릭, 스크립트 반복 호출). 두 요청이 모두 잔액 검사를 통과하고 마지막 저장만 남을 수 있습니다. 같은 코인의 첫 매수가 동시에 오면 `PORTFOLIO` 복합 키 충돌로 한쪽이 실패할 수도 있습니다.
- **확인 방법**: 잔액이 600만 원일 때 500만 원 매수 요청 두 개를 동시에 보냅니다(예: 같은 `curl`을 `&`로 두 번). 두 건이 모두 성공하는지, 최종 잔액과 `TRADES` 합계가 맞는지 확인합니다.
- **수정 제안**: `UsersRepository`에 `@Lock(PESSIMISTIC_WRITE)` 조회를 추가하거나 `Users`에 `@Version`을 둡니다. 프론트는 요청 중 버튼을 비활성화합니다.

### D-3. 거래 수량 소수 자릿수가 2자리로 선언되어 있다

- **상태**: 미확인(실제 DDL에 따라 다름) · **수정**: 권장
- **위치**: `backend/src/main/java/crypto/demo/Entity/Trade.java:38` vs `Entity/Portfolio.java:34`
- **근거**: `TRADES.TRADE_QUANTITY`는 `scale = 2`, `PORTFOLIO.quantity`는 `scale = 8`로 선언되어 있습니다. `ddl-auto=none`이라 이 선언은 DB에 반영되지 않고 문서 역할만 합니다. ERD(`docs/images/erd.png`)에는 `decimal`로만 적혀 있어 정밀도를 알 수 없습니다.
- **발생 조건**: 실제 컬럼이 `NUMBER(20,2)`라면 0.0015 BTC 매수가 `TRADES`에는 0.00으로 반올림되어 저장되고, 포트폴리오에는 0.0015로 저장됩니다. 거래 내역 화면과 보유 수량이 맞지 않게 됩니다.
- **확인 방법**: `SELECT data_precision, data_scale FROM user_tab_columns WHERE table_name='TRADES' AND column_name='TRADE_QUANTITY';`
- **수정 제안**: 엔티티 선언과 DB 컬럼을 모두 소수 8자리로 맞춥니다. 스키마 변경은 직접 해야 합니다.

### D-4. 로그인 시 평문 비밀번호와 해시를 콘솔에 출력한다

- **상태**: 확인됨 · **수정**: 필수
- **위치**: `backend/src/main/java/crypto/demo/Service/AuthService.java:69-71, 79`
- **근거**
  ```java
  System.out.println("입력 password: " + dto.getPassword());
  System.out.println("DB 저장 password: " + user.getPassword());
  ```
- **결과**: 로그를 볼 수 있는 사람은 모든 사용자의 실제 비밀번호를 알 수 있습니다.
- **확인 방법**: 로그인 후 백엔드 콘솔을 봅니다.
- **수정 제안**: 이 출력문을 삭제합니다. 로그가 필요하면 `loginId`와 성공 여부만 남깁니다.

---

## 4. 프론트엔드

### F-1. 마이페이지 조회가 실패하면 "보유 종목 없음" 화면이 뜬다

- **상태**: 확인됨 · **수정**: 권장
- **위치**: `frontend/src/pages/MyPage/MyPage.jsx:120-136, 150-166`
- **근거**: 세 요청 중 하나라도 실패하면 예외를 던지고 `console.error`만 합니다. `portfolio`는 초기값 `[]`로 남고, 화면은 `portfolio.length === 0` 분기로 "보유하신 종목이 없습니다. 첫 번째 코인을 매수하고…"를 보여 줍니다.
- **발생 조건**: 백엔드가 꺼져 있거나, E-3처럼 `/api/totalportfolio`만 500이어도 발생합니다. 30초 자동 갱신 중 실패하면 예전 값이 경고 없이 그대로 남습니다.
- **결과**: 코인을 보유한 사용자가 "보유 종목 없음"을 보게 됩니다. 실패가 정상 상태처럼 보입니다.
- **확인 방법**: 코인을 보유한 계정으로 로그인한 뒤 백엔드를 끄고 마이페이지를 새로 고칩니다.
- **수정 제안**: `error` 상태를 두고 "데이터를 불러오지 못했습니다 / 다시 시도" 화면을 따로 보여 줍니다. 총 포트폴리오 실패가 포트폴리오 목록까지 막지 않도록 요청별로 처리합니다.

### F-2. 비밀번호 재설정 실패 시 아무 반응이 없다

- **상태**: 확인됨 · **수정**: 권장
- **위치**: `frontend/src/pages/Login/ResetPassword/ResetPassword.jsx:32-35`
- **근거**: `response.ok`일 때만 처리하고 `else`가 없습니다.
- **발생 조건**: 서버가 400을 반환할 때(`PasswordController.java:47`).
- **결과**: 버튼을 눌러도 아무 일도 없어서, 사용자는 바뀌었는지 알 수 없습니다. 새 비밀번호의 8자 이상 규칙도 placeholder에만 있고 검사하지 않습니다.
- **확인 방법**: `/resetpassword` 화면에서 DB에 없는 `userId`가 state로 넘어온 상태로 제출합니다.
- **수정 제안**: 실패 시 서버 메시지나 기본 문구를 표시합니다. 길이 검사를 추가합니다.

### F-3. 주문 화면의 잔액·보유 조회 실패를 0으로 표시한다

- **상태**: 확인됨 · **수정**: 권장
- **위치**: `frontend/src/pages/Simulated_Trading/Trade_Board.jsx:18-43`
- **근거**: `balanceRes.ok`가 아니면 아무것도 하지 않아 `binances` 초기값 0이 그대로 표시됩니다. 네트워크 오류도 `console.error`만 합니다.
- **결과**: "주문가능 0 KRW", "보유 현황 0개"가 실제 값처럼 보입니다. 주문을 시도하면 "주문 가능 금액이 부족합니다"가 떠서 원인을 잘못 알려 줍니다.
- **확인 방법**: 모의투자 화면을 연 상태에서 백엔드를 끄고 새로 고칩니다.
- **수정 제안**: 조회 실패 상태를 표시하고 주문 버튼을 비활성화합니다.

### F-4. 랭킹 조회가 실패하면 "로딩 중"이 계속된다

- **상태**: 확인됨 · **수정**: 권장
- **위치**
  - `frontend/src/hooks/useFetch.jsx:31` (`data`만 반환, `error`·`loading`은 버림)
  - `frontend/src/pages/Simulated_Trading/Rank_Board.jsx:6`
- **근거**: `useFetch`가 오류 상태를 내보내지 않아 호출하는 쪽은 실패를 알 수 없습니다. `Rank_Board`는 목록이 비면 항상 "데이터 로딩 중..."을 보여 줍니다. 같은 훅을 쓰는 코인 목록(`Simulated_Trading.jsx:19, 134`)도 "불러오는 중이거나 없습니다"로 실패와 로딩을 구분하지 않습니다.
- **확인 방법**: `/api/rankings`가 실패하도록(백엔드 종료) 한 뒤 모의투자 화면을 엽니다.
- **수정 제안**: `useFetch`가 `{ data, loading, error }`를 반환하도록 바꾸고 화면에서 구분합니다. 훅 주석에도 같은 제안이 적혀 있습니다.

### F-5. 서버가 계산한 순위를 덮어써 동점 처리가 사라진다

- **상태**: 확인됨 · **수정**: 선택
- **위치**: `frontend/src/pages/Simulated_Trading/Simulated_Trading.jsx:68-77`, `backend/.../RankingController.java:29`
- **근거**: 서버는 `RANK()`로 동점자에게 같은 순위를 줍니다. 화면은 `ranking_position: index + 1`로 다시 매깁니다.
- **발생 조건**: 거래하지 않은 신규 사용자는 모두 자산 1천만 원, 수익률 0%라 동점입니다. 서버는 모두 같은 순위를 주지만 화면에는 1, 2, 3…으로 나옵니다.
- **확인 방법**: 신규 계정 두 개를 만들고 `/api/rankings` 응답과 화면 순위를 비교합니다.
- **수정 제안**: 서버 값(`ranking_position`)을 그대로 씁니다. 서버와 화면 중 한쪽만 순위를 정하도록 정합니다.

### F-6. 매도 가능 검사가 총액이 아니라 단가와 비교한다

- **상태**: 확인됨 · **수정**: 권장
- **위치**: `frontend/src/pages/Simulated_Trading/Trade_Board.jsx:87`
- **근거**
  ```js
  if (tradeType === "매도" && availableAmount < price) return alert("판매가능액수가 부족합니다.");
  ```
  `availableAmount`는 보유분 평가금액(`evaluationPrice`)이고 `price`는 코인 1개 단가입니다. 단위가 다릅니다.
- **발생 조건**: BTC 0.01개(평가 약 140만 원)를 보유하고 단가 1.4억으로 0.005개를 팔려고 할 때 "판매가능액수가 부족합니다"로 막힙니다. B-8로 평가금액이 0이면 어떤 매도도 막힙니다.
- **확인 방법**: 단가보다 평가금액이 작은 만큼(1개 미만)만 보유한 상태에서 일부 매도를 시도합니다.
- **수정 제안**: 이 검사를 지우고 바로 위의 수량 검사(`quantity > ownedQuantity`)만 둡니다. 최종 검사는 서버에서 합니다(B-1).

---

## 5. 코드 구조

### S-1. 잔액 검사를 우회하는 중복 거래 엔드포인트

- **상태**: 확인됨 · **수정**: 필수
- **위치**: `backend/src/main/java/crypto/demo/controller/PortfolioController.java:21-29` (`POST /api/portfolio/execute`)
- **근거**: `PortfolioService.processTrade`를 직접 호출합니다. 이 경로는 잔액을 확인·차감하지 않고 `TRADES`에도 기록하지 않습니다. 프론트엔드에서는 호출하지 않습니다(`frontend/src` 검색 0건).
- **결과**: 누구나 돈을 쓰지 않고 보유 코인을 만들 수 있습니다. 실패해도 200을 반환합니다(E-2).
- **확인 방법**
  ```bash
  curl -X POST localhost:8080/api/portfolio/execute -H "Content-Type: application/json" \
    -d '{"userId":1,"cryptoName":"Bitcoin","cryptoSymbol":"btc","orderType":"매수","tradePrice":1,"tradeQuantity":100}'
  ```
- **수정 제안**: 엔드포인트를 삭제합니다. 거래 진입점은 `TradeService.createTrade` 하나로 둡니다.

### S-2. 쓰이지 않는 클래스·쿼리·엔드포인트·주석 코드

- **상태**: 확인됨(저장소 전체 검색 기준) · **수정**: 선택
- **목록**
  - `Service/CryptoService.java`, `Service/CryptoPriceApiService.java`: 어디에서도 주입·호출하지 않습니다.
  - `PortfolioRepository.updateForBuy`, `updateForSell` (`PortfolioRepository.java:26-50`): 호출 0건. 매도 쪽 평균단가 식(`(buyPrice − 매도금액) / (quantity − 수량)`)은 전량 매도 시 0으로 나누게 됩니다. 쓰지 않을 거면 지우고, B-6을 고칠 때 쓸 거면 매도 식을 바로잡아야 합니다.
  - `POST /api/totalportfolio/calculate/{userId}` (`TotalPortfolioController.java:19-27`): 프론트엔드 호출 0건.
  - `TradeService.java:29-45` 주석 처리된 `initializePortfolios`와, 그 때문에만 남은 미사용 import `jakarta.annotation.PostConstruct`(`TradeService.java:11`).
  - `DataLoader.java`: 시작 시 문구만 출력하고 본문은 모두 주석입니다.
  - `PortfolioController.java:4` 미사용 import `TotalPortfolioManagerService`, `PasswordController.java:3, 12` `java.util.Map` 중복 import, `TotalPortfolioService.java`·`TotalPortfolioManagerService.java`로 나뉜 총 포트폴리오 로직.
  - `MarketService.getTopCoins(int perPage)`: `perPage`를 쓰지 않습니다.
- **수정 제안**: 삭제하거나, 유지할 이유가 있으면 주석으로 남깁니다.

### S-3. CORS 설정이 세 군데에 있다

- **상태**: 확인됨 · **수정**: 선택
- **위치**: `config/SecurityConfig.java:40-48`, `config/WebConfig.java:17-19`, 각 컨트롤러의 `@CrossOrigin`
- **근거**: 허용 origin이 `SecurityConfig`에서는 `localhost:3000`과 `localhost:8080`, `WebConfig`와 컨트롤러에서는 `localhost:3000`입니다. 한쪽만 고치면 동작이 엇갈립니다.
- **수정 제안**: `SecurityConfig` 한 곳으로 모읍니다.

### S-4. 주석·DTO 설명이 실제 값과 다르다

- **상태**: 확인됨 · **수정**: 선택
- **위치와 근거**
  - `dto/TradeCreateDTO.java:15`(`// BUY / SELL`), `dto/PortfolioRequestDTO.java:18`(`("BUY" or "SELL")`): 실제 값은 `"매수"`/`"매도"`입니다. `"BUY"`를 보내면 400이 아니라 500(E-1)입니다.
  - `TradeService.java:97`: 한국어 문자열에 `toUpperCase()`는 효과가 없습니다. 반대로 `equalsIgnoreCase` 비교와 합쳐 보면 의도가 영어 값이었던 흔적입니다.
  - `TotalPortfolioManagerService.java:53-56`: 주석은 "총 평가금액 + 잔액 − 총 매수금액", 코드는 "총 평가금액 − 총 매수금액"입니다.
  - `PortfolioService.java:12`는 `jakarta.transaction.Transactional`, `TradeService.java:14`는 Spring `@Transactional`을 씁니다. 지금은 둘 다 런타임 예외에 롤백되고 같은 트랜잭션에 합류해서 동작은 같지만, `readOnly` 같은 옵션이 다릅니다. Spring 쪽으로 통일하는 것이 좋습니다.
  - 프론트가 보내는 `totalPrice`, `tradeTime`(`Trade_Board.jsx:96-97`)은 서버 DTO에 없어 무시됩니다. 서버가 계산하는 것이 맞으므로 프론트에서 빼면 됩니다.
- **수정 제안**: 주문 유형을 enum으로 바꾸거나, 최소한 주석과 실제 값을 맞춥니다.

---

## 실패 시 데이터 보존 확인 결과 (기준 "데이터" 요약)

| 실패 상황 | 저장·수정되는가 | 근거 |
|---|---|---|
| 잔액 부족 매수 | 안 됨 (예외가 잔액 변경 전에 발생) | `TradeService.java:79-81` |
| 보유 수량 초과 매도(보유 행 있음) | 안 됨 (잔액은 먼저 더해지지만 같은 트랜잭션에서 롤백) | `TradeService.java:62`, `PortfolioService.java:81, 115-117` |
| 보유하지 않은 코인 매도 | **저장됨** (잔액 증가 + 보유 행 생성) | B-1 |
| 음수 수량 매수 | **저장됨** (잔액 증가) | B-3 |
| 잘못된 주문 유형 | 안 됨 | `TradeService.java:85-87` |
| `/api/portfolio/execute` 호출 | **잔액 확인 없이 보유 수량 변경** | S-1 |
| 시세 조회 실패 중 조회·거래 | **0원 기준 값 저장** | B-8, D-1 |

## 권장 수정 순서

1. **S-1, B-1, B-3, B-2**: 돈과 코인이 생기는 경로부터 막습니다. 거래 진입점을 `createTrade` 하나로 두고, 서버가 시세·보유·수량을 검사합니다.
2. **B-5, D-4, B-4**: 계정 탈취와 비밀번호 노출을 막습니다.
3. **B-6, B-7, B-8**: 손익·수익률 계산을 바로잡습니다. 이미 쌓인 `PORTFOLIO.buy_price`는 `TRADES` 기준으로 다시 계산해야 할 수 있습니다(D-3 확인 후).
4. **E-1~E-3, F-1~F-6**: 오류를 정확한 상태 코드와 메시지로 전달하고, 화면에서 실패를 실패로 보여 줍니다.
5. **D-1, D-2, S-2~S-4**: 구조 정리.

저장소에 테스트가 없습니다(`src/test` 없음). 1~3단계를 고칠 때 `TradeService.createTrade`의 실패 케이스(미보유 매도, 음수 수량, 잔액 부족, 시세 없음)는 테스트로 먼저 고정해 두기를 권합니다.
