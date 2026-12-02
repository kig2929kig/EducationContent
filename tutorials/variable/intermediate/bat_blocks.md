# 박쥐 동굴: 블록

## Step 1

기존 ``||player:on chat||`` 블록의 이름을 **cave**로 변경하세요.

```blocks
player.onChat("cave", function () {
})
```

## Step 2

``||player:player say||`` 블록에 **"Dig a cave"**를 입력하고 채팅 명령 안에 넣으세요.

```blocks
player.onChat("cave", function () {
    player.say("Dig a cave")
})
```

## Step 3

``||gameplay:time set||`` 블록을 **낮(day)**으로 설정하고 메시지 출력 아래에 배치하세요.

```blocks
player.onChat("cave", function () {
    player.say("Dig a cave")
    gameplay.timeSet(gameplay.time(DAY))
})
```

## Step 4

``||blocks:fill with||``를 사용해 **(-1, 0, -1)**부터 **(1, 2, 1)**까지의 영역을 **공기(AIR)** 블록으로 교체하세요.

```blocks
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

``||loops:repeat||``를 **50번**으로 설정하세요. 공기 블록 채우기를 반복문 안에 넣고, 시간 설정 아래에 배치하세요.

```blocks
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

``||variables:set variable||``로 동굴 위치를 저장할 변수를 만드세요. ``||player:player world position||``을 변수에 넣고 50회 반복문 아래에 배치하세요. 예제의 변수명은 **batcave**입니다.

```blocks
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

``||player:say||``로 박쥐가 나타나기까지 10초 남았다는 메시지를 출력하고 위치 변수 설정 아래에 배치하세요.

```blocks
player.say("You have 10 seconds to get out before the bats arrive.")
```

## Step 8

``||loops:pause||``를 **10초(10,000ms)**로 설정하여 채팅 명령 끝에 배치하세요.

```blocks
player.say("You have 10 seconds to get out before the bats arrive.")
    loops.pause(10000)
player.on_chat("cave", on_chat)
```

## Step 9

``||player:player say||``로 박쥐를 조심하라는 메시지를 출력하세요. 대기 블록 아래에 배치합니다.

```blocks
loops.pause(10000)
    player.say("Watch out for bats!")
player.on_chat("cave", on_chat)
```

## Step 10

3단계의 시간 설정 블록을 복제해 **해질녘(dusk)**으로 설정하고 끝에 배치하세요.

```blocks
gameplay.timeSet(gameplay.time(DUSK))
```

## Step 11

``||mobs:spawn animal||``에서 **박쥐**를 선택하고 동굴 위치 변수를 지정하세요.

```blocks
mobs.spawn(BAT, batcave)
```

## Step 12

``||loops:repeat||``를 **200번**으로 설정하고 박쥐 소환 블록을 넣으세요. 해질녘 설정 아래에 배치하세요.

```blocks
for (let index = 0; index < 200; index++) {
        mobs.spawn(BAT, batcave)
    }
```

## Step 13

Minecraft 채팅창에 **cave**를 입력하여 전체 코드를 실행해 보세요.

```blocks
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

