# nginx
## 오류들
  - 정확한 라우팅 문제
      - location 설정
      ```nginx
      location /api {
        proxy_pass http://server;
      }
      # 127.0.0.1/api/rooms 결과 : get /api/rooms
      
      location /api {
        proxy_pass http://server/;
      }
      # 127.0.0.1/api/rooms 결과 : get //rooms
      
      location /api/ {
        proxy_pass http://server/;
      }
      # 127.0.0.1/api/rooms 결과 : get /rooms
      
      # 즉 맨 아래 결과가 맞다.
      ```

## 의문
  - docker를 쓰는 nginx server 내의 분기에 따라 proxy_pass에는 어떤식으로 주소를 넣어줘야 하는지?
      - 참고
          - https://docs.docker.com/config/containers/container-networking/
          - https://github.com/bear2u/docker-exam-react
          - https://docs.docker.com/network/bridge/
          - https://docs.docker.com/compose/networking/
      - By default Compose sets up a single network for your app. Each container for a service joins the default network and is both reachable by other containers on that network, and discoverable by them at a hostname identical to the container name.
      - 간단 번역 : 기본값으로 compose를 사용하면 한 개의 네트워크에 연결된다. 각 컨테이너들은 기본 네트워크에 들어오고, 해당하는 네트워크에서 서로 접근할 수 있다. 그리고 container와 동일한 이름으로 호스트이름을 찾을 수 있다.

  - upstream은 왜 존재하는지?
      - 아래 링크에서 힌트를 얻었음
      - https://gompro.postype.com/post/1735800
      - docker container 이름을 써서 동일 네트워크 내에 있는 container를 찾아서 연결하는 것 같다. 127.0.0.1이 아니라
      - ```
        upstream app {
          server server:3030; # 서버의 컨테이너 명
        }
        
        server {
          listen 80;

          location / {
            proxy_pass http://app;
          }
        }
        ```