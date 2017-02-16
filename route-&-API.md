## route
* 메인 (작품/장소 탭으로 구분되는 목록 나오는 부분) -> /
* 로그인 -> /login
* 회원가입 -> /signup
* 작품 상세 -> /artworks/<artwork_id>
* 장소 상세 -> /places/<place_id>
* 내 프로필 페이지 -> /users/me
* 회원 프로필 페이지 -> /users/<user_id>

## API
### login

### users

### pick
* api/pick
method: POST
session: user_id
form: type, type_id

### comments
* api/comments
method: POST
form: 

* api/comments/delete
method: POST
form: 

* api/comments/insert
method: POST
form: 

* api/comments/update
method: POST
form: 


## 참고
서버 - 기획 초안에 따른 route 설정
https://github.com/yamujine/artmatch/issues/16

