### Skill Spec

#### back-end

- NodeJS Web Framework: express
    - 선정 이유: 학습 기간 중에 가장 많이 사용해본 웹 프레임워크로 이번 미션에서 새롭게 사용해보는 기술이 많기 때문에 웹 프레임워크는 모두가 익숙한 프레임워크로 진행하는게 좋을 것 같다고 판단함
- Graphql Server: Apollo Server
- Database: MongoDB (ODM: mongoose)
    - 선정 이유: 프로젝트 특성상 지도 컴포넌트를 통한 실시간 위치공유가 활발히 일어나기 때문에 속도가 느린 관계형 데이터베이스보다는 NOSQL인 몽고디비가 적합하다고 판단함(?)
- Auth: passport
- Node Process Manager: PM2
- Language: TypeScript
- Testing: Postman

#### front-end
                                            
## Language 선정 이유

**1.  Typescript**

- 정적 타입을 지원하기 때문에 컴파일단계에서 오류를 포착할 수 있음. 이는 코드의 가독성을 높이고 디버깅을 쉽게 할 수 있음.
- 팀원들과 초기 회의 때, 모두가 해커톤 이후에도 진행 중인 프로젝트를 지속적으로 개발할 의향이 있다고 말하였음. 따라서 추후 유지/보수를 생각해서라도 Typescript를 사용하는 것이 Javascript를 사용하는 것보다 더 좋다고 판단하였음.

## Framework, Library 선정 이유

**1. React Framework: CRA(create-react-app)**

- **현재 팀의 FE를 담당하는 팀원의 기술 기반은 앱이 아닌 '웹'이기 때문에**, 앱에서 사용하는 언어에 익숙하지 않아서 새로 네이티브 혹은 크로스 플랫폼 언어를 배우는 데는 시간이 오래 걸릴 것으로 예상하였음.
- 기한 안에 요구사항을 만족해야 하는 해커톤인 만큼, 익숙한 React로 진행하는 것이 좋을 것 같다고 판단하였음.

**2. PWA (Progressive Web App)**

- 결과적으로 **과제의 요구사항은 앱 서비스**이기 때문에 웹 기술을 적용하더라도 사용자에게 모바일 앱과 같은 사용자 경험을 제공할 수 있어야 한다고 생각함.
- 또한 HTML, CSS, JS와 같은 웹 기술을 적용했음에도 불구하고 푸시 알림, 오프라인 지원과 같은 네이티브 앱의 특징도 적용할 수 있기에 시간적으로, 기술적으로 요구사항을 모두 만족시킬 수 있다고 판단하였음.

**3. Recoil (상태 관리 라이브러리)**

- redux와 recoil중 고민했는데 좀 더 직관적이고 간단한 구조를 가진 recoil을 선택하게 되었음.
- 기한이 길지 않은 해커톤인 만큼, 상대적으로 적은 코드를 작성하는 recoil이 redux에 비해 유리하다고 생각하였음.
- 상세 선정 이유 링크: [https://velog.io/@ken1204/상태관리-라이브러리-Recoil-Redux](https://velog.io/@ken1204/%EC%83%81%ED%83%9C%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-Recoil-Redux)

**4. styled-components (스타일 도구)**

- javascript 파일 내에서 스타일을 관리할 수 있도록 해주는 라이브러리 (CSS-in-JS)
- React에서 props를 활용한 조건부 스타일링 가능
- CSS를 컴포넌트화 할 수 있어 스타일시트의 파일을 유지보수 할 필요가 없음.
- 상세 선정 이유 링크: [https://velog.io/@ken1204/styled-components-선정의-이유](https://velog.io/@ken1204/styled-components-%EC%84%A0%EC%A0%95%EC%9D%98-%EC%9D%B4%EC%9C%A0)

**5. eslint, prettier**

- eslint: 코드 컨벤션 및 규칙 설정
- prettier: 코드 컨벤션 및 스타일 설정


