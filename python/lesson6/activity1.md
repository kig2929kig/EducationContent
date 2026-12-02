### @explicitHints true

# 활동 1 - 멈추고 이동하기

```python
loops.pause(2000)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
agent.detect(AgentDetection.BLOCK, FORWARD)
```

## 1단계
**파트 1:** 에이전트의 왼쪽에 블록이 **있을 때만** 
이동하도록 코드를 작성하세요.

조건식에는 `||agent: agent detect||` 명령어를 사용하세요.

```python
agent.detect(AgentDetection.BLOCK, LEFT)
```

## 2단계
**파트 2:** 에이전트의 왼쪽에 블록이 **없을 때** 
이동하도록 코드를 수정하세요.

조건식 앞에 **not(논리 부정)** 연산자를 추가하세요.

## 3단계
**파트 3:** 마지막 금 블록에 도달할 수 있도록 
`||loops:pause||` 명령어 실행 후 
에이전트가 다시 이동하도록 코드를 작성하세요.

### ~ tutorialhint
**1000**밀리초(ms)는 **1**초입니다.

```template
//아래 주석을 알맞은 코드로 바꾸세요.
//7번 반복하는 for 반복문 작성                 |파트 1
//아래 조건식에 NOT 연산자 추가               |파트 2
//블록 감지 조건을 사용하는 if 조건문 작성     |파트 1
//에이전트를 앞으로 이동시키기                 |파트 1
//블록 감지 조건을 사용하는 if 조건문 작성     |파트 3
loops.pause(2000)
//에이전트를 앞으로 이동시키기                 |파트 3
//반복문 종료
```
