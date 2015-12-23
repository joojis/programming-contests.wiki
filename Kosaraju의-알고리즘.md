참고
---
- https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm

개요
---
방향 그래프에서 강연결 요소를 찾는데 쓰이는 알고리즘이다.

설명
---

아래 규칙을 통해 모든 정점에 순번을 부여한다.

- 순번이 부여되지 않은 임의의 정점을 선택한다.
- 선택된 정점에서 **후위 순회**를 출발하여 순번을 부여한다. 단, 이미 순번이 부여된 정점은 순회에 포함하지 않는다.

DFS는 아래 코드처럼 구현될 수 있다.

```
int isVisited[N];
vector<int> outgoingEdges[N];
int vertexInOrder[N]; // vertexInOrder[k]의 값은 순번 k의 정점 번호이다.
int order = 0;

void dfs(int current)
{
    if (isVisited[current]) {
        return;
    }
    isVisited[current] = true;
    for (int i = 0; i < outgoingEdges[current].length; i++) {
        dfs(outgoingEdges[current][i]);
    }
    vertexInOrder[order++] = current;
}
```

> SCC 알고리즘의 시간복잡도는 선형이므로 보통 문제로 나올 경우 N이 크기 때문에 재귀함수로 구현할 경우 스택오버플로우가 발생할 가능성이 높으므로 주의해야 한다.

모든 정점에 순번 부여하였으면
- 순번이 가장 큰 정점을 골라 간선을 역방향으로 두어 탐색한다.
- 역방향 간선으로 탐색 가능한 정점은 출발 정점인 순번이 가장 큰 정점과 순환 관계이며 이는 강연결 요소(의 부분집합)이다.

어째서 순환 관계임을 알 수 있는가?

- 순번이 가장 크다는 것은 마지막으로 후위 순회한 트리에서 루트라는 것을 의미한다.
- 역방향 간선이 있다는 것은 자신의 자손으로부터 오는 간선일 수 밖에 없다.

첫번째 강연결 요소를 찾았으면, 강연결 요소로 판단된 정점은 이후 역방향 간선 탐색에서 완전히 배제한다.
그 다음으로 순번이 큰 정점을 찾아 마찬가지로 역방향 간선으로 탐색한다.

모든 정점에 대해 강연결 요소가 판단될 때까지 반복한다.