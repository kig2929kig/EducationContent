### @explicitHints true
### @hideIteration true 

# 활동 3 - 장애물 통과하기

```python
agent.detect(AgentDetection.BLOCK, FORWARD) 
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## 1단계
에이전트가 이동 경로에 무작위로 배치된 블록을 감지하고,
장애물을 피하면서 이동하도록 코드를 작성하세요.

이를 위해 `||logic:if else||` 조건문을 사용하고,
**if**와 **else** 사이에 **elif** 조건문을 추가하세요.

**if** 조건식에서는 두 개의 `||agent:agent detect||` 명령어를
사용하고, 두 조건 사이에 **and not** 연산자를 넣으세요.

**elif** 조건식에서는 두 개의 `||agent:agent detect||` 명령어를
사용하고, 두 조건 사이에 **and** 연산자를 넣으세요.

다음은 두 조건을 **and not** 연산자로 연결한 예시입니다.

```python
agent.detect(AgentDetection.BLOCK, DIRECTION) and not agent.detect(AgentDetection.BLOCK, DIRECTION)
```

### ~ tutorialhint 
두 개 이상의 조건을 함께 사용할 때는
**and** 또는 **and not** 연산자를 사용하여
여러 상태를 동시에 확인할 수 있습니다.

```template
//아래 주석을 알맞은 코드로 바꾸세요.
//23번 반복하는 for 반복문 작성
//두 개의 블록 감지 명령어를 and not 연산자로 연결한 if 조건문 작성
agent.move(LEFT, 1)
//두 개의 블록 감지 명령어를 and 연산자로 연결한 elif 조건문 작성
agent.move(RIGHT, 2)
//조건문의 else 부분 작성
agent.move(FORWARD, 1)
//반복문 종료
```
