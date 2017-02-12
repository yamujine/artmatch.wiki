## CodeIgniter

https://codeigniter.com/
https://www.codeigniter.com/user_guide/


## ETC
Awesome Codeigniter
https://github.com/codeigniter-id/awesome-codeigniter
https://github.com/ci-blox/awesome-codeigniter

## 로그인 체크
logincheck 라이브러리가 accountlib으로 변경 진행중 (20170213 04:33 기준)

기본적으로 전 시스템에 logincheck 라이브러리가 로드되어있음

$this->logincheck->is_login() 호출은 true/false로 로그인 여부 리턴

세션에서 필요한 값을 가져오는 것은 $this->logincheck->get_user_name() 형태로 사용하는 것을 권장

($this->session->userdata('값') 으로 가져와도 되지만, 관리하는 부분 통합 목적)

## 컨트롤러 상속
기본: CI_Controller (아무것도 없음)

twig사용 및 로그인된 사용자만 사용하는 로직: MY_Controller

application/json 헤더가 기본으로 정해져있는 로직 (로그인체크 안함): API_Controller

## API_Controller 사용 방법
```php
성공 / 실패 내용 작성시 아래 함수 호출 $this->
public function set_success_response($body) { }
public function set_fail_response($error_code, $body) {}

결과는 아래처럼 리턴
return $this->output->set_output(json_encode($this->result));
```

## 기본 로드 라이브러리 (다음의 라이브러리들은 자동으로 로드되어 있으므로 $this->load 할 필요가 없음 - 2017-01-23 01:36 기준)
$autoload['libraries'] = ['database','session','logincheck'];