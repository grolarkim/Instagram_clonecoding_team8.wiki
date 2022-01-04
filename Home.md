내일배움캠프 8팀 경수없는 경수팀의 인스타 클론코딩 위키입니다

## 기능 소개

#### 프론트와 서버가 동시에 사용되는 기능
| NO. |            기능           | 요청방식 |         url         |                  request (프론트에서 ajax 사용시 data에 넣을 것)                 |                                      response (백엔드에서 jsonify 사용시 넣을것)                                      |                      비고                      |
|:---:|:-------------------------:|:--------:|:-------------------:|:--------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------:|
| 1   | 메인화면                  | GET      | /                   |                                                                                  |                                                                                                                       | (index.html불러옴)                             |
| 1-1 | 메인화면 데이터보내기     | GET      | /api/timeline       | cookie                                                                           | {'user_infos': user_infos, 'post_list' : post_list_r }                                                                | 포스트DB에서 ID가 같은 작성글 검색             |
| 1-2 | 회원 추천 리스트          | GET      | /api/recommend      | cookie                                                                           | {'list': users_list}                                                                                                  | 유저DB에서 ID가 다른 유저 검색                 |
| 1-3 | 포스트 삭제               | POST     | /api/post_delete    | {time_give : time}                                                               | {'msg': '게시물 삭제 완료!'}                                                                                          | 포스트DB에서 포스트시간이 같은 작성글 삭제     |
| 2   | 게시글 올리기 페이지      | GET      | /posting            | cookie                                                                           |                                                                                                                       | (posting.html불러옴)                           |
| 2-1 | 게시글 올리기             | POST     | /api/posting        | {id_give : id, url_give : url, desc_give : desc, time_give : time}               | {'msg': '게시물 생성 완료!'}                                                                                          | 포스트DB에 저장                                |
| 3   | 포스트 업데이트 창        | GET      | /post_update        | cookie                                                                           |                                                                                                                       | (post_update.html 불러옴)                      |
| 3-1 | 포스트 업데이트           | POST     | /api/post_update    | {url_give : url, desc_give : desc, time_give : time}                             | {'msg': '게시물 업데이트 완료!'}                                                                                      | 포스트DB에서 포스트시간이 같은 작성글 업데이트 |
| 4   | 마이 페이지               | GET      | /profile            | cookie                                                                           |                                                                                                                       | (profile.html불러옴)                           |
| 4-1 | 마이 페이지 데이터 보내기 | GET      | /api/my_post        | cookie                                                                           | {'user_infos': user_infos, 'post_list' : post_list_r }                                                                | 포스트DB에서 ID가 같은 작성글 검색             |
| 4-2 | 프로필 업데이트           | POST     | /api/profile_update | {name_give : rename, desc_give: redesc, url_give : reurl}                        | {'msg': '프로필 변경 완료!'}                                                                                          | 유저DB에서 ID가 같은 유저 업데이트             |
| 5   | 로그인 페이지             | GET      | /login              |                                                                                  |                                                                                                                       | (login.html불러옴)                             |
| 5-1 | 로그인                    | POST     | /api/login          | {id_give : id ,pw_give : pw}                                                     | 성공시 {'result': 'success', 'token': token} 실패시 {'result': 'fail', 'msg': '아이디/비밀번호가 일치하지 않습니다.'} | 유저DB에 있는지 검색 후 있으면 로그인          |
| 6   | 회원가입 창               | GET      | /register           |                                                                                  |                                                                                                                       | (register.html불러옴)                          |
| 6-1 | 계정생성                  | POST     | /api/register       | {id_give : id, pw_give : pw, url_give : url, name_give : name, desc_give : desc} | {'msg': '가입완료'}                                                                                                   | 유저DB에 저장                                  |

#### 자바스크립트만 사용한 기능
| NO. | 기능                | 설명                                                  |
|-----|---------------------|-------------------------------------------------------|
| 1   | 로그아웃            | 로그인 정보가 담긴 쿠키를 제거하여 로그아웃           |
| 2   | 엔터키 로그인       | 로그인 정보 입력 중 엔터키를 치면 로그인              |
| 3   | 프로필 수정 창      | jquery를 통해 프로필 수정 창 열고 닫기                |
| 4   | 포스트 삭제 수정 창 | jquery를 통해 모달 창 열고 닫기, html에 overflow 제어 |
