### 데이터베이스 er
![스크린샷 2019-11-27 오후 2 21 58](https://user-images.githubusercontent.com/24247768/69695946-73a4e200-1121-11ea-9269-fdb48a54451d.png)

---

### 메신저 (firebase)
- rooms
   - 방번호
      - 유저번호:true
      - 유저번호:true
      - recent
         - text - 메시지   
- messages
   - 방번호
      - 메시지 id
         - text
         - time
         - userid

---

### 신고 (firebase)
- report
   - user
      - targetid//유저번호
      - text
      - time
   - product
      - targetid//물품번호
      - text
      - time