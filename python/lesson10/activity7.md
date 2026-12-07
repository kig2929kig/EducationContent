### @explicitHints true
### @hideIteration true 

# 활동 7 - 호박일까, 수박일까?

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
에이전트가 앞으로 이동하면서 수박 블록만 파괴하고,
호박 블록은 그대로 남겨 두도록 코드를 작성하세요.

에이전트가 마지막 금 블록에 도달할 때까지
이 작업을 수행하도록 프로그래밍하세요.
