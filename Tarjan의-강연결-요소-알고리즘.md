참고
---
- https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm

개요
---
방향 그래프에서 강연결 요소를 찾는데 쓰이는 알고리즘이다.

설명
---

아래 규칙을 통해 모든 정점에 순번을 부여한다.

- 순번이 부여되지 않은 임의의 정점을 선택한다.
- 선택된 정점에서 **전위 순회**를 출발하여 순번을 부여한다. 단, 이미 순번이 부여된 정점은 순회에 포함하지 않는다.