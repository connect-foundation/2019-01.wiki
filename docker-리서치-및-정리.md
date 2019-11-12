# docker
## docker를 이용해 nCloud 서버에 mysql 서버 실행하기
-  lucas에 올라와있던 Mysql 설정등도 자동으로 적용하도록 Dockerfile을 만들어주면 좋을 것 같다.

## Play with docker 서비스
-  링크 :  https://training.play-with-docker.com/

### Docker for Developer stage 1
-  https://training.play-with-docker.com/dev-stage1/

## docker install on Ubuntu 16.04 server (nCloud)
-  https://docs.docker.com/install/linux/docker-ce/ubuntu
```bash=
$ sudo apt-get install docker-ce=5:18.09.1~3-0~ubuntu-xenial docker-ce-cli=5:18.09.1~3-0~ubuntu-xenial containerd.io
```

-  OS requirements
   -  To install Docker Engine - Community, you need the 64-bit version of one of these Ubuntu versions:

        Disco 19.04
        Cosmic 18.10
        Bionic 18.04 (LTS)
        Xenial 16.04 (LTS)

   - 위에서 Xenial은 버전마다의 별칭 중 하나인 것 같다.

## 참고
-  docker- nginx - react : https://codechacha.com/ko/dockerizing-react-with-nginx/
-  travis - docker - react : http://www.secmem.org/blog/2019/01/08/react-with-nginx-production/
-  docker - mysql : https://blusky10.tistory.com/362