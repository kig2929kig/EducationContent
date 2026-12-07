### @explicitHints true
### @hideIteration true 

# 활동 5 - 한 줄씩 이동하기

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
에이전트가 방향을 회전하지 않고 옆으로 이동하면서
해당 구역의 모든 블록을 한 줄씩 지나가도록
코드를 작성해 보세요.
