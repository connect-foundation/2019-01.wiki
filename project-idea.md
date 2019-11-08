## 아이디어 개요
- 서비스 이름: Developer, 말해 yes or no
- 서비스 설명: 개발자가 풀 수 있는 ox 토너먼트를 여러 유저들이 동시에 참여할 수 있는 웹 시리어스 게임
- 사용자 집단: 실력 점검하고 싶은 개발자, 면접 준비를 재미있게 하고 싶은 개발자
- 서비스 유형 및 목적: 교육과 엔터테인먼트를 결합한 시리어스 게임, 개발에 대한 흥미 증진과 교육

                  <img src="http://mblogthumb1.phinf.naver.net/MjAxODAzMDdfMTMz/MDAxNTIwNDI5OTY5MzIy.OdpmINmU1TyV2tcdZkoqhh6bk3TR_4nm8Nitz590Chog.N6qZYGtduSOaXYtqDCmNneVMruGwE44g1Q1985DNGKog.JPEG.muhan92/I7Tqosodl8rKWtdsA5lmm5w82KNo.jpg?type=w800" width="500">

                 [이해를 도울 이미지(큐플레이 OX 퀴즈)]

## 기획 배경 및 필요성
- 프론트/백엔드에서 웹 소켓 프로그래밍 응용.
- 게임 분야의 UI/UX 학습.
- MVC 패턴 학습.

## 기능 목록
1. 메인 페이지
   1. 로그인 또는 익명으로 참여할 수 있다.
   2. 메인 페이지에서 참여할 수 있는 방 리스트를 볼 수 있다.
   3. 방으로 들어가거나 방을 생성할 수 있다.
   4. 방 생성 시 방 제목을 설정할 수 있다.
   5. 외부에서 url로 특정 방에 들어갈 수 있다.
2. 게임 방 페이지
   1. 게임 방을 나갈 수 있다.
   2. 방장이 게임 시작을 할 수 있다.
   3. 게임이 시작되면 외부에서 방에 들어오지 못한다.
   4. 플레이어들끼리 채팅을 할 수 있다.
3. 게임 중
   1. ox문제가 공개되면 모든 플레이어들은 제한시간 내에 yes/no 진영으로 이동한다.
   2. 제한시간이 끝나면 답이 공개되고, 정답진영의 플레이어들만 살아남는다.
   3. 탈락한 플레이어들은 관전만 가능하다.
   4. 일정 라운드 수 내에 한명만 살아남으면 게임이 종료된다.
   5. 일정 라운드가 지나도 여러명이 살아 남아 있으면 공동 우승처리되고 게임이 종료된다.
   6. 한 라운드에서 모든 플레이어가 틀리면 재경기한다.
4. 게임 종료
   1. 우승자를 표시한다.
   2. 게임 방이 대기상태로 돌아간다.

## 기대 효과
- 언제 어디서나 간편하게 웹을 통해 CS 지식을 쌓을 수 있는 퀴즈 게임을 즐길 수 있다.

## 개발 환경
- node.js
- 소켓 통신
- React.js
- DB(MySQL)
- OAuth : github 계정 연동
- Redis

## 화면기획서
- https://docs.google.com/presentation/d/1QmQUDTEF5f33kRTbsiIAdcoNqthZ_DWOyXoHK6kARxg