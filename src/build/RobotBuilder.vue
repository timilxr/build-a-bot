<template>
  <div class="content">
    <button class="add-to-cart" @click="addToCart()">Add to Cart</button>
    <div class="top-row">
      <div class="top part">
        <div class="robot-name">{{ selectedRobot.head.title }}
            <span v-show="selectedRobot.head.onSale" class="sale">Sale!</span>
        </div>
        <img :src="selectedRobot.head.imageUrl" alt="head" />
        <button class="prev-selector" @click="selectPreviousHead()">&#9668;</button>
        <button class="next-selector" @click="selectNextHead()">&#9658;</button>
      </div>
    </div>
    <div class="middle-row">
      <div class="left part">
        <img :src="selectedRobot.leftArm.imageUrl" alt="left arm" />
        <button class="prev-selector" @click="selectPreviousLeftArm()">&#9650;</button>
        <button class="next-selector" @click="selectNextLeftArm()">&#9660;</button>
      </div>
      <div class="center part">
        <img :src="selectedRobot.torso.imageUrl" alt="torso" />
        <button class="prev-selector" @click="selectPreviousTorso()">&#9668;</button>
        <button class="next-selector" @click="selectNextTorso()">&#9658;</button>
      </div>
      <div class="right part">
        <img :src="selectedRobot.rightArm.imageUrl" alt="right arm" />
        <button class="prev-selector" @click="selectPreviousRightArm()">&#9650;</button>
        <button class="next-selector" @click="selectNextRightArm()">&#9660;</button>
      </div>
    </div>
    <div class="bottom-row">
      <div class="bottom part">
        <img :src="selectedRobot.base.imageUrl" alt="base" />
        <button class="prev-selector" @click="selectPreviousBase()">&#9668;</button>
        <button class="next-selector" @click="selectNextBase()">&#9658;</button>
      </div>
    </div>
  </div>
  <div>
    <h1>Cart</h1>
    <table>
    <thead>
      <tr>
        <th>Robot</th>
        <th class="cost">Cost</th>
      </tr>
    </thead>
    <tbody>
        <tr v-for="(cartItem, index) in cart" :key="index">
            <td>{{ cartItem.head.title }}</td>
            <td class="cost">{{ toCurrency(cartItem.cost) }}</td>
        </tr>
    </tbody>
  </table>
  </div>
</template>

<script>
import { computed, ref } from 'vue';
import parts from '../data/parts';
import { toCurrency } from '../shared/formatters';

function getNextValidIndex(index, length) {
  const newIndex = index + 1;
  return newIndex % length;
}

function getPreviousValidIndex(index, length) {
  const newIndex = index - 1;
  return (newIndex + length) % length;
}

