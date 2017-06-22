야구 선수 데이터 분석
=====================
## 1. 목적:
타자의 과거(t일 이전) 정보를 기반해서, 내일(t일) 경기에서 이 선수가 안타를 칠 수 있을지 예측해보는 것이 최종목표입니다. 

물론 일반적인 상식으로 생각해 보았을 때, 과거의 데이터로 미래에 안타를 칠 수 있는지 예측할 수는 없습니다. 

그 이유는 우리에게 친숙한 경험 즉, **과거의 경험**(여기서는 "이 타자가 과거에 안타를 쳤는지 안쳤는지?"라는 정보를 우리가 알았을 때의 경험)은 일종의 착각입니다. 이 선수가 과거에 잘한다고 해서 미래에 잘하는 것은 아닙니다. 

그러나 우리는 적어도 이 선수가 얼만큼 잘하는지, **데이터**를 통해 안타를 칠 확률이 어느정도 되는지, 또한 얼만큼 맞출 수 있는지를 연구해보고 싶었습니다.

## 2. 과거 정보:
타자의 과거 정보란 내일(t일) 경기기준으로 t일 이전 모든 경기에서 타자의 타율 정보를 취합한 것입니다. (몇일 이전 까지는 아직 미정)
* 타율, 상대투수, 체중, 키, 타순, 출생년월 등(향후 추가)

## 3. 데이터 받기
저희는 [다음 야구중계](http://score.sports.media.daum.net/schedule/baseball/kbo/main.daum)에서 데이터를 크롤링할 예정입니다. 
크롤링을 할 수 있는지 여부는 **로봇의 검색결과 수집**에 대한 **다음Daum**의 정책이 명시 되지 않았기 때문에 [robot.txt](http://www.robotstxt.org/)에 규약을 찾아서 로봇으로 접근 가능한지 확인을 하였습니다.

    User-agent: *
    Allow: /
    Disallow: /*/newsview

이 웹페이지중 문자중계관련 데이터를 받을 예정입니다. 

> 다음 스포츠 야구 문자중계: http://score.sports.media.daum.net/schedule/baseball/kbo/main.daum \
> robot.txt: http://www.robotstxt.org/

### 3.1 데이터 받는 과정
​`Daum Sprots Sites` --> `AWS-python` --> `AWS-MariaDB` --> `My Computer DB`

### 3.1.1 데이터 받는 과정중에 생긴 문제점들
#### 170616
Daum에서 제공하는 API가 없기 때문에, [파싱](https://ko.wikipedia.org/wiki/%EA%B5%AC%EB%AC%B8_%EB%B6%84%EC%84%9D)을 어떻게 해야 할지 고민하던 도중, 다음스포츠 야구 [일정/결과](http://score.sports.media.daum.net/schedule/baseball/kbo/main.daum) 페이지에서 과거 날짜를 클릭 했을 때, 요청되는 url에서 나오는 json 데이터를 확보 할 수 있어서, python urilib패키지를 활용하여 데이터를 수집하기로 했습니다.

#### 170620
ORM 패키지를 활용하여 쉽게 데이터 테이블을 작성하려고 했습니다.(수정필요)

그 이유는 파이썬 문법으로 쉽게 작성?하려고 했기 때문입니다.

파이썬 [sqlalchemy](https://www.sqlalchemy.org/)패키지 활용 법을 [documentation](http://docs.sqlalchemy.org/en/latest/orm/tutorial.html)을 찾아가면서 예제 중심으로 실습을 진행하여, 어떤 구조로 돌아가는지 공부했습니다.

#### 170622
데이터 베이스 모델링 정규화, 
