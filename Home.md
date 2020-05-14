Welcome to the 2020OSS_mini_project wiki!
### Introduction
>   * **프로그램 이름**: 카페 메뉴 관리 프로그램
>   * **프로그램 설명**: 카페 메뉴 관리를 위한 CRUD 프로그램을 개발했습니다.

>   * **주제**: CRUD 프로그램의 일종으로 카페 메뉴를 관리를 새롭게 등록하고, 조회하고, 수정하고, 삭제하는 프로그램입니다. 추가적으로 등록된 메뉴들을 저장하고, 불러오고, 감색하는 기능까지 포함합니다. 검색기능으로는 이름, 가격, 사이즈, 타입 등의 4가지 기능을 포함하고 있습니다. 

### Team members
>   * 임형빈
>   * 이태영

### Repository sharing
> 기간: 2020/04/28~2020/05/05 
>	> + 소유자 repository (임형빈 학우님 repository): https://github.com/lhb0927/2020OSS_miniproject.git
>	> + contributor repository (이태영 학우님 repository): https://github.com/TaeyoungLee10/2020OSS_miniproject.git

> 기간: 2020/05/05~2020/05/14
>	> + 소유자 repository (이태영 학우님 repository): https://github.com/TaeyoungLee10/2020OSS_mini_project.git
>	> + contributor repository (임형빈 학우님 repository): https://github.com/lhb0927/2020OSS_mini_project.git

***
**1. hello.c & hello2.c**
* hello.c : 임형빈 학우님의 자기소개
    + file made: 2020/04/29
* hello2.c : 이태영 학우님의 자기소개
    + file made: 2020/04/29
***
**2. product.h**
* 작성자: 이태영
* 개발일정: 2020/04/29~2020/05/04
* 메뉴 데이터를 관리하기 위한 구조체와 CRUD 함수 프로토타입 정의
* 구조체
    1. 메뉴 이름
    2. 메뉴 가격
    3. 사이즈 (S/M/L)
    4. 종류 (ICE/HOT)
- void introduction() //프로그램에 대한 간단한 설명서를 출력해주는 함수
- int cafemenu() //사용할 옵션을 선택하는 함수
- int addmenu(MENU *t) //새로운 메뉴를 등록하는 함수
- void readmenu(MENU t) //메뉴를 조회하는 함수
- void listmenu(MENU *t[], int count) //메뉴 리스트를 보여주는 함수
- int updatemenu(MENU *t) //메뉴를 수정하는 함수
- int select_data_no(MENU *t[], int count) //메뉴 리스트에서 특정 메뉴를 택하는 함수
***
**3. product.c**
* 작성자: 이태영
* 개발일정: 2020/04/29~2020/05/06
* product.h에서 정의된 함수 구현
***
**4. manager.h**
* 작성자: 임형빈
* 개발일정: 2020/04/29~2020/05/06
* 저장, 불러오기, 검색 등 추가적인 함수 기능들을 프로토타입으로 정의
- int loadData(MENU *t[]) //저장된 파일을 불러오는 함수
- void saveData(MENU *t[], int count) //파일을 저장하는 함수
- void searchMenu(MENU *t[], int count) //원하는 메뉴검색(이름)
- void searchPrice(MENU *t[], int count) //원하는 메뉴검색(가격)
- void searchSize(MENU *t[], int count) //원하는 메뉴검색(크기)
- void searchType(MENU *t[], int count) //원하는 메뉴검색(타입)
***
**4. manager.c**
* 작성자: 임형빈
* 개발일정: 2020/04/29~2020/05/06
* manager.h에서 정의된 함수 구현
***
**5. 추가 기능 구현**
* product.c : addmenu 및 updatemenu 함수에 사이즈(S, M, L) 입력을 검사하는 코드 구현
    + 작성자: 이태영
    + 기간: 2020/05/05

* product.c: addmenu 및 updatemenu 함수에 타입(ICE/HOT) 입력을 검사하는 코드 구현
    + 작성자: 임형빈
    + 기간: 2020/05/06
***
**6. 최종 개발일정 정리**
* ~4/30 : 개발 repository 생성 및 함수 프로토타입 구현
* ~5/07 : 함수 구현 및 테스트 진행 (CRUD 및 file load/save함수)
* ~5/14 : 나머지 함수 (search) 구현 및 테스트 진행
* ~5/14 : 오류 픽스 및 예외처리 수정