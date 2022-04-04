application.properties vs application.yaml

- 해당 설정 파일은 스프링 부트의 외부 설정에 대한 내용을 구성한다.


application.properties의 특징

- application.properties는 key = value 형식으로 파일에 대한 설정을 구성.
`spring.datasource.url=jdbc:h2:dev`
`spring.datasource.username=SA`
`spring.datasource.password=password`

- ${} 표현식으로 다른 키, 시스템 속성, 환경변수의 내용을 참조할 수 있다.
`app.name=MyApp`
`app.description=${app.name} is a Spring Boot application`

- 동일한 속성 명이 존재하는 경우, 배열의 인덱스 구조로 목록을 표현할 수 있다.
`application.servers[0].ip=127.0.0.1`
`application.servers[0].path=/path1`
`application.servers[1].ip=127.0.0.2`
`application.servers[1].path=/path2`
`application.servers[2].ip=127.0.0.3`
`application.servers[2].path=/path3`

- 스프링2.4 부터는 하나의 설정파일내, 각 프로필에 대한 내용을 논리적으로 분할하여 등록이 가능.
`logging.file.name=myapplication.log`
`bael.property=defaultValue`
`#---`
`spring.config.activate.on-profile=dev`
`spring.datasource.password=password`
`spring.datasource.url=jdbc:h2:dev`
`spring.datasource.username=SA`
`bael.property=devValue`
`#---`
`spring.config.activate.on-profile=prod`
`spring.datasource.password=password`
`spring.datasource.url=jdbc:h2:prod`
`spring.datasource.username=prodUser`
`bael.property=prodValue`


application.yaml의 특징

- 계층적 구조를 특성으로 한다.

`spring:`
    `datasource:`
        `password: password`
        `url: jdbc:h2:dev`
        `username: SA`

- 목록구조로 표현

`application:`
    `servers:`
    `-   ip: '127.0.0.1'`
        `path: '/path1'`
    `-   ip: '127.0.0.2'`
        `path: '/path2'`
    `-   ip: '127.0.0.3'`
        `path: '/path3'`


- 다중 프로필 설정이 가능.

`logging:`
  `file:`
    `name: myapplication.log`
`---`
`spring:`
  `config:`
    `activate:`
      `on-profile: staging`
  `datasource:`
    `password: 'password'`
    `url: jdbc:h2:staging`
    `username: SA`
`bael:`
  `property: stagingValue`


두 방식의 차이.
- application.properties는 데이터를 순차적으로 저장하는 반면, application.yaml은 계층적으로 데이터를 저장.
- application.properties는 키-값 지원하는 반면, application.yaml은 키-값, 맵, 목록 및 스칼라 유형을 지원.
- application.properties는 java에서 특별히 사용되는 반면, application.yaml은 java,python 등 여러 언어에서 사용이 가능.
