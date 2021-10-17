<h2>Entity</h2>

<h4>[Store]</h4>

- 카페 아이디
- 유저 아이디
- 카페 이름
- 사업자등록번호
- 전화번호
- 카페 주소 코드
- 카페 상세 주소
- 영업 시간
- 카페 소개
- sns 주소
- 카페 등록일
- 최종 수정일
- 와이파이 유무
- 예약가능 여부
- 주차공간 여부
- 노키즈존 여부
- 애견동반 여부
- 카페 상태(오픈, 마감)
- User 외래키
- HashTagMapping 외래키

<h4>[Menu]</h4>

- 이름
- 가격
- 메뉴 그룹(디저트, 음료)
- 사진
- 메뉴 소개
- 메뉴 등록일
- 메뉴 수정일
- 옵션 리스트
- 메뉴 상태(판매중, 숨김, 매진)
- Cafe 외래 키

<h4>[Option]</h4>

- 이름
- 가격
- 옵션 상태(판매중, 숨김, 매진)
- Menu 외래 키

<h4>[Order]</h4>

- 개수
- 주문일자
- 추가 요청 사항
- 주문 상태
- Menu 외래키
- Store 외래키
- Payment 외래키

<h4>[Payment]</h4>

- 지급수단(Card, Cash)

<h4>[User]</h4>

- 아이디
- 비밀번호
- 휴대전화번호
- 이메일
- 주소
- 사용자 유형

<h4>[Heart]</h4>

- User 외래키
- Store 외래키

<h4>[Review]</h4>

- 아이디
- Content
- 작성일자
- 사진
- 별점
- User 외래키
- Store 외래키

<h4>[HashTagStoreMapping]</h4>

- Store 외래키
- HashTag 외래키

<h4>[HashTag]</h4>

- 아이디
- HashTag
- Review 외래키
