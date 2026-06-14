<template>
  <div class="user-management">
    <el-card>

      <!-- ================= 顶部操作栏 ================= -->
      <div class="header-bar">
        <span class="header-title">首页 ● 用户管理</span>

        <!-- 查询 + 操作按钮区域 -->
        <div class="header-actions">
          <!-- 用户名搜索输入框 -->
          <el-input
            v-model="usernameQuery"
            placeholder="用户名"
            size="small"
            style="width: 140px"
          />

          <!-- 查询按钮 -->
          <el-button type="primary" size="small" @click="handleSearch">
            查询
          </el-button>

          <!-- 新增用户按钮 -->
          <el-button type="success" size="small" @click="handleAdd">
            新增
          </el-button>

          <!-- 批量删除按钮 -->
          <el-button type="danger" size="small" @click="handleDeleteBatch">
            批量删除
          </el-button>
        </div>
      </div>

      <!-- ================= 用户表格 ================= -->
      <el-table
        :data="users"
        border
        stripe
        max-height="600"
        @selection-change="handleSelectionChange"
      >
        <!-- 多选框 -->
        <el-table-column type="selection" width="50" />

        <!-- 用户ID -->
        <el-table-column prop="id" label="ID" width="70" />

        <!-- 用户名 -->
        <el-table-column prop="username" label="用户名" />

        <!-- 密码 -->
        <el-table-column prop="password" label="密码" />

        <!-- 角色 -->
        <el-table-column prop="role" label="角色" />

        <!-- 操作列 -->
        <el-table-column label="操作" width="220">
          <template #default="scope">
            <!-- 修改按钮 -->
            <el-button
              type="warning"
              size="small"
              @click="handleEdit(scope.row)"
            >
              修改
            </el-button>

            <!-- 删除按钮 -->
            <el-button
              type="danger"
              size="small"
              @click="handleDelete(scope.row)"
            >
              删除
            </el-button>
          </template>
        </el-table-column>
      </el-table>

    </el-card>

    <!-- ================= 弹窗表单 ================= -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="500px">
      <el-form :model="form" label-width="80px">

        <!-- 用户名 -->
        <el-form-item label="用户名">
          <el-input v-model="form.username" />
        </el-form-item>

        <!-- 密码 -->
        <el-form-item label="密码">
          <el-input v-model="form.password" />
        </el-form-item>

        <!-- 角色 -->
        <el-form-item label="角色">
          <el-input v-model="form.role" />
        </el-form-item>

      </el-form>

      <!-- 弹窗底部按钮 -->
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSave">保存</el-button>
      </template>
    </el-dialog>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

/* ================= 数据区域 ================= */

// 用户列表数据
const users = ref([])

// 选中的用户（用于批量删除）
const selectedUsers = ref([])

// 查询条件：用户名
const usernameQuery = ref('')

// 弹窗控制
const dialogVisible = ref(false)

// 弹窗标题
const dialogTitle = ref('')

// 是否为编辑模式
const isEdit = ref(false)

// 表单数据
const form = ref({
  id: null,
  username: '',
  password: '',
  role: ''
})

/* ================= 接口请求 ================= */

// 获取用户列表
const fetchUsers = async () => {
  try {
    const res = await axios.get(
      'http://localhost:8082/fruit-backend/userQueryList'
    )

    if (res.data && Array.isArray(res.data.users)) {
      users.value = res.data.users
    }
  } catch (e) {
    console.error(e)
  }
}

/* ================= 操作：新增 ================= */
const handleAdd = () => {
  isEdit.value = false
  dialogTitle.value = '新增用户'

  // 重置表单
  form.value = { id: null, username: '', password: '', role: '' }

  dialogVisible.value = true
}

/* ================= 操作：编辑 ================= */
const handleEdit = (row) => {
  isEdit.value = true
  dialogTitle.value = '修改用户'

  // 回填数据
  form.value = { ...row }

  dialogVisible.value = true
}

/* ================= 操作：保存（新增/修改） ================= */
const handleSave = async () => {
  try {
    if (isEdit.value) {
      await axios.put(
        'http://localhost:8082/fruit-backend/userUpdate',
        form.value
      )
    } else {
      await axios.post(
        'http://localhost:8082/fruit-backend/userAdd',
        form.value
      )
    }

    dialogVisible.value = false
    fetchUsers()
  } catch (e) {
    console.error(e)
  }
}

/* ================= 操作：单个删除 ================= */
const handleDelete = async (row) => {
  try {
    await axios.delete(
      `http://localhost:8082/fruit-backend/userDelete/${row.id}`
    )

    fetchUsers()
  } catch (e) {
    console.error(e)
  }
}

/* ================= 操作：批量删除 ================= */
const handleDeleteBatch = async () => {
  if (!selectedUsers.value.length) {
    return alert('请选择用户')
  }

  const ids = selectedUsers.value.map((i) => i.id)

  try {
    await axios.post(
      'http://localhost:8082/fruit-backend/userDeleteBatch',
      ids
    )

    selectedUsers.value = []
    fetchUsers()
  } catch (e) {
    console.error(e)
  }
}

/* ================= 表格选择事件 ================= */
const handleSelectionChange = (val) => {
  selectedUsers.value = val
}

/* ================= 查询 ================= */
const handleSearch = () => fetchUsers()

/* ================= 生命周期 ================= */
onMounted(() => fetchUsers())
</script>

<style scoped>
/* ================= 页面整体布局 ================= */
.user-management {
  padding: 20px;
}

/* ================= 顶部栏 ================= */
.header-bar {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
  align-items: center;
}

/* 标题样式 */
.header-title {
  font-size: 18px;
  font-weight: bold;
}

/* 按钮区域布局 */
.header-actions {
  display: flex;
  gap: 8px;
}
</style>