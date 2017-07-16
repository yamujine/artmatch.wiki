## 참고
* constants.php 참고
* 서버 상수값 https://github.com/yamujine/artmatch/wiki/%EC%84%9C%EB%B2%84-%EC%83%81%EC%88%98%EA%B0%92

## apply
| Field | Type | 설명 |
|---|---|---|
|id|int(10)|id|
|exhibition_id|int(10)|전시회 id|
|artwork_id|int(10)|작품 id|
|status|tinyint(4)|상태 (0:IN_REVIEW, 1: REJECTED, 2:ACCEPTED)|
|reason|varchar(45)|지원사유|
|registered_at|datetime|등록일시|