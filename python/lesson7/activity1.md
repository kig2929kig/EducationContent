### @explicitHints true

# 활동 1 - 물을 막는 벽 만들기

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD) 
while True:
      pass
```

## 1단계
**파트 1:** 에이전트의 앞에 레드스톤 가루가 있을 때
앞으로 이동하도록 코드를 작성하세요.

## 2단계 
**파트 2:** 에이전트가 이동하면서 오른쪽에
높이가 2블록인 벽을 만들도록 코드를 추가하세요.

### ~ tutorialhint
에이전트의 인벤토리에 필요한 블록이 이미 들어 있으므로
블록을 추가로 지급할 필요가 없습니다.

```template
//아래 주석을 알맞은 코드로 바꾸세요.
//블록 감지 조건을 사용하는 while 반복문 작성  |파트 1
//에이전트의 오른쪽에 블록 설치               |파트 2
//에이전트를 위로 이동시키기                  |파트 2
//에이전트의 오른쪽에 블록 설치               |파트 2
//에이전트를 다시 아래로 이동시키기            |파트 2
    agent.move(FORWARD, 1)
//while 반복문 종료
```
