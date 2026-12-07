### @explicitHints true
### @hideIteration true 

# 활동 6 - 땅속 깊은 곳의 광물 채굴하기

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
에이전트의 뒤쪽에 있는 다이아몬드 광석을 채굴하고,
채굴한 다이아몬드를 반대편에 있는 수집 구역으로
운반하여 떨어뜨리도록 코드를 작성하세요.

그런 다음 에이전트를 원래 위치로 돌아오게 하세요.

새롭게 나타나는 에메랄드 광석을 채굴하고,
채굴한 에메랄드도 수집 구역으로 운반하여
떨어뜨리도록 코드를 작성하세요.
