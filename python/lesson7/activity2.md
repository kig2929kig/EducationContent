### @explicitHints true
### @hideIteration true 

# 활동 2 - 방화벽 만들기

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD) 
while True:
      pass
```

## 1단계
에이전트의 앞에 레드스톤 가루가 있을 때
앞으로 이동하도록 코드를 작성하세요.

에이전트는 앞으로 이동하면서 왼쪽에
높이가 1블록인 방화벽을 만들어야 합니다.

지형의 높이가 달라지는 곳에 도달하면
에이전트가 위로 이동하여 계속해서
방화벽을 만들도록 코드를 작성하세요.

```template
//아래 주석을 알맞은 코드로 바꾸세요.
//레드스톤 감지 조건을 사용하는 첫 번째 while 반복문 작성
//블록 감지 조건을 사용하는 두 번째 while 반복문 작성
agent.place(LEFT)
//에이전트를 위로 이동시키기
//에이전트의 왼쪽에 블록 설치
//에이전트를 앞으로 이동시키기
//두 번째 while 반복문 종료
//에이전트의 왼쪽에 블록 설치
//에이전트를 앞으로 이동시키기
//첫 번째 while 반복문 종료
```
