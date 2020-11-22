브랜치에 대해서 여러 `rules`들을 설정할 수 있다.  
그 중에서 브랜치를 `merge`하기 전에 PR에 특정 수의 리뷰를 받아야지만 `merge`되도록 설정할 수 있다.

1. 프로젝트의 `settings` > `branches` 탭을 클릭한다.
2. 다음으로 `Branch protection rules` > `Add rule`을 클릭한다.
3. `Branch name pattern`에 rule을 적용할 브랜치의 이름 또는 패턴을 입력한다.
4. `Require pull request reviews before merging`을 체크하고 `Required approving reviews`를 3으로 설정하고 저장한다.

<img width="1427" alt="스크린샷 2020-11-21 오후 11 32 03" src="https://user-images.githubusercontent.com/43084680/99879702-d015e100-2c51-11eb-9307-60907948524f.png">

그럼 이제부터 마스터에 PR을 `merge`하기 전에 3명에게 리뷰를 받아야지만 `merge`할 수 있다.