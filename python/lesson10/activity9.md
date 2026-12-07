### @explicitHints true
### @hideIteration true 

# 활동 9 - 에이전트의 미로 탈출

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
에이전트가 미로를 통과할 수 있도록 코드를 작성하세요.

색깔이 있는 블록을 에이전트의 이동을 제어하는
방향 버튼으로 사용하세요.

각각의 색깔 블록에 다음 이동 기능을 설정하세요.

- 앞으로 이동
- 왼쪽으로 이동
- 오른쪽으로 이동

플레이어가 색깔 블록 위에 올라서면
에이전트가 해당 방향으로 이동하도록 프로그래밍하세요.

그런 다음 색깔 블록을 이용하여 에이전트를 조작하고,
미로의 출구까지 이동시키세요.

### ~ tutorialhint
계속해서 반복 실행되는 while 무한 반복문을 사용해 보세요.
