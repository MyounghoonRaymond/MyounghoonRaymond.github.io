
## 1. 회원가입 파라미터 변조 (주민등록번호 유효성 검증 우회)

### 1) 정상 회원가입 요청 패킷 확인

![정상 회원가입 요청 패킷](/assets/img/4일차1.webp)

- Burp Suite `Proxy` → `Intercept`를 통해 회원가입 처리 페이지(`POST /gm/member_join_ok.php`)로 전송되는 HTTP 요청을 가로챕니다.
- 요청 본문(Body)에서 주민등록번호 앞자리(`ssh1=111111`)와 뒷자리(`ssh2=1111011`) 파라미터가 평문으로 전송되는 것을 확인할 수 있습니다.

### 2) 주민등록번호(`ssh1`) 길이·형식 변조

![주민등록번호 파라미터 변조](/assets/img/4일차2.webp)

- **변조 내용:** `ssh1=111111` (6자리) → `ssh1=2222222` (7자리 비정상 값)으로 변조 후 `Forward` 전송합니다.
- **핵심 원리:** 클라이언트(JavaScript)에서만 입력값 길이 및 형식을 검증하고 **서버 측(PHP)에서 재검증을 수행하지 않으면**, 프록시 도구를 통해 비정상적인 개인정보 값이 DB에 그대로 저장되는 **입력값 검증 미흡(Improper Input Validation)** 취약점이 발생합니다.

---

## 2. 1:1 문의게시판 타인 게시글 열람 (IDOR / 불충분한 인가)

### 1) 공격자 게시글(`attacker_title1`) 요청 가로채기

![1:1 문의게시판 목록 및 Intercept](/assets/img/4일차5.webp)

- 비공개 1:1 문의게시판에서 공격자(`Frodo`)가 작성한 게시글(`attacker_title1`)을 클릭하기 전 Burp Suite의 **`Intercept on`**을 활성화합니다.

![1:1 문의게시판 GET 요청 패킷](/assets/img/4일차3.webp)
![1:1 문의게시판 idx 파라미터 확인](/assets/img/4일차4.webp)

- 가로챈 요청을 보면 `GET /gm/ask_view.php?data=idx%3D157%26...` 형태로 URL 인코딩(`%3D`는 `=`, `%26`은 `&`)된 파라미터가 전달되며, 현재 글 번호가 **`idx=157`**임을 알 수 있습니다.

### 2) 게시글 번호(`idx`) 변조 및 타인 글 무단 열람

![idx 파라미터 변조](/assets/img/4일차6.webp)

- **변조 내용:** URL 인코딩된 `idx` 값을 `157` → **`156`**으로 1 감소시켜 `Forward` 전송합니다.

![타인 1:1 문의글 무단 열람 성공](/assets/img/4일차7.webp)

- **결과 및 취약점 원리:** 서버가 해당 게시글(`idx=156`)의 작성자가 현재 로그인된 세션(`PHPSESSID`)의 사용자와 일치하는지 **소유권(인가, Authorization) 검증을 수행하지 않아**, 피해자(`Neo`)가 작성한 비공개 1:1 문의글(`victim Title01` / `Victim content1`)이 그대로 노출됩니다. 이를 **IDOR(Insecure Direct Object Reference, 부적절한 직접 객체 참조)** 취약점이라고 합니다.

---

## 3. 자유게시판 게시글 수정·삭제 시 비밀번호 검증 확인

### 1) 피해자 및 공격자 게시글 작성

![피해자 게시글 작성](/assets/img/4일차8.webp)
![공격자 게시글 작성](/assets/img/4일차10.webp)

- 자유게시판(`게시판6`)에 피해자(`Neo`)의 글(`victim Title01`)과 공격자(`Frodo`)의 글(`attacker_title1`)을 각각 비밀번호를 설정해 등록합니다.

### 2) 수정 요청 비밀번호 검증 패킷 분석

![게시글 수정 비밀번호 검증 패킷](/assets/img/4일차9.webp)

- **요청 (`POST /gm/board_pwd_chek.php?data=idx=161&boardIndex=6&edit=1`):** 피해자 게시글(`idx=161`)을 수정하기 위해 임의의 잘못된 비밀번호(`pwd=5678`)를 입력해 전송합니다.
- **응답 분석:** 서버가 `<script>alert("비밀번호가 올바르지 않습니다.");</script>`를 반환하며 리다이렉트(`board_view.php?data=idx=161&boardIndex=6`)시켜 정상적으로 수정을 차단하는 것을 확인할 수 있습니다.
- *(※ 다음 실습 단계에서는 `board_pwd_chek.php`의 응답 또는 요청 흐름을 우회해 타인 게시글 수정·삭제가 가능한지 검증합니다.)*

