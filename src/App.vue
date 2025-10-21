<script setup lang="ts">
import { ref } from 'vue';

const transactions = ref([
  { type: '收入', category: '工资', amount: 5000, note: '十月工资' },
  { type: '支出', category: '餐饮', amount: 200, note: '午餐' },
]);
</script>

<template>
  <el-container>
    <el-header>
      <el-button type="primary">新增收入</el-button>
      <el-button type="success">新增支出</el-button>
    </el-header>
    <el-main>
      <el-table :data="transactions" style="width: 100%">
        <el-table-column prop="type" label="类型" width="100" />
        <el-table-column prop="category" label="分类" width="150" />
        <el-table-column prop="amount" label="金额" width="100" />
        <el-table-column prop="note" label="备注" />
      </el-table>
    </el-main>
  </el-container>
</template>
