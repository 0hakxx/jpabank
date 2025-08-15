---



\## ✅ 미니 뱅킹 시스템 – 요구사항 정리 (입력 UI 포함)

\## 체크박스, 라디오 버튼 등은 모두 타임리프로 구현



---



\### 1. 사용자 관리



\* \*\*회원가입 / 로그인\*\*



  \* 이메일, 비밀번호, 이름, 전화번호 입력

  \* 로그인 시 JWT 토큰 발급

\* \*\*체크사항\*\*



  \* ✅ 서비스 이용 약관 동의 체크박스

  \* ✅ 마케팅 정보 수신 동의 체크박스 (선택)



---



\### 2. 계좌 관리



\* \*\*계좌 개설 / 삭제\*\*



  \* 은행명, 계좌 별칭 입력

  \* \*\*셀렉트 박스\*\*로 입출금/적금 구분

  \* ✅ 체크박스로 \*\*"주계좌로 설정"\*\* 여부 선택



\* \*\*계좌 등록 지역 (예: 은행 지역)\*\*



  \* 서울, 부산, 제주

  \* ✅ \*\*체크박스로 다중 선택 가능\*\*



---



\### 3. 계좌 목록 및 잔액 조회



\* 로그인한 사용자의 전체 계좌 리스트

\* 각각의 계좌에 잔액 표시



---



\### 4. 입금 / 출금 / 이체



\* \*\*입출금\*\*



  \* 계좌 선택 (셀렉트 박스)

  \* 금액 입력



\* \*\*이체\*\*



  \* 출금 계좌 선택 (셀렉트 박스)

  \* 입금 계좌 번호 입력

  \* 이체 금액 입력

  \* \*\*상품 종류(이체 사유)\*\*:



    \* 도서, 식품, 기타

    \* ✅ \*\*라디오 버튼\*\*으로 하나만 선택



---



\### 5. 거래 내역 조회



\* 계좌별 거래내역 리스트

\* 날짜 필터, 입출금 필터

\* \*\*거래 유형\*\* 필터:



  \* 입금, 출금, 이체

  \* ✅ \*\*체크박스\*\*로 다중 선택 가능



---



\### 6. 이체 한도 체크 / 인증



\* 1일 최대 이체 한도 금액 설정

\* \*\*이체 시 인증 방식 선택\*\*:



  \* SMS 인증

  \* 간편 비밀번호

  \* 생체인증 (페이크로 구현 가능)

  \* ✅ \*\*라디오 버튼\*\*으로 하나 선택



---



\### 7. 배송 방식 (추가 요구사항 기반 UI 적용 예시)



※ 이건 실제 은행 시스템에는 직접 연결되진 않지만, UI 테스트용으로 상품 구매나 배송 등 확장기능 구현 시 유용함.



\* \*\*배송 방식 선택 (UI 테스트용)\*\*:



  \* 빠른 배송 / 일반 배송 / 느린 배송

  \* ✅ \*\*셀렉트 박스로 하나만 선택 가능\*\*



---



\## 📌 UI 요소 정리표



| 항목       | 사용 UI  | 선택 방식 |

| -------- | ------ | ----- |

| 약관 동의    | 체크박스   | 다중 가능 |

| 계좌 지역    | 체크박스   | 다중 가능 |

| 이체 사유    | 라디오 버튼 | 단일 선택 |

| 거래 유형 필터 | 체크박스   | 다중 선택 |

| 배송 방식    | 셀렉트 박스 | 단일 선택 |

| 인증 방식    | 라디오 버튼 | 단일 선택 |



---







---



ERD

\[User]

\- id (PK)

\- email (UNIQUE)

\- password

\- name

\- phone

\- created\_at



\[Account]

\- id (PK)

\- user\_id (FK → User.id)

\- account\_number (UNIQUE)

\- account\_type (입출금, 적금 등)

\- alias\_name

\- balance

\- region (서울, 부산 등)

\- is\_main (boolean)

\- created\_at



\[Transaction]

\- id (PK)

\- account\_id (FK → Account.id)

\- type (입금, 출금, 이체)

\- amount

\- content (이체 사유 or 설명)

\- target\_account\_number (nullable) ← 이체 시 사용

\- created\_at



User - Account : 1:N 관계



Account - Transaction : 1:N 관계



\*\*거래(Transaction)\*\*에는 입출금뿐 아니라 이체까지 기록

(이체는 송금 계좌 기준으로 기록 + target\_account\_number로 상대 계좌 기록)





REST API 설계

POST	/api/users/register	회원가입

POST	/api/users/login	로그인 (JWT 발급)

GET	/api/users/me	내 정보 조회 (JWT 필요)

POST	/api/accounts	계좌 개설

GET	/api/accounts	내 계좌 전체 조회

