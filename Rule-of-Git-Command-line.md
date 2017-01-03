### Get Remote Repo
터미널을 켜고 `git clone` 명령어로 해당 repo를 로컬에 복사합니다.

`git clone https://github.com/data-telling2016/reply1988.git [custom_name]`
-> 현재 디렉토리에 _custom\_name_을 이름으로 하는 repo를 만듭니다.  

### Pull Request
master에 작업하는 건 코드 전체에 영향을 미칠 수 있어서 위험해요 😂 &nbsp;  
코드에 기여하려면 branch를 생성해서 pull request를 올려주세요.  
branch 생성 > commit > pull request > review 순서에 맞추어 주세요.  

1. 로컬에서 해당 폴더로 진입: `cd 폴더이름/reply1988`  

2. 브랜치 생성: `git checkout -b 브랜치이름`  
**목적이 분명하게 드러나도록 브랜치 이름을 설정하고, 작업하는 사람을 같이 명시해주세요.**  
ex) `git checkout -b modify-button-style/soim`    

3. 현재 브랜치 확인:  `git branch` 를 쳐서 자기가 생성한 브랜치에 와있는지 확인합니다.  
  * `git branch --merged` : merge된 branch만 확인가능. merge된건 삭제해도 된다고 생각할 수 있어요.
  * `git branch --no-merged` : merge되지 않은 branch만 확인가능. 아직 마스터에 합병 안 되서 지우면 안 되요.  

4. 개인의 text editor에 해당 파일을 불러와 코드를 수정 및 생성합니다.  

5. 바뀐 내용 확인: `git diff` 를 쳐서 바뀐 내용이 맞는지 터미널에서 다시한번 확인합니다.  
  * `git diff --staged` : 이미 stage에 올린(add로 추가한) 파일의 변화를 보여줌.(원래는 stage에 안 올린 파일 변화를 보여줌)  

6. commit 올리기  
`git add .` > `git commit` i를 눌러 insert 모드로 바꾸고, 바뀐 내용을 써줍니다.  
  * `git commit --amend` : 오타 수정 등 자그마한 수정사항이 있을 때 기존 커밋 수정 없이 추가할 수 있어요.(유용 ㅎㅎ)  
  * `git commit -m message` : 매우 자잘한 수준의 커밋이면 한 줄의 message만으로 commit할 수 있어요.  

git commit log는 **가급적 영어로 작성. 우리 코드는 너무 어썸해서 한국인에 한정되지 않거든요!.**  
첫 문장은 **명령문 형태로, 간단명료하게 핵심만 적어보아요.**  
`ex) Modify value of button border radius`  

그리고 한 칸 뛰고 그 다음칸에 작세한 커밋 로그에 대해 자세히 작성한다.  

7. commit 확인하기: `git log` 현재까지 저장한 commit들을 확인할 수 있습니다.
  * `git log -n number` : n개의 로그만 보기
  * `git log -p` : 로그를 자세하게 보기 옵션
  * `git log --oneline --decorate --graph --all` : git repo를 graph로 보여줌. 꽤 괜찮아서 등록해서 사용..
8. pull request 올리기: `git push origin 브랜치이름`  
  현재까지 저장한 commit들을 github 페이지에 푸쉬하시면 됩니다.
9. `https://github.com/data-telling2016/reply1988`에 들어오시면, 상단에 new pull request 초록색 버튼이 보일거에요.
버튼을 눌러 새로운 pull request를 생성해주세요. master에 merge할 수 있도록 설정 해주시면 됩니다.


### Review
pull request에 들어가서 서로 코드 리뷰를 해줍니다. 별 다른 문제가 없다면 해당 branch를 master에 merge합니다.

