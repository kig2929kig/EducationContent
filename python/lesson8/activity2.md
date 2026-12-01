### @explicitHints true

# 활동 2 - 바위 제거하기

```python
agent.destroy(FORWARD)
agent.place(RIGHT)
agent.collect_all()
agent.move(FORWARD, 5)
agent.till(BACK)
for i in range(4):
      pass
if agent.inspect(AgentInspection.BLOCK, FORWARD) == GRASS:
    pass
else: 
    pass
```

## 1단계
**파트 1:** 에이전트가 앞으로 이동하면서
이동 경로에 있는 모든 **돌(STONE)** 블록을
파괴하고 수집하도록 코드를 작성하세요.

### ~ tutorialhint
에이전트의 블록 검사 조건식 구조는 다음과 같습니다.

```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

## 2단계 
**파트 2:** 에이전트가 **잔디(GRASS)** 블록의 땅을
경작하고 묘목을 심도록 코드를 추가하세요.

### ~ tutorialhint
에이전트의 블록 검사 조건식 구조는 다음과 같습니다.

```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

```template
//아래에 함수를 작성하세요.
//함수의 역할을 설명하는 주석 작성                    |파트 1
//첫 번째 함수 정의하기                              |파트 1
//에이전트의 앞에 있는 블록 파괴하기                  |파트 1
    agent.move(FORWARD, 1)
//함수의 역할을 설명하는 주석 작성                           |파트 2
//두 번째 함수 정의하기                                     |파트 2
//에이전트를 앞으로 이동시키기                              |파트 2
//에이전트의 뒤쪽 땅 경작하기                               |파트 2
//에이전트의 뒤쪽에 묘목 심기                               |파트 2
//아래 주석을 알맞은 코드로 바꾸세요.
//12번 반복하는 for 반복문 작성                      |파트 1
//STONE 블록 검사 조건을 사용하는 if else 조건문 작성 |파트 1
//바위를 제거하는 함수 호출하기                      |파트 1
//GRASS 블록 검사 조건을 사용하는 elif 조건문 작성          |파트 2
//나무를 심는 함수 호출하기                                 |파트 2
//if else 조건문의 else 부분 작성                   |파트 1
//에이전트를 앞으로 이동시키기                       |파트 1
```
