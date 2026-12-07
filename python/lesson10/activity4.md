### @explicitHints true
### @hideIteration true 

# 활동 4 - 봄이 찾아왔어요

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
for index in range(10):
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
코딩 창에는 정상적으로 실행되지 않는 코드가
미리 작성되어 있습니다.

먼저 각 줄의 시작과 끝에 있는
작은따옴표(**'**)를 삭제하세요.

이 코드는 에이전트가 해당 구역을 한 줄씩 이동하면서
모든 잔디 블록에 꽃을 심도록 만들어진 코드입니다.

조건문을 추가하고, 메인 반복문의 오류를 찾아 수정하여
프로그램을 완성해 보세요.

```template
'for index in range(4):'
'    for index2 in range(8):'
'        if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:'
'            agent.place(DOWN)'
'        agent.move(FORWARD, 1)'
'    agent.turn(RIGHT_TURN)'
'    agent.move(FORWARD, 1)'
'    agent.turn(RIGHT_TURN)'
'    for index3 in range(8):'
'        if True:'
'            agent.place(DOWN)'
'        agent.move(FORWARD, 1)'
'    agent.turn(LEFT_TURN)'
'    agent.move(FORWARD, 1)'
'    agent.turn(LEFT_TURN)'
```
