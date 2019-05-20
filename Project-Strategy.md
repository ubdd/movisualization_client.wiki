# Stack
### Frontend
- React
- TypeScript

### Backend
- Spring boot

### Datebase
- mySQL

### Crawling
- Python

## Library
### Date Visualization
- [billboard.js](https://naver.github.io/billboard.js/)
- [d3.js](https://d3js.org/)

### Styling
- [styled-components](https://www.styled-components.com/)

### Design Component
- [Ant Design](https://ant.design/)
- [medium-zoom](https://github.com/francoischalifour/medium-zoom)

## API
- [Naver Search > Movie API](https://developers.naver.com/docs/search/movie/)
- [KOBIS](http://www.kobis.or.kr/kobisopenapi/homepg/main/main.do)
- [TMDb](https://developers.themoviedb.org/4/getting-started/authorization)
- [Youtube Data API](https://developers.google.com/youtube/v3/getting-started?hl=ko)

## Branch 전략

저희는 Branch 전략으로 [git flow](https://danielkummer.github.io/git-flow-cheatsheet/index.ko_KR.html)를 변형해서 사용하려합니다.

`frontend`와 `backend`에서 각각 본인의 `branch`( ex)`{github_id}-frontend(or backend)` )를 새로 파서 본인 `branch`에서 작업 후 기능 구현이 완성될 때마다 `frontend`로 `pull request`를 날려 `conflict`가 없으면 본인이 `merge`하고 있으면 같이 리뷰하여 `conflict resolve`한 후 `merge`하는 방식으로 진행합니다.


### Git Branch Tree

- `master` **don't use this branch**
- `frontend` **frontend orphan branch**
    - `dl0312-frontend`
        - `dl0312-frontend/{issue_number}`
    - `qlqnf16-frontend`
        - `qlqnf16-frontend/{issue_number}`
- `backend` **backend orphan branch**
    - `zerobell-lee-backend`
        - `zerobell-lee-backend/{issue_number}`

## Commit message template

commit message template은 다음과 같습니다. [참고](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)

- `feat`: (new feature for the user, not a new feature for build script)
- `fix`: (bug fix for the user, not a fix to a build script)
- `docs`: (changes to the documentation)
- `style`: (formatting, missing semi colons, etc; no production code change)
- `refactor`: (refactoring production code, eg. renaming a variable)
- `test`: (adding missing tests, refactoring tests; no production code change)
- `chore`: (updating grunt tasks etc; no production code change)
