## ☄️ Pull Request를 통해 요청하기

### Task1 : 수정 한 내용 커밋 하기
```shell
git add . # 온점(.)은 전체를 의미합니다
git commit # git 저장소에 내용을 저장
```
### Task2 : PullRequest 전달 하기 전 업데이트 하기
```shell
git fetch upstream main
git rebase upstream/main
```
### Task3 : PullRequest 전달 하기
```shell
git push origin <브랜치명>
```