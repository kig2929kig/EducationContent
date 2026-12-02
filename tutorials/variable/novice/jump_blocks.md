# 높이 점프하기: 블록

## Step 1

기존 ``||player:on chat||`` 블록의 이름을 **jump**로 바꾸세요.

```blocks
player.onChat("jump", function () { 
}) 
```

## Step 2

**jump** 채팅 명령 안에 ``||player:player teleport to||`` 블록을 넣고 y 좌표에 **100**을 입력하세요.

```blocks
player.onChat("jump", function () { 
   player.teleport(pos(0,100,0))  
}) 
```

## Step 3

Minecraft 채팅창에 **jump**를 입력하여 실행해 보세요.



## Step 4

**jump** 채팅 명령 블록의 (+) 버튼을 눌러 **num1**이라는 매개변수를 만드세요.

```blocks
player.onChat("jump", function (num1) {
    player.teleport(pos(0, 100, 0))
})
```

## Step 5

변수 **num1**을 순간 이동 블록의 y 좌표에 끌어다 놓으세요.

```blocks
player.onChat("jump", function (num1) {
    player.teleport(pos(0, num1, 0))
})
```

## Step 6

Minecraft 채팅창에 **jump**와 숫자를 함께 입력해 보세요. 예: **jump 50**, **jump 100**.

```blocks
player.onChat("jump", function (num1) {
    player.teleport(pos(0, num1, 0))
})
```

