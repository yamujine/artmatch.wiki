## 참고
* constants.php 참고
* 서버 상수값 https://github.com/yamujine/artmatch/wiki/%EC%84%9C%EB%B2%84-%EC%83%81%EC%88%98%EA%B0%92

## exhibitions
| Field | Type | 설명 |
|---|---|---|
|id|int(11)|전시회 id|
|place_id|int(11)|장소 id|
|start_date|datetime|시작일|
|end_date|datetime|종료일|
|title|varchar(70)|전시회 이름|
|artwork_count|smallint(5) unsigned||
|is_free|tinyint(1)||
|is_applicable|tinyint(4)||

## apply
| Field | Type | 설명 |
|---|---|---|
|id|int(10)|id|
|exhibition_id|int(10)|전시회 id|
|artwork_id|int(10)|작품 id|
|status|tinyint(4)|상태 (0:IN_REVIEW, 1: REJECTED, 2:ACCEPTED)|
|reason|varchar(45)|지원사유|
|registered_at|datetime|등록일시|