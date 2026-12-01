### @explicitHints true

# 활동 2 - 왼쪽일까, 오른쪽일까?

```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## 1단계
**파트 1:** `||logic:if else||` 조건문을 사용하여
에이전트가 표지판에 도착하면 왼쪽으로 회전하고,
앞으로 이동하여 금 블록에 도달하도록 코드를 작성하세요.

조건식에는 `||agent:agent inspect||` 명령어를 사용하고,
검사한 블록의 값을 변수 **left**와 비교하세요.

`||agent:agent inspect||` 명령어는 다음과 같습니다.

```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
```

코드에 미리 정의된 다음 변수를 사용하세요.

- left = BLUE_GLAZED_TERRACOTTA (파란색 유광 테라코타)
- right = PINK_GLAZED_TERRACOTTA (분홍색 유광 테라코타)

### ~ tutorialhint 
두 값이 같은지 비교하려면 **==** 연산자를 사용하세요.

## 2단계
**파트 2:** 에이전트가 왼쪽과 오른쪽으로 회전하면서
마지막 금 블록에 도달할 수 있도록 코드를 수정하세요.

이를 위해 **if**와 **else** 사이에
**elif** 조건문을 추가하세요.

### ~ tutorialhint 
**elif** 조건문에서 `||agent:agent inspect||` 명령어를
사용하여 검사한 블록의 값을 변수 **right**와 비교하세요.

```template
left = BLUE_GLAZED_TERRACOTTA
right = PINK_GLAZED_TERRACOTTA
//아래 주석을 알맞은 코드로 바꾸세요.
//아래 반복문의 반복 횟수를 9에서 21로 변경        |파트 2
//9번 반복하는 for 반복문 작성                  |파트 1
//블록 검사 조건을 사용하는 if else 조건문 작성   |파트 1
agent.turn(LEFT_TURN)
//블록 검사 조건을 사용하는 elif 조건문 작성       |파트 2
//에이전트를 오른쪽으로 회전시키기                |파트 2
//if else 조건문의 else 부분 작성               |파트 1
//에이전트를 앞으로 이동시키기                   |파트 1
//반복문 종료                                 |파트 1
```
