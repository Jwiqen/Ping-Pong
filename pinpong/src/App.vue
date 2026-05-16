<script setup>
import { ref } from 'vue'

const arenaWidth = 800
const arenaHeight = 400

const leftScore = ref(0)
const rightScore = ref(0)

const isActive = ref(false)
let gameTimer = null

const RACKET_WIDTH = 10
const RACKET_HEIGHT = 80
const RACKET_MOVE_STEP = 5

const leftRacketY = ref(arenaHeight / 2 - RACKET_HEIGHT / 2)
const rightRacketY = ref(arenaHeight / 2 - RACKET_HEIGHT / 2)

const SPHERE_SIZE = 16
const SPHERE_BASE_SPEED = 5

const sphereX = ref(arenaWidth / 2 - SPHERE_SIZE / 2)
const sphereY = ref(arenaHeight / 2 - SPHERE_SIZE / 2)
const sphereSpeedX = ref(SPHERE_BASE_SPEED)
const sphereSpeedY = ref(SPHERE_BASE_SPEED)

const keyW = ref(false)
const keyS = ref(false)
const keyUp = ref(false)
const keyDown = ref(false)

function moveSphere() {
  if (!isActive.value) return

  sphereX.value += sphereSpeedX.value
  sphereY.value += sphereSpeedY.value
}

function checkCollision() {
  if (sphereY.value <= 0) {
    sphereY.value = 0
    sphereSpeedY.value = -sphereSpeedY.value
  }
  if (sphereY.value + SPHERE_SIZE >= arenaHeight) {
    sphereY.value = arenaHeight - SPHERE_SIZE
    sphereSpeedY.value = -sphereSpeedY.value
  }

  if (sphereX.value <= 30 + RACKET_WIDTH &&
    sphereX.value + SPHERE_SIZE >= 30 &&
    sphereY.value + SPHERE_SIZE >= leftRacketY.value &&
    sphereY.value <= leftRacketY.value + RACKET_HEIGHT) {

    if (sphereX.value <= 30 + RACKET_WIDTH) {
      sphereX.value = 30 + RACKET_WIDTH
    }

    sphereSpeedX.value = -sphereSpeedX.value
  }

  if (sphereX.value + SPHERE_SIZE >= arenaWidth - 30 - RACKET_WIDTH &&
    sphereX.value <= arenaWidth - 30 &&
    sphereY.value + SPHERE_SIZE >= rightRacketY.value &&
    sphereY.value <= rightRacketY.value + RACKET_HEIGHT) {

    if (sphereX.value + SPHERE_SIZE >= arenaWidth - 30 - RACKET_WIDTH) {
      sphereX.value = arenaWidth - 30 - RACKET_WIDTH - SPHERE_SIZE
    }

    sphereSpeedX.value = -sphereSpeedX.value
  }
}

function checkScore() {
  if (sphereX.value + SPHERE_SIZE < 0) {
    rightScore.value++
    resetSphere()
  }
  if (sphereX.value > arenaWidth) {
    leftScore.value++
    resetSphere()
  }
}

function resetSphere() {
  sphereX.value = arenaWidth / 2 - SPHERE_SIZE / 2
  sphereY.value = arenaHeight / 2 - SPHERE_SIZE / 2
  sphereSpeedX.value = SPHERE_BASE_SPEED * (Math.random() > 0.5 ? 1 : -1)
  sphereSpeedY.value = SPHERE_BASE_SPEED * (Math.random() - 0.5) * 2
}

function mainLoop() {
  if (keyW.value && isActive.value) {
    leftRacketY.value = Math.max(0, leftRacketY.value - RACKET_MOVE_STEP)
  }
  if (keyS.value && isActive.value) {
    leftRacketY.value = Math.min(arenaHeight - RACKET_HEIGHT, leftRacketY.value + RACKET_MOVE_STEP)
  }
  if (keyUp.value && isActive.value) {
    rightRacketY.value = Math.max(0, rightRacketY.value - RACKET_MOVE_STEP)
  }
  if (keyDown.value && isActive.value) {
    rightRacketY.value = Math.min(arenaHeight - RACKET_HEIGHT, rightRacketY.value + RACKET_MOVE_STEP)
  }

  if (isActive.value) {
    moveSphere()
    checkCollision()
    checkScore()
  }
}

function startGameAction() {
  if (isActive.value) return
  isActive.value = true
  document.getElementById('gameContainer').focus()
}

function pauseGameAction() {
  isActive.value = false
}

function resetGameAction() {
  isActive.value = false
  leftScore.value = 0
  rightScore.value = 0
  leftRacketY.value = arenaHeight / 2 - RACKET_HEIGHT / 2
  rightRacketY.value = arenaHeight / 2 - RACKET_HEIGHT / 2
  resetSphere()
}

gameTimer = setInterval(mainLoop, 16)
</script>

<template>
  <div id="gameContainer" class="game-container" tabindex="0" @keydown.up="keyUp = true" @keyup.up="keyUp = false"
    @keydown.down="keyDown = true" @keyup.down="keyDown = false" @keydown.w="keyW = true" @keyup.w="keyW = false"
    @keydown.ц="keyW = true" @keyup.ц="keyW = false" @keydown.s="keyS = true" @keyup.s="keyS = false"
    @keydown.ы="keyS = true" @keyup.ы="keyS = false">
    <h1>Пинг-понг</h1>

    <div class="score-board">
      <div>Игрок 1 (W/S): {{ leftScore }}</div>
      <div>Игрок 2 (↑/↓): {{ rightScore }}</div>
    </div>

    <div class="game-field">
      <div class="paddle paddle-left" :style="{ top: leftRacketY + 'px' }"></div>
      <div class="paddle paddle-right" :style="{ top: rightRacketY + 'px' }"></div>
      <div class="ball" :style="{ left: sphereX + 'px', top: sphereY + 'px' }"></div>
    </div>

    <div class="controls">
      <button @click="startGameAction">Старт</button>
      <button @click="pauseGameAction">Пауза</button>
      <button @click="resetGameAction">Сброс</button>
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: #f0f0f0;
  padding: 20px;
  outline: none;
  overflow: hidden;
}

.game-container:focus {
  outline: none;
}

h1 {
  color: black;
  margin-bottom: 15px;
  font-size: 24px;
}

.score-board {
  display: flex;
  gap: 50px;
  margin-bottom: 15px;
  font-size: 18px;
  font-weight: bold;
  color: black;
}

.game-field {
  position: relative;
  width: 800px;
  height: 400px;
  background: white;
  border: 3px solid black;
  overflow: hidden;
}

.paddle {
  position: absolute;
  width: 10px;
  height: 80px;
  background: black;
}

.paddle-left {
  left: 20px;
}

.paddle-right {
  right: 20px;
}

.ball {
  position: absolute;
  width: 14px;
  height: 14px;
  background: black;
  border-radius: 50%;
}

.controls {
  display: flex;
  gap: 15px;
  margin-top: 15px;
}

button {
  padding: 6px 18px;
  font-size: 14px;
  cursor: pointer;
  background: white;
  border: 2px solid black;
  color: black;
}

button:hover {
  background: black;
  color: white;
}
</style>