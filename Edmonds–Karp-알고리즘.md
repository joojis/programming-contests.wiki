참고
---
- https://en.wikipedia.org/wiki/Edmonds%E2%80%93Karp_algorithm

개요
---
[최대 유량 알고리즘](최대-유량-알고리즘) 항목 참고

설명
---
[잔여 네트워크](잔여-네트워크)에서 출발점에서 도착점으로 가는 경로를 BFS로 찾아 잔여 네트워크와 최대 유량을 갱신하며, 더 이상 경로를 찾을 수 없을때 알고리즘을 종료한다.

[Ford-Fulkerson의 방법](Ford-Fulkerson-알고리즘)에서 경로 탐색을 BFS로 하는 구현을 Edmonds-Karp 알고리즘이라 할 수 있다.

시간복잡도
---
### BFS - O(VE^2)
작성 필요