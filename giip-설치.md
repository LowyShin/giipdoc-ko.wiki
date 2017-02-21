# giip 설치하기

이 가이드는 giip 엔진을 설치 및 설정을 안내합니다.
설치 옵션에 대한 설명과 기능설정의 예제가 포함되어 있습니다.


## 프로그램 접속

Internet Explorer 의 URL 에 접속할 IP 및 도메인을 쳐서 첫 페이지로 들어가게 됩니다.
Test 사용자의 경우 아래에서 왼쪽 상단의 GIIP 로그를 클릭하여 첫 login페이지로 이동을 합니다. (On-premise에서는 처음 URL을 치고 들어오면 login 화면으로 넘어갑니다.) 

![Install Mainpage01](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-mainpage01.png)

 우측 상단의 “Sign in” 버튼을 클릭하여 구글 로그인을 합니다.구글 계정을 기본으로 운영하며 개인정보는 giip에서 보관하지 않습니다. 로그인 정보를 잃어버리신 경우는 구글의 계정관리에서 해결하시기 바랍니다.

![Install_Mainpage02](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-mainpage02.png)

giip는 기본적으로 google의 인증 API를 사용하여 google계정이 있어야 Test 사용이 가능합니다. (On-Premise로 제공되는 제품은 google계정이 없이도 사용이 가능하게 되어 있습니다.)

로그인이 되었으면 Dashboard가 표시될 것입니다. 로고 또는 Customer 박스 테두리를 클릭하여 Customer Management에 들어갑니다.

![Install_mainpage03](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-mainpage03.png)


***

##프로그램 환경설정

giip의 초기 “Dash Board”의 화면에서 각각의 기능은 메뉴설명 항목을 참조하세요.
(메뉴설명 [https://github.com/LowyShin/giip-ko/wiki/%EB%A9%94%EB%89%B4%EC%84%A4%EB%AA%85](메뉴설명))

Dash Board 화면에서는 현재 등록 되어 서비스 되어지고 있는 고객 관리를 한눈에 할 수 있게 되어 있습니다 위 화면 상단에 giip logo를 누르게 되면 “Customer Manage” 화면으로 넘어가게 됩니다.

다음은 Customer Manage 화면입니다.

![Install_Customerlist01](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist01.png)

Customer Manage 는 전체 서비스의 가장 큰 단위로 관리 또는 그룹을 지을 때 사용합니다. 가장 많이 사용하는 예로는 SI 사업자나 IDC사업자들이 여러 회사의 시스템을 관리해줄 때 그룹으로 분류하여 사용합니다. 사용자가 On-premise 로 사용할 때에는 단독으로 사용하기 때문에 자기 회사만 등록하고 나면 다시 등록을 요하지는 않습니다. 


***

## customer 등록

처음 고객을 등록 하기 위해서는 화면에서 Add Customer를 눌러 Customer등록페이지로 들어갑니다.

![Install_Customerlist02](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist02.png)

아래는 Customer 등록 화면입니다.

![Install_Customerlist03](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist03.png)

**1. 고객 정보 입력란**
    
- Customer Code : 고객 구분 코드, 다른 화면에서의 고객 구분 시 사용

- Customer Name : 고객 이름 등록란

**2. 입력 하고 난 고객에 대한 등록 버튼**

**3.  취소 버튼**

해당 페이지에서 Code와 Name는 같은 레벨에 위치합니다. 즉 Code는 Name이고 Name는 Code인 셈입니다. 둘을 따로 표기 한 이유는 회사명이 길어질 때 다른 화면에서 다 볼 수 없으므로 짧게 나타내어 주기 위해서 입니다. 그러므로 Customer Code만 기재하여줘도 상관은 없습니다.
Insert record 를 눌러주면 해당 그룹이 등록되게 됩니다.

아래는 고객이 등록되고 나면 보여주는 화면입니다.

![Install_Customerlist04](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist04.png)

빨간색 테두리에 있는 부분이 현재 등록된 부분입니다.
CSn은 관리 코드로써 위와 같이 동일 Code의 이름이 중복으로 발생했을 때 관리자가 관리하기 편하기 위해 나타내어진 Code입니다. 
 생성된 그룹에 대한 세부 정보는 CCode에 생성된 Code를 누르면 해당 Customer의 상세 정보를 볼 수 있습니다. 

다음은 고객 상세 정보를 나타내는 화면입니다.

![Install_Customerlist05](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist05.png)

위 고객 상세 정보에서 Modify를 누르고 들어가면 고객 상세정보를 더 넣거나 수정을 할 수 있습니다.
Delete 를 누르면 생성된 고객 정보를 지울 수 도 있게 됩니다.
위 화면에서 Modify를 누르면 아래의 화면으로 넘어가게 됩니다.
아래 화면에서는 CSn 코드 부분을 제외하고 모든 정보를 수정 할 수 있게 하였습니다.

![Install_customerlist06](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-manual-02install-customerlist06.png)

고객 정보 수정이 끝나고 나면 Update record른 눌러 저장을 합니다.
저장이 끝나면 다시 Customer 등록 화면으로 갑니다.


***

