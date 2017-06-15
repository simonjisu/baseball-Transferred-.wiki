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