## giip API

giip는 API를 활용하여 시스템의 각종 정보를 취득하거나 시스템에 명령을 보낼 수 있습니다. 
API를 사용하기 위해서는 Logical Server를 Service Group에 추가를 해야하고, Service Group에 Secret Key를 만들어야 합니다. 

* [[매뉴얼 - Logical Server에 Service Group 추가]]
* [[매뉴얼 - Secret Key 추가]]

## giipAPI V2

[20250311] 새로운 API시스템을 오픈했습니다. 현재는 slack에 최적화 되어 있기 때문에 slack에서 사용해보시거나, slack용 api에 맞추어 Postman같은 곳에서 던지면 동일한 효과를 볼 수 있습니다. 

### Slack App에서 활용하기

Slack App을 추가해서 채팅으로 giip를 사용할 수 있습니다. 

Slack App에 추가할 내용

![スクリーンショット 2025-03-12 201859](https://github.com/user-attachments/assets/0872d7b0-fbf2-4ad3-a4a3-03205fe96332)

- command : `/gic`
- Request URL : 
  ```
  https://giipfaw.azurewebsites.net/api/HttpTrigger1?code=ldSSI-JUVrOPtwfafEkiYSYbvvkd89gmrCgS8myZZLpqAzFuxD3LKw==
  ```
- Short Description : `giip console command`

### 자신의 UserAppKey 등록
giip User Portal에서 giip_secret_key를 취득하여 slack메시지에 추가
```
 /gic AppTokenPut 'giip_secret_key', 'using_app', 'zonecode'
```
- giip_secret_key : giip Web Console > 환경 > 서비스 에서 서비스를 등록하면 Secret Key를 발행할 수 있습니다. 
- using_app : 사용할 app을 구분해서 저장할 수 있습니다. Slack에서 사용한다면 `slack`이라고 표기하면 됩니다.
- zonecode : Time Zone 시스템에서 사용하는 zone코드를 입력하면 됩니다. jp, kr, utc 등..

자신의 UserAppKey로 두 개의 SecretKey를 등록하면 마지막에 등록한 SecretKey로 업데이트가 됩니다.

secretkey는 project별로 나뉘어 있기 때문에 project별로 작업을 해야 하기 때문입니다.

### 자신의 UserAppKey 매핑 확인

```
/gic ConfAppTokenGet
```

### 전체 Command List
```
/gic cmdlist
``` 
- 특정 키워드로 시작하는 커맨드를 찾을 경우
```
/gic cmdlist 'kvs'
```


## 기본 시스템 정보 취득 API
* [[getServerList]] : 보유 서버 리스트 출력
* [[SysInfoUpdate]] : 시스템 상세 정보 업데이트

## [[CQE]] (Command Queue Engine) 관련 API

CQE(Command Queue Engine)관련

- [[api/cqe/force]] : CQE에 올라간 Queue의 강제 실행
- [[api/cqe/queue/get]] : giipAgent가 Queue의 스크립트를 받을 때 사용하는 SP
- [[api/cqe/queue/add]]
- [[api/cqe/queue/listbylssn]]

## KVS관련

KVS(Key value store) 핸들링 관련

- [[api/kvs/attrib/get]]
- [[api/kvs/factor/get]]
- [[api/kvs/factorgroup/get]]
- [[api/kvs/flot/get]]
- [[api/kvs/put]] `-- KVS에 값을 넣는 API`
  * 샘플 스크립트 : https://github.com/LowyShin/giip/tree/gh-pages/giipscripts
- [[api/kvs/alldash]]

### KVS활용

* [getKVStoJSON](/LowyShin/giip/wiki/API---JSON-to-HTML-KVS(ko))
  * KVS에 넣은 값을 JSON형태로 받을 수 있습니다. 
  * 받은 정보를 바탕으로 HTML또는 Morris Graph등의 JSON을 지원하는 그래프 툴을 이용하여 그래프를 그릴 수도 있습니다.

## Logical Machine 관련

- [[api/lsvr/list]]
- [[api/lsvr/sysinfo/update]]
- [[api/lsvr/del]]

## JSON to Graph
* giip KVS API를 활용하면 일반적인 JSON 포맷의 다양한 그래프(morris, jplot, etc)툴을 활용하여 표현할 수 있습니다.
![alt text][giip-SS-morrisGraph]

## JSON to Table
* giip KVS API를 활용하면 HTML테이블로 표현할 수 있어 자신만의 대시보드등을 만들 수 있습니다.
![alt text][giip-SS-JSONTable]

## Messaging API
* 1607 Lowy, KVS API로 이동해서 더이상 Messaging API는 사용하지 않습니다.
* 그동안 설정된 것은 사용 가능하나 곧 기능은 사라질 예정입니다.

[giip-SS-morrisGraph]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-morrisGraph.png "giip morris graph"
[giip-SS-JSONTable]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-JSONTable.png "giip JSON table"
