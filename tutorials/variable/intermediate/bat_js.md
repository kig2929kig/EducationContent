# 박쥐 동굴: JavaScript

## Step 1

채팅 명령 ``||player:on chat||``을 만들고 이름을 **cave**로 지정하세요.

```javascript
player.onChat("cave", function () {
})
```

## Step 2

``||player:say||``로 **"Dig a cave"**라는 메시지를 출력하세요.

```javascript
player.onChat("cave", function () {
    player.say("Dig a cave")
})
```

## Step 3

게임 시간을 **낮(day)**으로 설정하세요.

```javascript
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
})
```

## Step 4

``||blocks:fill with||``를 사용해 **(-1, 0, -1)**부터 **(1, 2, 1)**까지의 영역을 **공기(AIR)** 블록으로 교체하세요.

```javascript
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
    blocks.fill(
    AIR,
    pos(-1, 0, -1),
    pos(1, 2, 1),
    FillOperation.Replace
    )
})
```

## Step 5

블록 채우기 작업을 **50번** 반복하세요.

```javascript
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
    for (let index = 0; index < 50; index++) {
        blocks.fill(
        AIR,
        pos(-1, 0, -1),
        pos(1, 2, 1),
        FillOperation.Replace
        )
    }
})
```

## Step 6

**bat_cave** 변수를 만들고 플레이어의 현재 월드 좌표를 저장하세요. 예제 코드에서는 **batcave**라는 이름을 사용합니다.

```javascript
let batcave: Position = null
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
    for (let index = 0; index < 50; index++) {
        blocks.fill(
        AIR,
        pos(-1, 0, -1),
        pos(1, 2, 1),
        FillOperation.Replace
        )
    }
    batcave = player.position()
})
```

## Step 7

``||player:say||``를 이용해 박쥐가 나타나기까지 10초 남았다는 메시지를 출력하세요.

```javascript
player.say("You have 10 seconds to get out before the bats arrive.")
```

## Step 8

``||loops:pause||``로 **10초(10,000ms)** 동안 대기하세요.

```javascript
player.say("You have 10 seconds to get out before the bats arrive.")
    loops.pause(10000)
player.on_chat("cave", on_chat)
```

## Step 9

대기가 끝나면 박쥐를 조심하라는 메시지를 출력하세요.

```spy
loops.pause(10000)
    player.say("Watch out for bats!")
player.on_chat("cave", on_chat)
```

## Step 10

게임 시간을 **해질녘(dusk)**으로 설정하세요.

```javascript
gameplay.timeSet(gameplay.time(DUSK))
```

## Step 11

``||mobs:spawn||``을 사용하여 저장한 동굴 좌표에 박쥐를 소환하세요.

```javascript
mobs.spawn(BAT, batcave)
```

## Step 12

박쥐 소환을 **200번** 반복하세요.

```javascript
for (let index = 0; index < 200; index++) {
        mobs.spawn(BAT, batcave)
    }
```

## Step 13

Minecraft 채팅창에 **cave**를 입력하여 전체 코드를 실행해 보세요.

```javascript
let batcave: Position = null
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
    for (let index = 0; index < 50; index++) {
        blocks.fill(
        AIR,
        pos(-1, 0, -1),
        pos(1, 2, 1),
        FillOperation.Replace
        )
    }
    batcave = player.position()
    player.say("You have 10 seconds to get out before the bats arrive.")
    loops.pause(10000)
    player.say("Watch out for bats!")
    gameplay.timeSet(gameplay.time(DUSK))
    for (let index = 0; index < 200; index++) {
        mobs.spawn(BAT, batcave)
    }
})
```

