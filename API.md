### 템플릿
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|밥|GET|/api/test|:id/:pw|{"id":id;"pw":pw}|{header: header}|

### 거래내역API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|구매내역|POST|/api/log/filter|-|`"userid":2`,//유저 아이디<br> `"dayago":365`,//거래한 날짜 기준<br> `"isSale":false`,//판매내역 여부<br> `"isBuy":true`,//구매내역 여부<br> `"page":1`,//페이지<br> `"limit":10`//페이지당 출력할 내용|-|
|판매내역|POST|/api/log/filter|-|`"userid":2`,//유저 아이디<br> `"dayago":365`,//거래한 날짜 기준<br> `"isSale":true`,//판매내역 여부<br> `"isBuy":false`,//구매내역 여부<br> `"page":1`,//페이지<br> `"limit":10`//페이지당 출력할 내용|-|
|모든내역|POST|/api/log/filter|-|`"userid":2`,//유저 아이디<br> `"dayago":365`,//거래한 날짜 기준<br> `"isSale":true`,//판매내역 여부<br> `"isBuy":true`,//구매내역 여부<br> `"page":1`,//페이지<br> `"limit":10`//페이지당 출력할 내용|-|

### 사용자 관련 API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|접속 사용자 조회|GET|/api/users|-|-|`access-token: ""` //유저의 access token,<br> `refresh-token: ""` // 유저의 refresh token|
|회원 등록/수정|POST|/api/users|-|`"uid":1` //유저 아이디. 등록일 경우 제외,<br> `"id":"hong"`//아이디,<br> `"password":"password"` //비밀번호,<br> `"name":"hong"` //이름,<br> `"email":"aa@aa.com"` //이메일,<br> `"signUp":true` //등록/수정 구분|-|
|회원 정보 조회|GET|api/users|`:id` // 유저 로그인 아이디|-|-|

### 로그인 API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|로컬 로그인|POST|/api/sign/login|-|`"username":"ex"`//아이디<br>`"password":"pwd"`//비밀번호|-|

### 입찰 API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|입찰|POST|/api/bids|-|`"bidPrice":"3333"`//가격<br>`"bidDate":"2019-11-12 11:11:11"`//날짜<br>`"userId":"1"`//유저번호<br>`"productId":"1"`//물품번호<br>|-|

### 구매 API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|구매|PATCH|/api/products|`:id`//물품번호|`"soldPrice":"3333"`//가격<br>`"soldDate":"2019-11-12 11:11:11"`//날짜<br>`"buyerId":"1"`//구매한 유저번호|-|

### 물품 등록 API
### 물품 조회 API
|설명|메소드|경로|파라매터|바디|헤더|
|---|---|---|---|---|---|
|카테고리별 조회|GET|/api/items/category|`:code`//카테고리코드|-|-|
|인기물품 5개 조회|GET|/api/items/hot|-|-|-|
|마감임박물품 5개 조회|GET|/api/items/deadline|-|-|-|
|연관상품 5개 조회|GET|/api/items/related|`:code/:id`//카테고리코드 / 현재보고있는 물품 번호|-|-|

