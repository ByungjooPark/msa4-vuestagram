<script setup>
import axios from 'axios';
import { onBeforeMount, ref } from 'vue';
import { useBoardDetailStore } from '../stores/useBoardDetailStore';

const boardDetailStore = useBoardDetailStore();
onBeforeMount(boardDetailStore.getBoard);
</script>

<template>
  <!--
    `v-if="board"`사용 이유: 데이터가 없는 상태에서 렌더링시, 에러 발생 가능성이 있어서
    데이터가 있을 때만 렌더링하도록 유도하기위해 사용 
  -->
  <div class="container" v-if="boardDetailStore?.board">
    <div class="img" :style="{backgroundImage: `url('${boardDetailStore.board.img}')`}"></div>
    <span class="author">작성자: {{ boardDetailStore.board.writer }}</span>
    <span class="content">{{ boardDetailStore.board.content }}</span>
  </div>
</template>

<style scoped>
  .container {
    width: 100%;
    padding: 20px 5px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    justify-content: space-between;
  }

  .img {
    padding-top: 100%;
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
  }

  .content {
    font-weight: 900;
    font-size: 20px;
  }
</style>