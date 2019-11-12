# Travis CI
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