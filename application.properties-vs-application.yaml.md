# application.properties vs application.yaml
### 해당 설정 파일은 스프링 부트의 외부 설정에 대한 내용을 구성한다.


### application.properties의 특징
* application.properties는 key = value 형식으로 파일에 대한 설정을 구성.

 ![image](https://user-images.githubusercontent.com/23456264/161550060-86dc5cdf-043c-4e29-87ea-63a40a778905.png)


- ${} 표현식으로 다른 키, 시스템 속성, 환경변수의 내용을 참조할 수 있다.   
![image](https://user-images.githubusercontent.com/23456264/161550239-ae246352-bd09-4c3f-9ab1-18d59b0c332d.png)



- 동일한 속성 명이 존재하는 경우, 배열의 인덱스 구조로 목록을 표현할 수 있다.   
![image](https://user-images.githubusercontent.com/23456264/161550182-48bb236a-e1eb-42ed-8030-df5cfb7b21fc.png)


- 스프링2.4 부터는 하나의 설정파일내, 각 프로필에 대한 내용을 논리적으로 분할하여 등록이 가능.   
![image](https://user-images.githubusercontent.com/23456264/161550280-7d0d1846-9fb7-4de2-bf0c-6a2ec06668ef.png)



### application.yaml의 특징

- 계층적 구조를 특성으로 한다.

![image](https://user-images.githubusercontent.com/23456264/161549803-eaea24ec-8f38-4ec3-a620-436265274d37.png)



- 목록구조로 표현

![image](https://user-images.githubusercontent.com/23456264/161549876-7783a0b4-fec3-4d67-97f7-4c660a38c403.png) 



- 다중 프로필 설정이 가능.

![image](https://user-images.githubusercontent.com/23456264/161549928-26b85d5f-17f0-4bd6-b548-40d823b30ca9.png)



### 두 방식의 차이.   
- application.properties는 데이터를 순차적으로 저장하는 반면, application.yaml은 계층적으로 데이터를 저장.   
- application.properties는 키-값 지원하는 반면, application.yaml은 키-값, 맵, 목록 및 스칼라 유형을 지원.   
- application.properties는 java에서 특별히 사용되는 반면, application.yaml은 java,python 등 여러 언어에서 사용이 가능.   


### application.yaml을 선택한 이유
- 설정파일이 계층적 구조로 한 눈에 볼 수 있기 때문에 가독성이 좋다.
- 불필요한 코드의 반복을 피할 수 있다.