## 4. 자유게시판 게시글 무단 수정 (비밀번호 검증 단계 우회)

### 1) 본인 게시글 수정 요청을 통한 흐름 파악

![본인 게시글 비밀번호 확인 요청 및 응답](/assets/img/4일차11.webp)

- 공격자(`Frodo`) 본인의 게시글(`idx=163`)을 수정하기 위해 올바른 비밀번호(`pwd=5678`)를 입력하고 `POST /gm/board_pwd_chek.php?...&edit=1` 요청을 보냅니다.
- **응답 분석:** 서버는 비밀번호 검증에 성공하면 hidden input(`data=idx=163`, `boardIndex=6`)을 담은 `<form name="boardForm" method="post" action="board_edit.php">`를 반환하고, JavaScript `Auto_Submit()`으로 수정 페이지(`board_edit.php`)에 자동 POST 전송합니다.

![board_edit.php 이동 요청 및 응답](/assets/img/4일차12.webp)

- 자동으로 전달된 `POST /gm/board_edit.php` 요청의 본문(`data=idx%3D163&boardIndex=6`)을 통해 수정 폼 HTML이 응답됩니다.

![본인 게시글 수정 완료 응답](/assets/img/4일차13.webp)

- 수정 완료 버튼 클릭 시 `multipart/form-data` 형식으로 `boardIndex`, `data=idx=163`, `name=Frodo`, `title=attacker_title1`, `pwd=5678`, `TextContent`, `HtmlContent`, `content`가 전송되며, `"수정완료 하였습니다."` 알림과 함께 반영됩니다.

### 2) `data` 파라미터 변조를 통한 타인 게시글 무단 수정

![수정 요청 전 본인 파라미터 확인](/assets/img/4일차14.webp)

- 수정 요청 본문에서 본인 글 번호(`data` → `idx=163`), 작성자(`name` → `Frodo`), 제목(`title` → `attacker_title1`)을 확인합니다.

![타인 게시글 idx로 변조](/assets/img/4일차15.webp)

- **변조 내용:**
  - `data`: `idx=163` → **`idx=161`** (피해자 글 번호)
  - `name`: `Frodo` → **`Neo`**
  - `title`: `attacker_title1` → **`victim_title1`**
  - `HtmlContent`: `modify by attacker`로 내용 변조
- **핵심 원리:** 비밀번호 확인(`board_pwd_chek.php`)과 실제 수정 처리(`board_edit.php` → 수정 완료)가 분리되어 있을 때, 최종 수정 처리 단계에서 **게시글 소유권 및 비밀번호 재검증을 수행하지 않아** 공격자 본인의 비밀번호로 타인의 글을 무단 수정할 수 있습니다.

---

## 5. 자유게시판 게시글 삭제 비밀번호 검증 확인

![게시글 삭제 비밀번호 검증 패킷](/assets/img/4일차16.webp)

- 피해자 게시글(`idx=164`)의 삭제(`del=1`)를 시도하며 `POST /gm/board_pwd_chek.php?data=idx=164&...&boardIndex=6&del=1` 요청에 잘못된 비밀번호(`pwd=5678`)를 전송합니다.
- 서버가 URL의 `idx=164`에 해당하는 글의 비밀번호와 요청 본문의 `pwd=5678`을 비교한 뒤, 일치하지 않으므로 `alert("비밀번호가 올바르지 않습니다.");`를 반환하며 삭제를 차단합니다.

---

## 6. 1:1 문의게시판 타인 게시글 수정 (IDOR)

![1:1 문의게시판 본인 글 수정 페이지 요청](/assets/img/4일차17.webp)

- 본인 문의글(`idx=165`)의 수정 버튼을 클릭할 때 발생하는 `GET /gm/ask_edit.php?data=idx=165&...` 요청을 Burp Suite로 가로챕니다.

![1:1 문의게시판 수정 idx 변조](/assets/img/4일차18.webp)

- **변조 내용:** `data=idx=165` → **`data=idx=164`** (피해자 문의글 번호)로 변경 후 `Forward` 전송합니다.
- **핵심 원리:** 수정 폼 진입 시점(`ask_edit.php`)에 현재 로그인된 세션(`PHPSESSID`) 사용자가 해당 글(`idx=164`)의 작성자인지 서버 측 **인가(Authorization) 검증이 누락**되어 타인의 비공개 문의글 수정 화면에 접근할 수 있습니다.

---

## 7. 자유게시판 잠금 글 비밀번호 및 추가 요청 분석

![자유게시판 잠금 글 열람 요청 패킷](/assets/img/4일차19.webp)

