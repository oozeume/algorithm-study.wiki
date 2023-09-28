### 문제풀이
1. 인접리스트를 이용한 방식
2. 인접행렬을 이용한 방식

### 기본문제
|문제집|문제|1풀|2풀|3풀|
|--|--|--|--|--|
|백준|[DFS와BFS](https://www.acmicpc.net/problem/1260)|O|O|-|
|백준|[바이러스](https://www.acmicpc.net/problem/2606)|O|O|-|
|백준|[미로탐색](https://www.acmicpc.net/problem/2178)|O|O|-|
|백준|[단지번호붙이기](https://www.acmicpc.net/problem/2667)|O|O|-|
|백준|[섬의개수](https://www.acmicpc.net/problem/4963)|O|O|-|
|백준|[알파벳](https://www.acmicpc.net/problem/1987)|O|-|-|
|백준|[촌수계산](https://www.acmicpc.net/problem/2644)|O|-|-|
|백준|[적록색약](https://www.acmicpc.net/problem/1260)|O|-|-|
|백준|[벽 부수고 이동하기](https://www.acmicpc.net/problem/1260)|-|-|-|
|백준|[토마토](https://www.acmicpc.net/problem/7569)|O|-|-|
|백준|[숨바꼭질](https://www.acmicpc.net/problem/1697)|O|-|-|
|백준|[스타트링크](https://www.acmicpc.net/problem/5014)|O|-|-|
|백준|[안전영역](https://www.acmicpc.net/problem/2468)|-|-|-|
|백준|[빙산](https://www.acmicpc.net/problem/2573)|-|-|-|
|백준|[맥주 마시면서 걸어가기](https://www.acmicpc.net/problem/9205)|-|-|-|
|백준|[로봇청소기](https://www.acmicpc.net/problem/14503)|-|-|-|
|백준|[연구소](https://www.acmicpc.net/problem/14502)|O|-|-|
|프로그래머스|[전력망을 둘로 나누기](https://school.programmers.co.kr/learn/courses/30/lessons/86971)|O|-|-|

### 바이러스
- DFS, BFS 둘 다 풀 수 있음
- 그래프가 인접리스트로 주어지는 문제
- BFS로 푼 경우 : 인접된 요소들을 탐색하면서 인접된 요소가 없을 경우 끝남
- DFS로 푼 경우 : 하위 노드로 내려가면서, 현재 노드의 주변 노드 순회한다. 되돌아가는 경우를 알기 위해서 인자로 (현재노드, 이전노드)를 필요로한다.

### 미로탐색
- N, M 크기의 미로에서 1은 이동할 수 있는 칸이다. (1,1)에서 출발해서 (N,M)까지 도달할 때 지나야하는 최소 칸 수
- 최소 칸수 -> 최단 거리를 구해야하는 문제이다. (경로에 가중치가 없기 때문에 BFS로 가능)
- 기본적인 BFS 문제
- 방문처리 필요없음 -> 미로 내에서 숫자 누적하면서 이동

### 단지번호붙이기
- 인접행렬 탐색하면서 연결요소의 개수를 구하고, 크기도 같이 구하는 문제
- 결과 조건인 오름차순 출력 확인 잘하기
- 방문 처리를 해야하고 -> 이중 for문으로 그래프 탐색해서 1인 요소 + 방문하지 않은 지점 부터 시작하도록 세팅 필요

### 섬의 개수
- 인접 요소 탐색할 때 상하좌우 + 대각선
- 방문 처리 필요 -> 이중 for문으로 그래프 탐색해서 1인 요소 + 방문하지 않은 지점 부터 시작하도록 세팅 필요

### 토마토
- 익은 토마토만 큐에 담아서 BFS 돌려야함
- 각 칸에 현재 위치를 담은 그래프로 만들고 각 행에서 최대값을 리턴

### 전력망을 둘로 나누기
- 인접리스트로 주어짐
- 각 간선을 한 번씩 다 끊어서 bfs 진행 후, 연결 요소 개수를 확인해서 비교 후 최솟값을 남겨야함

### 연구소
- 완전탐색 + 재귀 + BFS 로 풀어야 가능했음
- 조건을 다 맞추면서 BFS로 최댓값 업데이트
- 벽 세우면서 변경된 그래프로 확인작업이 필요했기 때문에, BFS 내에서 그래프를 deepcopy 함수 사용해서 사용함.