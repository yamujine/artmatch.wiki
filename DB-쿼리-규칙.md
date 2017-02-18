## 조인시 적당히 select하고 alias 지정해서 사용한다?

## is_exist 체크시
```php
->get()->result(); 또는 ->get()->row();
return !empty($count);
```

## 카운트
```php
->count_all_results() (QB 우선 사용)
->num_rows()
1개 임을 보장 -> from/where -> count_all_results() === 1
```

## 리턴값
row() -> Object or NULL
result() -> array(Object) or empty array []

## 업데이트 리턴
affected_rows() 값을 === / > 0 인 경우 true / false 리턴

## 인서트
if($this->db->insert('event'))시 ->insert_id() 리턴 / 실패시 false


