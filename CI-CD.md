# CI / CD 리서치
## CI
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile29.uf.tistory.com%2Fimage%2F9929C03359CF36920A3990)
-  개발자가 각각 개발한 소스코드를 모아서 한꺼번에 빌드하는 통합 빌드의 과정을 특정 시점이 아니라 주기적으로 수행함으로써 통합에서 발생하는 오류를 사전에 해결하고 이런 과정들에 소요되는 시간을 줄이기 위한 기법
- 보현 첨삭 : 멤버십 과정 중 자동 배포 영역으로 보임, 거기에 테스트 등도 더한 것

### 빌드 스크립트를 통한 CI 자동화 수행 절차
#### 예시
1. 소스코드를 바이너리 파일로 컴파일 한다. 
2. 바이너리 파일을 배포 형태로 패키징 한다.
3. 단위 테스트를 수행한다.
4. 정적 분석을 수행한다.
5. 분석 결과를 리포팅 한다.
6. 패키징한 파일을 테스트 서버에 배포한다.

#### 예시2
1. feature하나 완성, develop branch에 push
2. fetch 후
3. merge가 됐다고 가정한 후 npm i, npm build, npm start
4. 오류 없으면 merge 수행
    - 충돌 수정등은 어떻게?
5. netlify에서 merge된 소스를 가지고 위 과정 한번 반복한 뒤 배포 적용.

### travis (vs jenkins)
- 무료. jenkins와 다르게 서버가 따로 필요없다.
    - private project에서 사용할 때 비용이 필요
    - Travis측에서 서버를 관리하기 때문에 서버관리가 별도로 필요 없음
- cloud환경에서 실행되기 때문에 여러 환경에서 프로젝트를 테스트하기에 좋다. device, os 등
- Docker와 여러 언어들을 지원하지만 Jenkins와 비교하면 customization 옵션이 적다. (어떤 customization인지에 대한 언급은 본문에 없음)
- jenkins와 비교 해서 기능도 더 적다. (어떤 기능인지 명시 없음)
- configure가 훨씬 쉽다.
- __build matrix__ 라는 기능이 있다. test process를 여러 파트로 나눠서 실행하게 설정할 수 있는 것. 예를들어서, unit test와 integration test를 나눠서 수행해서 build capacity를 온전히 활용할 수 있음
    - 또, 다양한 버전의 환경에서 test같은 내용을 명시적으로 명령할 수 있는 듯
    ```yaml
    language: python
    jobs:
      include:
      - python: "2.7"
        env: TEST_SUITE=suite_2_7
      - python: "3.3"
        env: TEST_SUITE=suite_3_3
      - python: "pypy"
        env: TEST_SUITE=suite_pypy
    script: ./test.py $TEST_SUITE
    ```

- 결론 : travis


### (advanced or main) test
-  react를 사용할 것이므로, webpack등을 이용해서 build를 할 것인데, build 오류 말고도 UI 및 사용자 명령, 게임 로직 등 test가 있어도 좋을듯 하다.
    -  이를테면, 방향키를 눌러서 canvas내에서 캐릭터 이동
    -  url로 접속했을 때, socket연결이 되는지 등


### (optional) slack notification
```bash
$ curl -X POST -H 'Content-type: application/json' --data '{"text":"integration Complete"}' https://hooks.slack.com/services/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
```
- CI / CD 완료 후 로그를 슬랙 채널에 알려주면 좋을듯 (에러 로그 등)


### (boss) 직접 서버 구축
-  미션 중 있었지만.. travis CI tool을 익히는 것이 더 빠르고, 더 많은 기능을 이용할 수 있을 것이다.
-  학습에 관한 면은?
-  DevOps를 지원하고 싶으면 구현해볼만 할듯하다.


## CD
-  heroku나 netlify등을 이용해서 배포할 수 있을 것 같다.
-  오류 없이 merge됐을 때라면 netlify가 CD를 수행해주는 것 같음

## 얘기해볼 것들
-  test
-  https 통신
-  CI / CD 작동 시기는? (브랜치 기준)

## 참고
-  (개념)https://asfirstalways.tistory.com/303
-  (개념)http://woowabros.github.io/experience/2018/06/26/bros-cicd.html
    - 우아한 형제들
    - jenkins
    - slack bot
-  (개념)https://gompangs.tistory.com/entry/GIT-CIcontinuous-Integration%EB%9E%80-travis-%EC%82%AC%EC%9A%A9%EB%B2%95
-  (테스트)http://www.nextree.co.kr/p10799/
-  https://aws.amazon.com/ko/devops/continuous-integration/
    -  AWS pipeline
-  https://12bme.tistory.com/151
    -  모범 사례


# Travis CI 리서치 및 실습
## Core Concepts for Beginners
* 참고: [for-beginners](https://docs.travis-ci.com/user/for-beginners/)

-  build를 실행하면, Travis는 새로운 가상 환경에 repository를 복사해 build와 test 일련의 과정을 거친다. 과정 중 하나라도 실패하면 broken, fail이 없으면 passed.

-  자주 쓰이는 용어들
    -  phase : `install`phase, `script`phase, `deploy`phase 등 `job`의 순서대로의 step을 의미
    -  job: repo를 clone하고 여러 phase를 거치는 등 자동화된 process. `script` phase에서 return이 zero가 아니면 실패한다.
    -  build: a group of jobs. 예를들어서 한 build는 두 개의 job으로 구성될 수 있다. job은 각기 다른 버전의 언어로 실행되는 것. 두 job이 모두 성공하면 build가 완료된다.
    -  stage: ?, a group of jobs that run in parallel as part of a sequential build process composed of multiple stages.

- Build 실패
    - errored : `before_install`, `install`, `before_script` phase 에서 non-zero exit code가 반환되면 job은 바로 멈춘다.
    - failed : `script` phase에서 non-zero exit code가 반환되면 발생. job은 완료전까지 실행된다.(?)
    - canceled : user가 완료 전에 job을 멈춤

- infrastructure and environment notes
    - linux
    - macOS
    - windows

## slack에서 travis api 관련 내용 설정 주소
  - https://boostcamp-codeavenger.slack.com/services/BQ1R9AZPU?added=1

## 실제

### 예시 .travis.yml
```yaml=
language: node_js
notifications:
    webhooks:
        - https://hooks.slack.com/services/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
    on_success: change # default: always
    on_failure: always # default: always
    on_start: change # default: never
    on_cancel: always # default: always
    on_error: always # default: always
cache:
    directories:
        - node_modules
script:
    - npm run build
    - npm test

```

### 기타
-  travis.com에 접속해야함 (travis.org는 예전 주소)
    -  출처 : https://devops.stackexchange.com/questions/1201/whats-the-difference-between-travis-ci-org-and-travis-ci-com/4305
-  badge를 달 수 있음
    -  <img width="200px" height="80px" src="https://i.imgur.com/iyFOqd8.png" />
    -  위와 같은 버튼을 눌러 제공하는 링크를 이용하면 됨.


-  참고
    -  https://docs.travis-ci.com/user/tutorial/
    -  https://create-react-app.dev/docs/running-tests/
    -  https://docs.travis-ci.com/user/languages/javascript-with-nodejs/