export default {
  name: 'RobotBuilder',
  setup() {
    const availableParts = parts;
    const selectedHeadIndex = ref(0);
    const selectedTorsoIndex = ref(0);
    const selectedLeftArmIndex = ref(0);
    const selectedRightArmIndex = ref(0);
    const selectedBaseIndex = ref(0);
    const cart = ref([]);

    const selectedRobot = computed(() => ({
      head: availableParts.heads[selectedHeadIndex.value],
      torso: availableParts.torsos[selectedTorsoIndex.value],
      leftArm: availableParts.arms[selectedLeftArmIndex.value],
      rightArm: availableParts.arms[selectedRightArmIndex.value],
      base: availableParts.bases[selectedBaseIndex.value],
    }));

    const addToCart = () => {
      const robot = selectedRobot.value;
      const cost = robot.head.cost +
        robot.torso.cost +
        robot.leftArm.cost +
        robot.rightArm.cost +
        robot.base.cost;
      cart.value.push({ ...robot, cost });
    };
    const selectNextHead = () => {
      selectedHeadIndex.value = getNextValidIndex(
        selectedHeadIndex.value,
        availableParts.heads.length,
      );
    };
    const selectPreviousHead = () => {
      selectedHeadIndex.value = getPreviousValidIndex(
        selectedHeadIndex.value,
        availableParts.heads.length,
      );
    };
    const selectNextTorso = () => {
      selectedTorsoIndex.value = getNextValidIndex(
        selectedTorsoIndex.value,
        availableParts.torsos.length,
      );
    };
    const selectPreviousTorso = () => {
      selectedTorsoIndex.value = getPreviousValidIndex(
        selectedTorsoIndex.value,
        availableParts.torsos.length,
      );
    };
    const selectNextLeftArm = () => {
      selectedLeftArmIndex.value = getNextValidIndex(
        selectedLeftArmIndex.value,
        availableParts.arms.length,
      );
    };
    const selectPreviousLeftArm = () => {
      selectedLeftArmIndex.value = getPreviousValidIndex(
        selectedLeftArmIndex.value,
        availableParts.arms.length,
      );
    };
    const selectNextRightArm = () => {
      selectedRightArmIndex.value = getNextValidIndex(
        selectedRightArmIndex.value,
        availableParts.arms.length,
      );
    };
    const selectPreviousRightArm = () => {
      selectedRightArmIndex.value = getPreviousValidIndex(
        selectedRightArmIndex.value,
        availableParts.arms.length,
      );
    };
    const selectNextBase = () => {
      selectedBaseIndex.value = getNextValidIndex(
        selectedBaseIndex.value,
        availableParts.bases.length,
      );
    };
    const selectPreviousBase = () => {
      selectedBaseIndex.value = getPreviousValidIndex(
        selectedBaseIndex.value,
        availableParts.bases.length,
      );
    };

    return {
      availableParts,
      selectedHeadIndex,
      selectedTorsoIndex,
      selectedLeftArmIndex,
      selectedRightArmIndex,
      selectedBaseIndex,
      cart,
      selectedRobot,
      toCurrency,
      addToCart,
      selectNextHead,
      selectPreviousHead,
      selectNextTorso,
      selectPreviousTorso,
      selectNextLeftArm,
      selectPreviousLeftArm,
      selectNextRightArm,
      selectPreviousRightArm,
      selectNextBase,
      selectPreviousBase,
    };
  },
};
</script>

<style scoped>
.part {
  position: relative;
  width: 200px;
  height: 200px;
  border: 3px solid #aaa;
}

.part img {
  width: 200px;
}

.top-row {
  display: flex;
  justify-content: space-around;
}

.middle-row {
  display: flex;
  justify-content: center;
}

.bottom-row {
  display: flex;
  justify-content: space-around;
  border-top: none;
}

.top {
  border-bottom: none;
}

.left {
  border-right: none;
}

.right {
  border-left: none;
}

.left img {
  transform: rotate(-90deg);
}

.right img {
  transform: rotate(90deg);
}

.bottom {
  border-top: none;
}

.prev-selector {
  position: absolute;
  z-index: 1;
  top: -3px;
  left: -28px;
  width: 25px;
  height: 206px;
}

.next-selector {
  position: absolute;
  z-index: 1;
  top: -3px;
  right: -28px;
  width: 25px;
  height: 206px;
}

.center .prev-selector,
.center .next-selector {
  opacity: 0.8;
}

.left .prev-selector {
  top: -28px;
  left: -3px;
  width: 179px;
  height: 25px;
}

.left .next-selector {
  top: auto;
  bottom: -28px;
  left: -3px;
  width: 179px;
  height: 25px;
}

.right .prev-selector {
  top: -28px;
  left: 24px;
  width: 179px;
  height: 25px;
}

.right .next-selector {
  top: auto;
  bottom: -28px;
  left: 24px;
  width: 179px;
  height: 25px;
}

.right .next-selector {
  right: -3px;
}

.robot-name{
    position: absolute;
    top: -25px;
    text-align: center;
    width: 100%;
}

.sale{
    color: red;
}

.content{
    position: relative;
}

.add-to-cart{
    position: absolute;
    right: 30px;
    width: 220px;
    padding: 3px;
    font-size: 16px;
}

td, th{
    text-align: left;
    padding: 5px;
    padding-right: 20px;
}

.cost{
    text-align: right;
}
</style>
