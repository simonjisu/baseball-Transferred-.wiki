# **야구 선수 데이터 분석**
## 1. 목적:
타자의 과거(t일 이전) 정보를 기반해서, 내일(t일) 경기에서 이 선수가 안타를 칠 수 있을지 예측해보는 것이 최종목표입니다. 
물론 과거의 데이터로 미래에 안타를 칠 수 있는지 예측할 수는 없습니다. 그 이유는 우리에게 친숙한 경험 즉, **과거의 경험**은 일종의 착각입니다. 과거에 잘한다고 해서 미래에 잘하는 것은 아닙니다. 그러나 우리는 적어도 이 선수가 얼만큼 잘하는지, 데이터를 통해 안타를 칠 확률이 어떻게 되는지 가늠해보는 것입니다.

## 2. 과거 정보:
타자의 과거 정보란 내일(t일) 경기기준으로 t일 이전 모든 경기에서 타자의 타율 정보를 취합한 것입니다.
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

### 데이터 받는 과정
​`Daum Sprots Sites` --> `AWS-python` --> `AWS-MariaDB` --> `My Computer DB`