- 비밀글(`board_lock.php` 경유)을 열람할 때 `POST /gm/board_view.php` 요청 본문으로 `data=idx%3D166%26...`, `boardIndex=6`, `lock_pwd=1` 파라미터가 전송되는 것을 확인할 수 있습니다.

![1:1 문의게시판 조회 요청 패킷](/assets/img/4일차20.webp)

- 비교용으로 1:1 문의게시판 조회 요청(`GET /gm/ask_view.php?data=idx%3D165%26...`)이 URL 인코딩된 `data` 파라미터와 `PHPSESSID` 쿠키를 포함해 전송되는 구조입니다.



## 8. 1:1 문의게시판 타인 게시글 추가 열람 (IDOR)

![1:1 문의게시판 idx=166 변조 요청](/assets/img/4일차21.webp)

- `GET /gm/ask_view.php?data=idx%3D166%26...` 요청에서 URL 인코딩된 게시글 번호 `idx` 값을 `165` → **`166`**으로 변조해 전송합니다.
- 서버 측 소유권(인가) 검증이 없어 다른 사용자의 비공개 1:1 문의글 내용을 열람할 수 있습니다.

---

## 9. 자유게시판 타인 게시글 수정 (비밀번호 검증 단계 분리 우회)

### 1) 본인 게시글(`idx=163`) 비밀번호 확인 통과

![본인 게시글 비밀번호 확인 요청](/assets/img/4일차22.webp)

- 공격자 본인의 게시글(`idx=163`) 수정(`edit=1`)을 요청하며 `POST /gm/board_pwd_chek.php`에 올바른 비밀번호(`pwd=5678`)를 입력해 `Forward` 전송합니다.

### 2) `board_edit.php` 이동 시 타인 게시글(`idx=166`)로 변조

![board_edit.php idx=166 변조 요청](/assets/img/4일차23.webp)

- 비밀번호 확인이 통과된 뒤 자동으로 넘어가는 `POST /gm/board_edit.php` 요청을 가로채, 본문(Body)의 `data` 파라미터를 `idx%3D163` → **`idx%3D166`**으로 변조합니다.
- **핵심 원리:** 비밀번호 확인(`board_pwd_chek.php`)과 수정 화면 호출(`board_edit.php`) 사이에 세션 기반의 검증 상태 유지나 소유권 재검증이 없어, 타인의 게시글 수정 페이지로 진입해 내용을 변조할 수 있습니다.

---

## 10. 상품 결제 금액 및 마일리지(포인트) 변조 (비즈니스 로직 취약점)

### 1) 정상 결제 요청 패킷 구조 확인

![정상 결제 요청 패킷](/assets/img/4일차24.webp)

- 상품 결제 시 `POST /gm/card_update.php`로 다음과 같은 핵심 결제 파라미터가 전송됩니다.
  - **`useP`:** 사용할 마일리지(포인트) 금액 *(비어 있음)*
  - **`tradecode`:** 주문 고유 번호 (`KXY56325128`)
  - **`payM`:** 최종 결제 금액 (`13000`)
  - **`transM`:** 배송비 (`3000`)
  - **`totalM`:** 상품 원가 (`10000`)
  - **`payMethod`:** 결제 수단 (`bank`)

### 2) 정상 마일리지(`useP=5000`) 사용 요청

![정상 마일리지 5000 사용 요청](/assets/img/4일차25.webp)

- 보유한 마일리지 `5,000` 포인트를 정상적으로 사용하면 `useP=5000`, `payM=8000`(상품 `10000` + 배송비 `3000` - 포인트 `5000`)으로 계산되어 요청됩니다.

### 3) 음수 마일리지(`useP=-10000000`) 변조를 통한 적립금 증액

![음수 마일리지 변조 요청](/assets/img/4일차26.webp)

- **변조 내용:** 요청 본문의 포인트 사용 파라미터를 `useP=5000` → **`useP=-10000000`**(음수)으로 변조해 `Forward` 전송합니다.
- **핵심 원리 (비즈니스 로직 취약점):** 서버가 `useP` 값에 대해 **양수(`> 0`) 여부 및 보유 잔액 한도 검증**을 수행하지 않을 경우, `보유 마일리지 - (-10,000,000)` 연산이 수행되면서 오히려 **보유 적립금이 비정상적으로 증가**하게 됩니다.
- **대응 방안:**
  - 결제 금액(`payM`), 배송비(`transM`), 포인트 차감액(`useP`)은 클라이언트에서 넘어온 값을 신뢰하지 말고 **서버 측 DB의 실제 상품 가격과 보유 잔액을 기준으로 재계산**해야 합니다.
  - `useP` 파라미터가 반드시 `0` 이상의 정수이며 사용자의 현재 보유 마일리지 이하인지 서버에서 엄격하게 검증해야 합니다.
