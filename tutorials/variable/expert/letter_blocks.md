# 블록으로 글자 출력하기: 블록

## Step 1

``||player:on chat||`` 블록을 만들고 **mix**로 지정하세요. **starting_world_position** 변수를 만들어 ``||player:player world position||``을 저장하세요.

```blocks
player.onChat("mix", function () {
    starting_world_position = player.position()
})
```

## Step 2

``||blocks:print||``를 이용해 **word1**을 잔디 블록으로 **(0, 0, 0)** 위치에서 서쪽 방향으로 출력하세요.

```blocks
player.onChat("mix", function () {
    starting_world_position = player.position()
    blocks.print(
    word1,
    GRASS,
    pos(0, 0, 0),
    WEST
    )
})
```

## Step 3

``||loops:on start||``에 **word1** 변수를 추가하고 **"rail"**을 저장하세요. **starting_world_position**도 초기화하세요. 원문은 (0, 0, 0)을 제시하며 예제는 null로 초기화합니다.

```blocks
Let starting_world_position: Position = null
let word1 = ""
word1 = "rail"
```

## Step 4

``||player:on chat||`` 블록을 만들고 **mix2**로 지정하세요. **starting_world_position**에 플레이어의 현재 위치를 저장하는 블록과 **word1**을 매끄러운 사암으로 **(0, 0, 0)**에서 서쪽으로 출력하는 ``||blocks:print||``를 추가하세요.

```blocks
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
```

## Step 5

``||blocks:print||``를 추가하고 **word2**를 보라색 양털로 **(0, 0, 0)**에서 서쪽으로 출력하세요. word1 출력 아래에 배치하세요.

```blocks
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
      starting_world_position = player.position()
})
```

## Step 6

``||loops:on start||``에 **word2**를 추가하고 **"road"**를 저장하세요. word1 설정 아래에 배치하세요.

```blocks
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

## Step 7

``||text:join||``으로 **word1**과 **word2**를 연결한 뒤 ``||blocks:print||``로 청금석 블록을 사용해 **(0, 0, 0)**에서 서쪽으로 출력하세요. mix2의 word2 출력 아래에 넣으세요.

```blocks
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    "" + word1 + word2,
    LAPIS_LAZULI_BLOCK,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
```

## Step 8

``||player:on player walk||``를 **fly**로 바꾸고, **alphabet**에 **"ABCDEFGHIJKLMNOPQ"**를 저장하는 블록을 넣으세요.

```blocks
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
})
```

## Step 9

**RandomLetter** 변수를 만들고 ``||math:pick random||`` 범위를 **0~12**로 설정해 변수에 넣으세요. 예제처럼 호박 블록으로 해당 글자를 출력합니다.

```blocks
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
    RandomLetter = Math.randomRange(0, 12)
    blocks.print(
    alphabet.charAt(RandomLetter),
    PUMPKIN,
    pos(-5, 2, 0),
    WEST
    )
})
```

## Step 10

**alphabet**과 **RandomLetter**를 다른 변수들과 같은 위치에서 초기화하세요.

```blocks
let RandomLetter = 0
let alphabet = ""
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

## Step 11

Minecraft에서 작성한 모든 코드를 실행해 보세요.

```blocks
player.onChat("mix", function () {
    starting_world_position = player.position()
    blocks.print(
    word1,
    GRASS,
    pos(0, 0, 0),
    WEST
    )
})
player.onChat("mix2", function () {
    blocks.print(
    word1,
    SMOOTH_SANDSTONE,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    word2,
    PURPLE_WOOL,
    pos(0, 0, 0),
    WEST
    )
    blocks.print(
    "" + word1 + word2,
    LAPIS_LAZULI_BLOCK,
    pos(0, 0, 0),
    WEST
    )
    starting_world_position = player.position()
})
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
    RandomLetter = Math.randomRange(0, 12)
    blocks.print(
    alphabet.charAt(RandomLetter),
    PUMPKIN,
    pos(-5, 2, 0),
    WEST
    )
})
let RandomLetter = 0
let alphabet = ""
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

