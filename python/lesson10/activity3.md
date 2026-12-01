### @explicitHints true
### @hideIteration true 

# 다이아몬드일까, 흙일까?

```python
agent.move(FORWARD, 5)
pos(0, 0, 0)
player.say("Finished")
agent.place(LEFT)
agent.inspect(AgentInspection.BLOCK, DOWN) 
agent.turn(RIGHT_TURN)
agent.destroy(BACK)
agent.drop_all(FORWARD)
agent.collect_all()
loops.pause(500)
for i in range(10):
    pass
if True: 
    pass
else: 
    pass
elif:
    pass
while True:
    pass
```

## 1단계
코드를 작성하여 아래의 네 가지 수식을 계산하세요.

계산 결과에 따라 상자에서 다이아몬드 블록 또는
흙 블록을 꺼내 설치하여 에이전트가
금 블록에 도달할 수 있도록 하세요.

왼쪽부터 순서대로 계산 결과에 맞는 블록을 설치하세요.

- 계산 결과가 **1**이면 **다이아몬드 블록**을 설치하세요.
- 계산 결과가 **0**이면 **흙 블록**을 설치하세요.

```python
1. 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
2. 64 / 4 + 64 / 64 - 128 / 8 - 1
3. 19283746 / 19283746 - 1 + 1000 / 100 - 9
4. 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```

```template
//다음 수식을 계산하세요: 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
//
//다음 수식을 계산하세요: 64 / 4 + 64 / 64 - 128 / 8 - 1
//
//다음 수식을 계산하세요: 19283746 / 19283746 - 1 + 1000 / 100 - 9
//
//다음 수식을 계산하세요: 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```
