# SPA Router 설계
- 로그인 페이지 
    - URL: `/`
    - 최초 접속 시, 세션 있으면 로비 페이지로 이동
    - OAuth 성공 시, 로비 페이지로 이동
    - 게스트 로그인 성공 시, 로비 페이지로 이동

- 로비 페이지
    - URL: `/lobby`
    - 최초 접속 시, 세션 없으면 로그인 페이지로 이동
    - 대기 상태인 방 클릭 시, 해당 방 페이지로 이동
    - 방 만들기 완료 시, 해당 방 페이지로 이동
    - 소켓 연결 끊기면, 로그인 페이지로 이동

- 방 페이지
    - URL: `/room/:room_id`
    - 최초 접속 시, 세션 없으면 로그인 페이지로 이동
    - 방 나가기 클릭 시, 로비 페이지로 이동
    - 소켓 연결 끊기면, 로그인 페이지로 이동


# 클라이언트-서버 프로토콜 설계
## HTTP
### 1. OAuth 로그인

### 2. 게스트 로그인
```
< Request >
url: GET /api/login

< Response >
Success) Redirect to /lobby
Fail) Redirect to /
```
### 3. 방 목록 조회
```
< Request >
url: GET /api/rooms

< Response >
code: 201
body: {
  status: 'OK',
  rooms : [
    { id, name, player, limit, status }, 
    ...
  ]
}
```
### 4. 방 생성
```
< Request >
url: POST /api/room
body: { name }

< Response >
code: 201
body: { room_id }

* After Response
Redirect to /room/:room_id
```


## Socket (on Client-side)
### Emit(= 서버로 보내는 것)
event name | string | note
-----------|:------:|-----:
join room | { room id } | 
leave room | - | 
start game | - | 방장만 가능
move | { direction } |
chat message | { message } | 

### On(= 서버에게 받는 것)
event name | callback
-----------|:------:
join room | 캐릭터 + 닉네임 (랜덤) 할당 및 표시
leave room | 필드 위 캐릭터 삭제
start game | 전광판 상태 변경, 상태를 게임 중으로 변경
move | 각 캐릭터들 특정 좌표로 이동
chat message | 채팅 기록 추가
start round | 전광판 문제 출력, 각 캐릭터 위치 초기화
end round | 정답 표시
not-end round | 문제 새로 출력, 각 캐릭터 위치 초기화
time count | 남은 제한 시간 표시
end game | 우승자 표시, 상태를 대기 중으로 변경
