### @explicitHints true
### @hideIteration true 

# 활동 2 - 눈부신 조명 만들기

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
에이전트가 통로를 따라 앞으로 이동하면서
금 블록에 도달할 때까지 레드스톤 블록 위에
레드스톤 조명을 설치하도록 코드를 작성하세요.

설치에 필요한 레드스톤 조명은
에이전트의 인벤토리에 들어 있습니다.

### ~ tutorialhint
반복문을 사용해 보세요.
