### @explicitHints true

# 에이전트 인베이더 - 슈팅 게임 만들기

```python
pos(0, 0, 0)
mobs.spawn(FIREWORKS_ROCKET, agent.get_position())
blocks.place()
blocks.test_for_block(GRASS, pos(0, 0, 0))
positions.add(pos(0, 0, 0), pos(0, 0, 0))
pos(0, 0, 0)
loops.pause(100)
agent.move(FORWARD, 5)
agent.get_position()
gameplay.title(mobs.target(NEAREST_PLAYER), "축하합니다!", "승리했습니다!")
mobs.target(NEAREST_PLAYER)
player.say("안녕하세요")
if True: 
    pass
else: 
    pass
elif:
    pass
while True:
    pass
```

## 1단계
**활동 1 - 게임 조작 시스템 만들기**

게임 컨트롤러에는 두 개의 버튼이 있습니다.

- 파란색 버튼: 에이전트를 왼쪽으로 이동
- 빨간색 버튼: 에이전트를 오른쪽으로 이동

플레이어가 빨간색 또는 파란색 블록 위에 올라서면
에이전트가 해당 방향으로 이동하도록 코드를 작성하세요.

아래의 블록 검사 명령어를 사용하면
특정 위치에 원하는 블록이 있는지 확인할 수 있습니다.

```python
blocks.test_for_block(BLOCK_NAME, pos(0, 0, 0))
```

### ~ tutorialhint
`||loops:while||` 반복문의 조건을 **True**로 설정하면
반복문 내부의 코드가 계속해서 실행됩니다.

코딩 창에 미리 제공된 코드를 삭제하지 마세요.

## 2단계
**활동 2 - 발사 시스템 만들기**

**파트 1:** 에이전트가 위쪽에 있는 금 블록을
공격할 수 있도록 새로운 함수를 작성하세요.

`||mobs: mob spawn||` 명령어와
**FIREWORKS_ROCKET**을 사용하여 폭죽 로켓을 발사하세요.

공격에 성공한 금 블록은 사라지도록
**AIR(공기)** 블록으로 교체해야 합니다.

`||agent: agent position||` 명령어를 사용하여
에이전트의 현재 위치를 가져오세요.

좌표를 더하는 명령어 안에
`||agent: agent position||` 명령어를 사용하여
**AIR** 블록을 설치할 위치를 계산하세요.

두 명령어를 함께 사용하는 예시는 다음과 같습니다.

```python 
positions.add(agent.get_position(), pos(0, 0, 0))
```

## 3단계
**파트 2:** 에이전트가 두 번째 줄에 있는 금 블록도
공격할 수 있도록 코드를 추가하세요.

이를 위해 `||logic: elif||` 조건문을 추가하세요.

## 4단계
**활동 3 - 점수 시스템 만들기**

미리 제공된 코드에는 `||variables:score||`라는
점수 변수가 있습니다.

에이전트가 금 블록을 하나씩 공격할 때마다
점수 변수의 값을 **1씩 증가**시키세요.

`while` 반복문의 조건을 수정하여
`||variables:score||`의 값이 **15 이하**일 때만
반복하도록 설정하세요.

`||gameplay:show title||` 명령어를 사용하여
게임 시작과 종료 시 화면에 안내 메시지를 표시하세요.

다음 명령어를 사용하여 `||variable:score||` 변수를
전역 변수로 선언하세요.

```
global score 
```

### ~ tutorialhint
**<=**는 **작거나 같다(이하)**라는 의미입니다.

```template
//아래에 함수를 작성하세요.
//두 번째 함수 정의하기                                           |활동 2 파트 1
//score 변수를 전역 변수로 선언하기                              |활동 3
//에이전트 위치에서 위로 2칸 떨어진 블록을 검사하는 if 조건문 작성  |활동 2 파트 1
//에이전트의 위치에서 폭죽 로켓 생성하기                           |활동 2 파트 1
//100ms 동안 대기하기                                            |활동 2 파트 1
//에이전트 위치에서 위로 2칸 떨어진 곳에 AIR 블록 설치하기          |활동 2 파트 1
//score 변수의 값을 1 증가시키기                                 |활동 3
//에이전트 위치에서 위로 3칸 떨어진 블록을 검사하는 elif 조건문 작성 |활동 2 파트 2
//에이전트의 위치에서 폭죽 로켓 생성하기                           |활동 2 파트 2
//100ms 동안 대기하기                                            |활동 2 파트 2
//에이전트 위치에서 위로 3칸 떨어진 곳에 AIR 블록 설치하기          |활동 2 파트 2
//score 변수의 값을 1 증가시키기                                 |활동 3
//함수의 역할을 설명하는 주석 작성                                |활동 1
//함수 정의하기                                                 |활동 1
//하늘색 콘크리트(LIGHT_BLUE_CONCRETE)를 검사하는 if 조건문 작성    |활동 1
//에이전트를 오른쪽으로 이동시키기                                |활동 1
//빨간색 콘크리트(RED_CONCRETE)를 검사하는 elif 조건문 작성         |활동 1
//에이전트를 왼쪽으로 이동시키기                                  |활동 1
//아래 주석을 알맞은 코드로 바꾸세요.
score = 0
//gameplay title 명령어를 사용하여 게임 시작 화면 표시하기         |활동 3
//score가 15 이하일 때만 반복하도록 while 조건 수정하기            |활동 3
//조건이 True인 while 반복문 작성                                |활동 1
//첫 번째 함수 호출하기                                          |활동 1
//두 번째 함수 호출하기                                          |활동 2 파트 1
//gameplay title 명령어를 사용하여 게임 종료 화면 표시하기         |활동 3
//에이전트의 위치에 번개 생성하기                                 |활동 3
if score > 15
player.execute("scoreboard players set @p score 15")
```
