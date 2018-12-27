
### 1) 카카오 access_token 받기

1. 다음 URI로 요청해서 코드를 받아야 합니다.

   `https://kauth.kakao.com/oauth/authorize?client_id={app_key}&redirect_uri={uri}&response_type=code`

2. 응답으로 /kakaologin?code={code} 이렇게 오는데, 여기서 코드를 얻고...
3. 코드 값을 받아오면, /oauth/token으로 POST 요청을 보냅니다.

   **Request**

      ```
      curl -v -X POST https://kauth.kakao.com/oauth/token \
       -d 'grant_type=authorization_code' \
       -d 'client_id={app_key}' \
       -d 'redirect_uri={redirect_uri}' \
       -d 'code={authorize_code}'
      ```

   **Response**

      ```
      {
         "access_token":"토큰 값",`
         "token_type":"bearer",
         "refresh_token":"토큰 값",
         "expires_in":21599,
         "scope":"profile",
         "refresh_token_expires_in":2591999
      }
      ```
   

### 2) /signin에 요청하기

4. 위에서 응답으로 받아온 JSON 자체를 body로 해서, /signin/ 으로 POST 요청을 보냅니다.

   **Response**

   `{"token":"토큰 값"}`
   

### 3) API에서 사용하기

5. 위에서 받아온 토큰 값을, API 요청할 때에 헤더로 포함해서 전달합니다.

   `"Authorization" : "Bearer {token}"`

   **value로 들어가는 토큰 값 앞에 Bearer가 꼭 붙어야 합니다**
