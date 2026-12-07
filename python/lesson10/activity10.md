### @explicitHints true
### @hideIteration true 

# 활동 10 - 리스트를 정리해 볼까요?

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
여러 종류의 블록 이름이 저장된 리스트가 제공되어 있습니다.

먼저 각 줄의 시작과 끝에 있는 작은따옴표(**'**)를
삭제하세요.

에이전트가 서 있어야 할 블록의 종류를 찾기 위해
리스트를 알파벳 순서로 **정렬(sort)**하고,
리스트에서 **두 번째** 블록을 확인하세요.

해당 블록 위에 올라서서 버튼을 누르면
에이전트가 그 위치로 순간 이동합니다.

다음으로 플레이어가 서 있어야 할 블록의 종류를 찾으세요.

리스트의 순서를 **뒤집고(reverse)**,
리스트에서 **네 번째** 블록을 **제거(pop)**하세요.

그런 다음 리스트에서 **여섯 번째** 블록을 확인하고,
해당 블록 위에 올라서세요.

```template
'block_list = ["DIAMOND", "ICE", "EMERALD", "STONE", "WOOD", "GOLD", "QUARTZ"]'
```
