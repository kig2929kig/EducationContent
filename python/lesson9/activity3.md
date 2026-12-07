### @explicitHints true

# 다이아몬드일까, 흙일까?

```python
agent.move(FORWARD, 5)
pos(0, 0, 0)
player.say("완료")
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
elif True:
    pass
else: 
    pass
while True:
    pass
```

## 1단계
코드를 사용하여 주어진 네 개의 계산 문제를 해결하세요.

계산 결과에 따라 다이아몬드 블록 또는 흙 블록을
설치하여 에이전트가 금 블록에 도달하도록 하세요.

- 계산 결과가 **1**이면 **다이아몬드 블록**을 설치하세요.
- 계산 결과가 **0**이면 **흙 블록**을 설치하세요.
