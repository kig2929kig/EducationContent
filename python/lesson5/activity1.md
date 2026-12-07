
### @explicitHints true

# 활동 1 - 너무 무거워요!

```python
for i in range(2):
    pass
agent.collect_all()
agent.move(FORWARD, 5)
agent.place(FORWARD)
```

## 1단계
**파트 1:** 에이전트가 상자를 수집하고 **앞으로 6블록** 이동한 후, 상자를 **앞쪽**에 놓도록 코드를 작성하세요.

## 2단계
**파트 2:** 기존 코드를 수정하여 에이전트가 시작 위치로 돌아오도록 하세요.

동일한 작업을 **4번** 반복해야 합니다. 코드의 시작 부분에 `||loops: for||` 반복문을 사용하세요.

상자는 자동으로 쌓입니다.

### ~ tutorialhint
반복문 내부에 포함되는 모든 코드는 키보드의 **Tab** 키를 사용하여 들여쓰기 해야 한다는 점을 기억하세요.
