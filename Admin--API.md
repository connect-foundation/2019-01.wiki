# Admin  API
각 요청에 대한 성공은 다양하지만, 요청에 대한 실패는 아래의 형식으로 모든 요청에 동일하다.
- RES: { result: false, message }

## user
### 모든 유저 조회
- REQ: GET (/api)/admin/user/list
- RES: { result, userList: [ { github_id, is_admin }, ... ] }

### 유저 한명 조회
- REQ: GET (/api)/admin/user/:githubId
- RES: { result, user: { github_id, is_admin } }

### 유저 권한 수정
- REQ: PUT (/api)/admin/user
    - body: { githubId, action }
    - 이 때, action은 `authorize` || `deauthorize`
- RES: { result }

### 유저 삭제
- REQ: DELETE (/api)/admin/user
    - body: { githubId }
- RES: { result }


## nickname-noun
### 명사 전체 조회
- REQ: GET (/api)/admin/nickname/noun/list
- RES: { result, nounList }

### 명사 추가
- REQ: POST (/api)/admin/nickname/noun
    - body: { noun }
- RES: { result }

### 명사 수정
- REQ: GET (/api)/admin/nickname/noun
    - body: { id, noun }
- RES: { result }

### 명사 삭제
- REQ: GET (/api)/admin/nickname/noun
    - body: { id }
- RES: { result }

## nickname-adj
### 형용사 전체 조회
- REQ: GET (/api)/admin/nickname/adj/list
- RES: { result, adjList }

### 형용사 추가
- REQ: POST (/api)/admin/nickname/adj
    - body: { adj }
- RES: { result }

### 형용사 수정
- REQ: GET (/api)/admin/nickname/adj
    - body: { id, adj }
- RES: { result }

### 형용사 삭제
- REQ: GET (/api)/admin/nickname/adj
    - body: { id }
- RES: { result }


## quiz
### 퀴즈 전체 조회
- REQ: GET (/api)/admin/quiz/list
- RES: { result, quizList }

### 형용사 추가
- REQ: POST (/api)/admin/quiz
    - body: { category, level, question, comment, answer }
- RES: { result }

### 형용사 수정
- REQ: GET (/api)/admin/quiz
    - body: { id, action, value }
    - 여기서 action: `category` || `level` || `question` || `comment` || `answer`
    - 여기서 value: 각 action에 해당하는 새로운 값
- RES: { result }

### 형용사 삭제
- REQ: GET (/api)/admin/quiz
    - body: { id }
- RES: { result }


## image
### 이미지 전체 조회
- REQ: GET (/api)/admin/image/list
- RES: { result, imageList }

### 이미지 추가
- REQ: POST (/api)/admin/image
    - body: { category, name, url }
- RES: { result }

### 이미지 수정
- REQ: GET (/api)/admin/image
    - body: { id, action, value }
    - 여기서 action: `category` || `name` || `url`
    - 여기서 value: 각 action에 해당하는 새로운 값
- RES: { result }

### 이미지 삭제
- REQ: GET (/api)/admin/image
    - body: { id }
- RES: { result }



