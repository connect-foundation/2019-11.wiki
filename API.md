### 템플릿
|설명|메소드|경로|파라매터|바디|
|---|---|---|---|---|
|밥|GET|/api/test|:id/:pw|{"id":id;"pw":pw}|

### 거래내역
|설명|메소드|경로|파라매터|바디|
|---|---|---|---|---|
|구매내역|POST|/api/log/filter|:userid|{"userid":2,//유저 아이디 "dayago":365,//거래한 날짜 기준 "isSale":false,//판매내역 여부 "isBuy":true,//구매내역 여부 "page":1,//페이지 "limit":10//페이지당 출력할 내용}|
|판매내역|POST|/api/log/filter|:userid|{"userid":2,//유저 아이디 "dayago":365,//거래한 날짜 기준 "isSale":true,//판매내역 여부 "isBuy":false,//구매내역 여부 "page":1,//페이지 "limit":10//페이지당 출력할 내용}|
