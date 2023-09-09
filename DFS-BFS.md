### 문제풀이방법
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

### 바이러스
- DFS, BFS 둘 다 풀 수 있음
- 그래프가 인접리스트로 주어지는 문제
- BFS로 푼 경우 : 인접된 요소들을 탐색하면서 인접된 요소가 없을 경우 끝남
- DFS로 푼 경우 : 하위 노드로 내려가면서, 현재 노드의 주변 노드 순회한다. 되돌아가는 경우를 알기 위해서 인자로 (현재노드, 이전노드)를 필요로한다.

### 미로탐색


