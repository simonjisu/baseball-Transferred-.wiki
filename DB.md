# DB명령어

**docker**에서 시작하였을 때, ssh을 사용해서 컨테이너로 우선 진입,

그리고 아래 명령어 사용
## PostgreSQL
``$ sudo service postgresql start``: postgresql 서비스 시작하기

``$ sudo service postgresql stop``: postgresql 서비스 멈추기

``$ sudo service postgresql status``: postgresql 서비스 상태확인 (켜져있는지 꺼져있는지)

``$ sudo -u **username** psql``: postgresql안으로 진입

### 자주 사용하는 명령어
``\q``: 종료

``\h``: SQL 명령어 help

``\l``: DB 목록보기

``\c``: DB 커넥트 하기

``\dt``: DB안에 테이블 보기

``SELECT * FROM table``: table 내용 다보기

``\password **username**``: postgresql password 바꾸기

``update pg_database set encoding = pg_char_to_encoding('UTF8') where datname = 'baseball';``: 인코딩 방식 UTF-8로 바꾸기

# DB설계

![baseball_DB_table](https://github.com/simonjisu/baseball/wiki_images/baseball_DB_table.png)