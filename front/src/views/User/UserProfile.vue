<template>
  <div class="user-profile">
    <el-card>
      <template #header>
        <span><el-icon><User /></el-icon> 个人信息</span>
      </template>
      <div v-if="employeeInfo" class="profile-content">
        <el-descriptions :column="2" border>
          <el-descriptions-item label="员工编号">
            <el-tag type="info">{{ employeeInfo.id }}</el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="姓名">{{ employeeInfo.name }}</el-descriptions-item>
          <el-descriptions-item label="部门">{{ employeeInfo.department }}</el-descriptions-item>
          <el-descriptions-item label="职位">{{ employeeInfo.position }}</el-descriptions-item>
          <el-descriptions-item label="联系电话">{{ employeeInfo.phone }}</el-descriptions-item>
          <el-descriptions-item label="邮箱">{{ employeeInfo.email }}</el-descriptions-item>
          <el-descriptions-item label="入职日期">{{ employeeInfo.hireDate }}</el-descriptions-item>
          <el-descriptions-item label="账号">{{ authStore.currentUser?.username }}</el-descriptions-item>
        </el-descriptions>
      </div>
      <el-empty v-else description="未找到员工信息" />
    </el-card>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useAuthStore } from '../../stores/auth'
import { useEmployeeStore } from '../../stores/employee'
import { User } from '@element-plus/icons-vue'

const authStore = useAuthStore()
const employeeStore = useEmployeeStore()
const employeeInfo = ref(null)

onMounted(async () => {
  if (authStore.currentUser?.employeeId) {
    employeeInfo.value = await employeeStore.getEmployeeById(authStore.currentUser.employeeId)
  }
})
</script>

<style scoped>
.profile-content {
  text-align: center;
}

:deep(.el-card__header) span {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 16px;
  font-weight: bold;
}
</style>
