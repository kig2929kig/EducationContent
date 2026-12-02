# 높이 점프하기: Python

## Step 1

채팅 명령 ``||player:on chat||``을 만들고 이름을 **jump**로 지정하세요.

```python
def on_chat():
    pass
player.on_chat("jump", on_chat)
```

## Step 2

``||player:teleport||``를 사용하여 플레이어를 **(0, 100, 0)** 위치(현재 위치에서 위로 100블록)로 순간 이동시키세요.

```python
def on_chat(): 
    player.teleport(pos(0, 100, 0)) 
player.on_chat("jump", on_chat) 
```

## Step 3

Minecraft 채팅창에 **jump**를 입력하여 실행해 보세요.



## Step 4

**jump** 채팅 명령에 **num1**이라는 숫자 매개변수를 추가하세요.

```python
def on_chat(num1): 
    player.teleport(pos(0, 100, 0)) 
player.on_chat("jump", on_chat) 
```

## Step 5

``||player:teleport||``의 y 좌표 값 **100**을 변수 **num1**로 바꾸세요.

```python
def on_chat(num1):
    player.teleport(pos(0, num1, 0))
player.on_chat("jump", on_chat) 
```

## Step 6

Minecraft 채팅창에 **jump**와 숫자를 함께 입력해 보세요. 예: **jump 50**, **jump 100**.

```python
def on_chat(num1):
    player.teleport(pos(0, 100, 0))
player.on_chat("jump", on_chat)
```