GET	 /api/accounts/{id}	특정 계좌 상세 조회

DELETE/api/accounts/{id}	계좌 삭제

POST	/api/accounts/{id}/deposit	입금

POST	/api/accounts/{id}/withdraw	출금

POST	/api/accounts/{id}/transfer	이체

GET	/api/accounts/{id}/transactions	거래내역 조회 (필터: 날짜, 유형 등)

GET	/api/transfer/check-limit	이체 한도 체크 (ex. 1일 500만원)

POST	/api/transfer/verify	인증 방식 선택 및 인증 처리 (SMS, 간편 비밀번호 등)



Stack

백엔드 : Java + Spring Boot + JPA (Hibernate)

인증 : JWT(나는 스프링 시큐리티 없이 jjwt 라이브러리를 사용하여 완전 커스터마이징 으로 사용하고 싶음)

DB : MySQL (or H2 for 테스트)

프론트 : Thymeleaf

테스트 : JUnit

빌드 : Gradle





<보안>

✅ 추가 아이디어 : CSRF 방어 구현

✅ 추가 아이디어 : Twilio API를 사용하여 실제 SMS 인증

✅ 예외 발생 시 SLACK 에 알림가면 좋을 것 같음

!!!

REST API 설계할 때 너무 복잡하거나 헷걸리깐

김영한님은 index.html에 모든 HTTP 링크를 한 번에 다 때려 박고 미로처럼 찾는 식으로 사용함



<!DOCTYPE html>

<html lang="ko">

<head>

    <meta charset="UTF-8">

    <title>REST API Guide</title>

    <style>

        body {

            font-family: 'Segoe UI', sans-serif;

            line-height: 1.6;

            background-color: #f9f9f9;

            padding: 30px;

        }



        h1 {

            text-align: center;

            margin-bottom: 40px;

        }



        section {

            background: #fff;

            border: 1px solid #ddd;

            border-radius: 8px;

            padding: 20px;

            margin-bottom: 30px;

        }



        h2 {

            margin-top: 0;

            color: #2c3e50;

        }



        .endpoint {

            margin: 10px 0;

            padding: 10px;

            border-left: 4px solid #3498db;

            background: #f0f8ff;

        }



        .method {

            font-weight: bold;

            color: #2980b9;

        }



        .url {

            font-family: monospace;

            color: #2c3e50;

        }



        .desc {

            color: #555;

        }

    </style>

</head>

<body>



    <h1>REST API 구조 지도</h1>



    <section>

        <h2>🧍 사용자(User)</h2>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/users/register</span><br>

            <span class="desc">회원가입</span>

        </div>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/users/login</span><br>

            <span class="desc">로그인 (JWT 발급)</span>

        </div>

        <div class="endpoint">

            <span class="method">GET</span> <span class="url">/api/users/me</span><br>

            <span class="desc">내 정보 조회 (JWT 필요)</span>

        </div>

    </section>



    <section>

        <h2>💳 계좌(Account)</h2>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/accounts</span><br>

            <span class="desc">계좌 개설</span>

        </div>

        <div class="endpoint">

            <span class="method">GET</span> <span class="url">/api/accounts</span><br>

            <span class="desc">내 계좌 전체 조회</span>

        </div>

        <div class="endpoint">

            <span class="method">GET</span> <span class="url">/api/accounts/{id}</span><br>

            <span class="desc">특정 계좌 상세 조회</span>

        </div>

        <div class="endpoint">

            <span class="method">DELETE</span> <span class="url">/api/accounts/{id}</span><br>

            <span class="desc">계좌 삭제</span>

        </div>

    </section>



    <section>

        <h2>💰 입금 / 출금 / 이체</h2>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/accounts/{id}/deposit</span><br>

            <span class="desc">입금</span>

        </div>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/accounts/{id}/withdraw</span><br>

            <span class="desc">출금</span>

        </div>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/accounts/{id}/transfer</span><br>

            <span class="desc">이체</span>

        </div>

    </section>



    <section>

        <h2>📜 거래내역 \& 한도</h2>

        <div class="endpoint">

            <span class="method">GET</span> <span class="url">/api/accounts/{id}/transactions</span><br>

            <span class="desc">거래내역 조회 (필터: 날짜, 유형 등)</span>

        </div>

        <div class="endpoint">

            <span class="method">GET</span> <span class="url">/api/transfer/check-limit</span><br>

            <span class="desc">이체 한도 체크 (예: 1일 500만원)</span>

        </div>

        <div class="endpoint">

            <span class="method">POST</span> <span class="url">/api/transfer/verify</span><br>

            <span class="desc">인증 방식 선택 및 처리 (SMS, 간편 비밀번호 등)</span>

        </div>



    </section>



</body>

</html>

