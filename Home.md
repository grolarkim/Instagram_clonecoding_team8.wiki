내일배움캠프 8팀 경수없는 경수팀의 인스타 클론코딩 위키입니다

[프로젝트 시연영상](https://youtu.be/62VFKvnboZ8)

#### 8조 경수없는 경수팀

김명준(조장) : 기본페이지, EC2

이가을 : 로그인,회원가입 페이지 

이상호 : 프로필페이지

-----------

#### [프로젝트 계획](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B3%84%ED%9A%8D)

### 프론트엔드

 - [기본 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%EA%B8%B0%EB%B3%B8%ED%8E%98%EC%9D%B4%EC%A7%80)
 - [게시물 생성 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%83%9D%EC%84%B1-%EC%B0%BD)
 - [게시물 업데이트 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EC%B0%BD)
 - [프로필 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%ED%94%84%EB%A1%9C%ED%95%84-%ED%8E%98%EC%9D%B4%EC%A7%80)
 - [로그인 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B0%BD)
 - [회원가입 페이지](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EC%B0%BD)

### [백엔드](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%EB%B0%B1%EC%97%94%EB%93%9C)

### [회고](https://github.com/grolarkim/Instagram_clonecoding_team8/wiki/%ED%9A%8C%EA%B3%A0)

-------------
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
