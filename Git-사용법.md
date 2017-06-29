자세한 내용은 
[Git사용법](https://git-scm.com/book/ko/v2)
에서 보시면 더 좋습니다.

# Github 시작하기
github에서 project 시작한 후에 주소복사 후, 터미널에서 시작할 폴더 directory로 이동합니다.

    $ git clone (복사한 주소)

### 파일 추가하기, 편집, 내용보기
README.md를 예로 하나 만들자면

    $ git add --파일만들기
    $ cat  --내용보기
    $ vi   --편집하기
    $ i    --insert mode 돌입
    $ esc  --insert mode 나오기
    $ :w   --저장하기
    $ :q   --편집종료
    $ :q!  --저장하지 않고 종료
    $ :wq  --저장하고 종료

### 수정하고 저장소에 저장하기

    $ git status --상태확인
    $ git add .  --모든 파일 Staged상태로 만들기(올릴준비 된 상태)
    $ git commit -m 'message' --커밋하기(확인), -m 안에는 올릴 메세지를 써주기
    $ git push   --commit 상태의 파일을 저장하기(웹에 올리기)
    $ git pull   --파일 받기

### Minsoo, git summary

-------GIT 기본-------

git init --> 관리를 하겠다고 시작하기
ls -a --> .git이 생김
touch text.txt --> text.txt file 만들기

Local ----> Stage ----> Refo
     (add)      (commit)

[add]

vim text.txt --> text.txt 파일안에 들어가기
:wq --> 저장하고 나가기
git status --> 현재 status 보기
git add text.txt --> 추적관리 시작하기

[commit]

*commit은 사진찍어서 보관한다고 생각

git commit --> commit 하기
first commit --> 어떤건지 이름써주기
git log --> log보기
git log --onelie --decorate --graph --all

git commit -a -m "할말" --> add와 commit 을 한번에 하기

[Branch]

git branch hotfix --> hotfix라는 branch를 만듬
git branch 
git checkout hotfix --> hotfix로 이사가기


[merge]

git merge hotfix
git merge -d hotfix --> hotfix 없애기


[협업 할때]

* orgin = 민수Fork
  Upstream = 원작자

git clone 주소 --> 다운받기
Local ----> Github (push)
Local <---- Github (pull)


* git remote add upstream URL --> 주소 정해주기

Upstream <---------------------- Orgin <--------------- Mine
        (git push orgin master)             (push)
                     
Upstream ----------------------> Orgin ----------------> Mine
        (git pull orgin master)            (pull)
                     
  
Upstream <---- Mine 
        (git push upstream master) 
        
Upstream ----> Mine 
        (git pull upstream master)


[기타]
git remote -v 

