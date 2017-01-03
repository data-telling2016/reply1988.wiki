

### Get Repo
터미널은 켜고 `git clone`으로 해당 repo를 로컬에 다운로드 합니다.

`git clone https://github.com/data-telling2016/reply1988.git`


### Pull Request
master에 작업하는 건 코드 전체에 영향을 미칠 수 있어서 위험해요 😂 &nbsp; 코드에 기여하려면 branch를 생성해서 pull request를 올려주세요. <br>
branch 생성 > commit > pull request > review 순서에 맞추어 주세요.

1. 로컬에서 해당 폴더로 진입: `cd 폴더이름/reply1988`
2. 브랜치 생성: `git checkout -b 브랜치이름` <br>
목적이 분명하게 보일 수 있도록 브랜치 이름을 설정하고, 작업하는 사람을 같이 명시해주세요. ex) `git checkout -b modify-button-style/soim`
3. 현재 브랜치 확인:  `git branch` 를 쳐서 자기가 생성한 브랜치에 와있는지 확인합니다.
4. 개인의 text editor에 해당 파일을 불러와 코드를 수정 및 생성합니다.
5. 바뀐 내용 확인: `git diff` 를 쳐서 바뀐 내용이 맞는지 터미널에서 다시한번 확인합니다.
6. commit 올리기 <br>
`git add .` > `git commit` i를 눌러 insert 모드로 바꾸고, 바뀐 내용을 써줍니다.
바뀐 내용은 동사로 시작하고 되도록이면 영어로 작성해주세요. <br>
`ex) Modify value of button border radius`
7. commit 확인하기: `git log` 현재까지 저장한 commit들을 확인할 수 있습니다.
8. pull request 올리기: `git push origin 브랜치이름` 현재까지 저장한 commit들을 github 페이지에 푸쉬하시면 됩니다.
9. `https://github.com/data-telling2016/reply1988`에 들어오시면, 상단에 new pull request 초록색 버튼이 보일거에요. 버튼을 눌러 새로운 pull request를 생성해주세요. master에 merge할 수 있도록 설정 해주시면 됩니다.


### Review
pull request에 들어가서 서로 코드 리뷰를 해줍니다. 별 다른 문제가 없다면 해당 branch를 master에 merge합니다.

