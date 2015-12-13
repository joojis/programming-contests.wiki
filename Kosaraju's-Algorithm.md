참고
---
- https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm

개요
---
방향 그래프에서 강연결 요소를 찾는데 쓰이는 알고리즘이다.


---

아래 규칙에 따라 모든 정점에 순번을 부여한다.

- 번호가 부여되지 않은 임의의 정점을 선택해 DFS를 수행한다.
- DFS 수행 중, 특정 정점에서 탐색이 끝나면 해당 정점에 순번을 부여한다.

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