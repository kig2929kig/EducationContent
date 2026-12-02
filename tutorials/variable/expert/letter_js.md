# 블록으로 글자 출력하기: JavaScript

## Step 1

**mix**라는 채팅 명령을 만들고 **starting_world_position** 변수에 플레이어의 현재 월드 좌표를 저장하세요.

```javascript
player.onChat("mix", function () {
    starting_world_position = player.position()
})
```

## Step 2

``||blocks:print||``를 이용해 **word1**을 잔디 블록으로 **(0, 0, 0)** 위치에서 서쪽 방향으로 출력하세요.

```javascript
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

**starting_world_position**을 초기화하고 **word1**에 문자열 **"rail"**을 저장하세요. 원문은 초기 위치를 (0, 0, 0)으로 설명하며 예제 코드는 별도로 초기화합니다.

```javascript
Let starting_world_position: Position = null
let word1 = ""
word1 = "rail"
```

## Step 4

**mix2**라는 채팅 명령을 만드세요. **word1**을 매끄러운 사암으로 **(0, 0, 0)** 위치에서 서쪽으로 출력하고, **starting_world_position**에 현재 월드 좌표를 저장하세요.

```javascript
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

**mix2**에 **word2**를 보라색 양털로 **(0, 0, 0)** 위치에서 서쪽으로 출력하는 코드를 추가하세요.

```javascript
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

채팅 명령 밖에 **word2** 변수를 만들고 **"road"**를 저장하세요.

```javascript
let starting_world_position: Position = null
let word2 = ""
let word1 = ""
word1 = "rail"
word2 = "road"
```

## Step 7

**mix2**에 **word1**과 **word2**를 연결하여 청금석 블록으로 **(0, 0, 0)** 위치에서 서쪽 방향으로 출력하는 코드를 추가하세요.

```javascript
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

플레이어가 **비행(fly)**할 때 실행되는 이벤트를 만들고 **alphabet** 변수에 **"ABCDEFGHIJKLMNOPQ"**를 저장하세요.

```javascript
player.onTravelled(FLY, function () {
    alphabet = "ABCDEFGHIJKLMNOPQ"
})
```

## Step 9

**RandomLetter**에 **0~12** 사이의 난수를 저장하고 해당 인덱스의 글자를 호박 블록으로 **(-5, 2, 0)** 위치에서 서쪽 방향으로 출력하세요.

```javascript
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

다른 변수들과 동일한 위치에서 **alphabet**을 빈 문자열 **""**로, **RandomLetter**를 **0**으로 초기화하세요. 블록으로 작성할 경우 시작 블록에서 word2 아래에 alphabet, 그 아래에 RandomLetter를 배치합니다.

```javascript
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

```javascript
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

