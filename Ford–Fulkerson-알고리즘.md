참고
---
 - https://en.wikipedia.org/wiki/Ford%E2%80%93Fulkerson_algorithm

개요
---
[최대 유량 알고리즘](최대-유량-알고리즘) 항목 참고

설명
---
[잔여 네트워크](잔여-네트워크)에서 출발점에서 도착점으로 가는 경로를 찾아 잔여 네트워크와 최대 유량을 갱신하며, 더 이상 경로를 찾을 수 없을때 알고리즘을 종료한다.

Ford-Fulkerson의 방법은 경로를 찾는 구현에 대해서는 정해지지 않았으며, DFS, BFS를 사용하던 이는 모두 Ford-Fulkerson 방법이라 할 수 있다. Ford-Fulkerson 이후에 발표된 [Edmonds-Karp-알고리즘](Edmonds-Karp-알고리즘)의 경우 탐색 구현이 BFS로 정해져 있다. 때문에 일부는 Ford-Fulkerson을 DFS 구현, Edmonds-Karp를 BFS 구현으로 오해하기도 하는 것으로 보인다.

시간복잡도
---
### DFS - O(Ef)
f는 최대 유량을 단위유량으로 나눈 값 쯤 되겠다.
위키피디아 참고 항목의 Integral example을 보면 DFS 구현의 단점을 유실히 보여주는데, 최대 유량이 2000 임에도, 한번의 경로 탐색으로 얻는 유량이 1이어서, 2000번의 반복이 필요하다.

DFS 구현은 간선 용량이 1로 제한되는 [이분매칭](이분매칭)에서는 보다 유용하게 쓰일 수 있다.

### BFS - O(VE^2)
[Edmonds-Karp-알고리즘](Edmonds-Karp-알고리즘) 항목 참고