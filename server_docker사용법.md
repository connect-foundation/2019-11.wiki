## server사용법
Docker 사용법
- 설정
   - server폴더의 .env.example을 참고해 .env를 만들고 시작
- 실행
   ```
   cd server
   npm run build//server파일들을 빌드
   docker-compose up -d//docker를 올리는 과정
   ```
- mysql 도커로 들어가는법
   ```
   docker ps//도커 확인
   ```
- 확인 후 mysql의 docker id를 확인
   ```
   docker exec -it <dockerid> /bin/bash
   ```
   - <dockerid>를 위에서 확인한 id로 붙여넣기 꺽새는 뺀다.
   - docker를 실행하는데 /bin/bash로 연다는 뜻

- server파일을 수정후 적용할때는
   ```
   npm run build
   ```
   - 위의 명령어를 를 다시 실행해주기만하면 된다.

- 도커 종료
   ```
   docker-compose down
   ```