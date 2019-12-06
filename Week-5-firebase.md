### 1대1 메신저 만들기

## 시작하기
### 프로젝트 생성하기
- firebase 사이트로 가서 회원가입 후, 웹 프로젝트 생성한다.
- 프로젝트로 들어가서 'project overview'의 proejct settings로 이동한다.
- ![설정위치](https://user-images.githubusercontent.com/24247768/70296273-5365d900-182d-11ea-84ae-0a1b58c0af0a.png)
- 일반의 내앱의 firebase SDK snippet탭의 CDN을 선택하여 스크립트를 복사한다
- ![키](https://user-images.githubusercontent.com/24247768/70296393-dbe47980-182d-11ea-8527-c9a8fcfad6c4.png)
---
### 프로젝트에 적용하기
- 위에서 가져온 키를 아래와 같이 하나의 파일에서 관리하도록 한다.
```js
//firebase.js
import * as firebase from "firebase"
import "firebase/database"//자신이 쓰려는 firebase기능을 추가한다.
let firebaseConfig ={
    apiKey: 
    authDomain: ,
    databaseURL: ,
    projectId: ,
    storageBucket: ,
    messagingSenderId: ,
    appId: ,
    measurementId: 
}

function Firebase() {
  if (!firebase.apps.length) {//로딩 여부
    firebase.initializeApp(firebaseConfig) //설정 초기화
  }
  firebase.analytics()
  this.database = firebase.database()
}

export default new Firebase()


```
---
### firebase 데이터베이스 설정하기
- 이제 firebase를 적용할 프로젝트의 루트폴더에서 콘솔로 입력하여 firebase설정을 구성한다.
1. 로그인
- `firebase login`으로 로그인을 한다.
1. firebase 기능을 선택하여 설치
- `firebase init`
- ![firebase init](https://user-images.githubusercontent.com/24247768/70296744-c91e7480-182e-11ea-97d6-e54edc5c25ed.png)
- database를 스페이스바로 선택하고 enter로 다음으로 넘어간다.
- 'Please select an option'
   - `Use an existing project`을 선택
- `Select a default Firebase project for this directory:`
   - 사이트에서 생성한 프로젝트를 선택
- `What file should be used for Database Rules? `
   - 자동으로 (database.rules.json)입력된것을 enter하여 넘겨준다.
- ![선택 예](https://user-images.githubusercontent.com/24247768/70296989-afc9f800-182f-11ea-92f9-ef58af7a7e21.png)

  ```js
  //해당 폴더 루트로 이동
  firebase login//로그인
  firebase init//프로젝트에 필요한 firebase를 설치
  //database 를 스페이스바로 선택
  //사이트에서 생성한 프로젝트를 선택
  //나머지는 기본으로 설정한다.(Use an existing project, database.rules.json)
  ```

- database.rules.json설정
  `{ "rules": { ".read": true, ".write": true } }`
- 읽기, 쓰기를 true로 하여 읽고 쓰기가 가능하도록 한다.

---

## 읽기

## 쓰기

## 정렬

## 탐색

---

- 참고

* https://steemit.com/react-native/@rkzhap123/react-native-1
* https://www.youtube.com/watch?v=K_wZCW6wXIo
* https://firebase.google.com/docs/web/setup?authuser=0
* https://firebase.google.com/docs/database/web/start?authuser=0
* https://firebase.google.com/docs/database/web/read-and-write?authuser=0
