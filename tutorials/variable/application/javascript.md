# 지속 가능한 집 건축하기: JavaScript

## Step 1

코드로 지속 가능한 집을 지어 보세요! 아래 시작 코드를 활용하여 건축을 시작하세요.

```javascript
player.onChat("rl", function () {
    agent.setItem(SANDSTONE, 64, 1)
})
player.onChat("fd", function () {
    agent.move(FORWARD, 3)
})
player.onChat("pd", function () {
    agent.teleportToPlayer()
    agent.setAssist(PLACE_ON_MOVE, true)
})
player.onChat("square", function () {
    for (let index = 0; index < 5; index++) {
        agent.setItem(SANDSTONE, 64, 1)
        agent.teleportToPlayer()
        agent.setAssist(PLACE_ON_MOVE, true)
        agent.move(FORWARD, 3)
        agent.turn(LEFT_TURN)
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.turn(RIGHT_TURN)
            agent.move(FORWARD, 3)
        }
    }
})
```

