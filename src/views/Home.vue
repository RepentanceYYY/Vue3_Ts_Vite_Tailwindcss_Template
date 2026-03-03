<template>
  <main class="pt-10 px-6">
    <div class="flex gap-8">
      <div class="w-2/3">
        <div class="grid grid-cols-4 gap-x-8 gap-y-6">
          <div
            v-for="(item, index) in userList"
            :key="index"
            @click="toggleSelected(index)"
            :class="[
              'p-6 text-center text-lg rounded-lg shadow cursor-pointer border-2',
              selectedList[index]
                ? 'bg-green-200 border-green-600'
                : 'bg-blue-200 border-blue-500',
            ]"
          >
            {{ item }}
          </div>
        </div>
      </div>

      <div class="w-1/3 border border-gray-300 rounded-lg p-4">
        <p class="text-gray-600">这里是右边的内容区域</p>
      </div>
    </div>
  </main>
</template>

<script lang="ts" setup>
import { ref, onMounted } from "vue";
import {useDemoStore} from '@/stores/useDemoStore';
const userList = ref<string[]>([]);
const selectedList = ref<boolean[]>([]);

const demoStore = useDemoStore();

// 初始化数据
onMounted(() => {
  const names = Array(100).fill(demoStore.hel);
  userList.value = names;
  selectedList.value = names.map(() => false);
});

// 切换选中状态
function toggleSelected(index: number) {
  selectedList.value[index] = !selectedList.value[index];
}
</script>

<style lang="css" scoped></style>
