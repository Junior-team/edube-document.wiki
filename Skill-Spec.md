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
                                            
- React Framework : CRA(Create React App)
    - 선정 이유: 초기에 웹팩을 직접 설정해 하나하나 구성하는 것과 nextjs, cra 셋 중에 고민했는데 데드라인이 있는 과제이니 만큼 빠르게 구성할 수 있는 cra, next 중에 고민하게 되었다. 그 중 ssr을 사용할 경우 추가적인 설정(css-in-js, apollo 등)이 필요하기 때문에 cra를 사용하는게 나을 것 같다고 판담함
- State Management Library: Redux
    - 선정 이유: redux와 recoil중 고민했는데 flux패턴을 이해하는 것과 가장 많이 사용하는 상태관리 라이브러리부터 사용해보는게 좋다고 판단함 
- Map : Google Map
- UI Component Library: Ant Design Mobile
    - 선정 이유: css를 직접 작성해 모든 UI를 구현하는 것 보다는 주요 기능들을 완성하는 것이 우선순위가 높다고 판단해 UI 라이브러리를 사용하자고 결정 했는데 그 과정에서 네이버 비즈니스 팀에서 실제 사용중인 Ant Design Mobile을 경험해 보는 것이 좋다고 판단함
- Graphql Client : Apollo Client
- Language: TypeScript
- Testing Tool: jest, msw, cypress(option)
    - 선정 이유: 

#### deploy

- Docker
- Jenkins
- NginX