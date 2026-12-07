### @explicitHints true
### @hideIteration true 

# 활동 8 - 다이아몬드 찾기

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
먼저 각 줄의 시작과 끝에 있는
작은따옴표(**'**)를 삭제하세요.

에이전트가 금 블록을 향해 이동하면서
지나가는 다이아몬드 블록의 개수를 세도록
코드를 완성하세요.

에이전트가 금 블록에 도착하면,
지나온 다이아몬드 블록의 개수만큼
자신의 앞에 다이아몬드 블록을 하나씩 설치하도록 하세요.

설치된 다이아몬드 블록은 피스톤에 의해
자동으로 위로 쌓이게 됩니다.

```template
'diamond = 0'
'for index in range(11):'
'    agent.move(FORWARD, 1)'
'for index2 in range(diamond):'
'    agent.place(FORWARD)'
'    loops.pause(500)'
```
