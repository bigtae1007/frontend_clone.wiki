## 와디즈 클론 코딩 프로젝트 FE 컨벤션
### git commit
* 의미 없는 주석 & console.log 삭제 후 커밋
* 지정된 커밋 메세지 사용, 추가 내용 밑줄에 기록
* 수정 . message : 의미 없는 실수 수정

* fix . message : 예상치 못한 에러 수정

* add . message : CSS 컴포넌트 추가

* update . message : 전반적인 build up

* delete . message : 파일 삭제

* move . message : 경로 이동

### 충돌 해결 
* 남의 파일 건들지 않기 
* 어쩔수 없이 겹치는 상황에서는 늦은 사람이 충돌 해결 후 push

### Redux
* 미들웨어 함수명 시작은 __

* 비동기 통신 axios

* 함수 순서 READ, CREATE , UPDATE, DELETE순으로 작성
* 액션 type : "모듈명/CRUD_세부정보"

### Components
* import 순서 : 패키지 > CSS > 컴포넌트 > 모듈
* dispatch > navigate > useSelector > useState > useRef > 최 상단에 작성
* stlyed-components는 최 하단에 작성

### CSS
* 작성 순서 position , display, margin, padding, width, height, ....나머진 자유

