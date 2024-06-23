<image alt="db digram" src="https://github.com/Yeonba/yeonba-api-server/assets/101340860/d290f4b3-d5c4-4634-8a35-017ac5489d23">

## DB 컨벤션
- 테이블 이름 복수형
- 테이블/칼럼 이름 소문자, 나머지 대문자 작성
- 이미지 데이터를 지칭하는 용어는 `photo`로 통일

## 시간 공통 칼럼 네이밍
- created_at
- updated_at
- deleted_at

## 시간 데이터 처리
- DB에 있는 모든 시간 데이터는 UTC
- WAS에서 응답할 때 KST로 변환하여 제공
