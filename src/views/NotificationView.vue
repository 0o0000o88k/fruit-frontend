<template>
  <div class="notification-container">

    <!-- ================= 页面标题 ================= -->
    <div class="page-header">
      <span>首页</span> <span class="separator">●</span>
      <span class="active">通知公告</span>
    </div>

    <!-- ================= 搜索区域 ================= -->
    <div class="search-bar">

      <!-- 标题搜索 -->
      <el-input
        v-model="searchTitle"
        placeholder="请输入标题"
        style="width: 200px"
        clearable
      />

      <!-- 查询按钮 -->
      <el-button type="success" @click="fetchNewsList">查询</el-button>

      <!-- 操作按钮 -->
      <div class="action-buttons">
        <el-button type="success" plain @click="handleAdd">新增</el-button>
        <el-button type="danger" plain @click="handleBatchDelete">批量删除</el-button>
      </div>
    </div>

    <!-- ================= 表格区域 ================= -->
    <el-table
      :data="newsList"
      border
      @selection-change="handleSelectionChange"
    >
      <!-- 多选框 -->
      <el-table-column type="selection" width="50" />

      <!-- 序号 -->
      <el-table-column type="index" label="序号" width="60" />

      <!-- 标题 -->
      <el-table-column prop="title" label="标题" />

      <!-- 发布时间 -->
      <el-table-column label="发布时间">
        <template #default="scope">
          {{ formatDate(scope.row.createTime) }}
        </template>
      </el-table-column>

      <!-- 操作列 -->
      <el-table-column label="操作" width="260">
        <template #default="scope">

          <el-button
            type="primary"
            size="small"
            @click="handleEdit(scope.row)"
          >
            编辑
          </el-button>

          <el-button
            type="success"
            size="small"
            @click="handleView(scope.row)"
          >
            查看
          </el-button>

          <el-button
            type="danger"
            size="small"
            @click="handleDelete(scope.row.id)"
          >
            删除
          </el-button>

        </template>
      </el-table-column>
    </el-table>

    <!-- ================= 新增 / 编辑弹窗 ================= -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="50%">

      <el-form :model="form">

        <el-form-item label="标题">
          <el-input v-model="form.title" />
        </el-form-item>

        <el-form-item label="内容">
          <el-input type="textarea" rows="6" v-model="form.content" />
        </el-form-item>

      </el-form>

      <!-- 弹窗底部按钮 -->
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="success" @click="submitForm">确定</el-button>
      </template>

    </el-dialog>

    <!-- ================= 查看弹窗 ================= -->
    <el-dialog v-model="viewVisible" title="公告详情" width="45%">

      <!-- 标题 -->
      <h3>{{ viewData.title }}</h3>

      <!-- 时间 -->
      <p style="color:#999">
        {{ formatDate(viewData.createTime) }}
      </p>

      <!-- 内容 -->
      <div style="margin-top: 10px; line-height: 1.8">
        {{ viewData.content }}
      </div>

      <template #footer>
        <el-button type="primary" @click="viewVisible = false">
          关闭
        </el-button>
      </template>

    </el-dialog>

  </div>
</template>

<script setup>
/* ================= Vue 基础依赖 ================= */
import { ref, reactive, onMounted } from "vue";
import axios from "axios";
import { ElMessage } from "element-plus";

/* ================= API 基地址 ================= */
const BASE = "http://localhost:8082/fruit-backend/news";

/* ================= 查询条件 ================= */
const searchTitle = ref("");

/* ================= 数据列表 ================= */
const newsList = ref([]);

/* ================= 多选数据 ================= */
const multipleSelection = ref([]);

/* ================= 弹窗状态 ================= */
const dialogVisible = ref(false);
const viewVisible = ref(false);

/* ================= 弹窗标题 ================= */
const dialogTitle = ref("新增公告");

/* ================= 是否编辑状态 ================= */
const isEdit = ref(false);

/* ================= 表单数据 ================= */
const form = reactive({
  id: null,
  title: "",
  content: ""
});

/* ================= 查看数据 ================= */
const viewData = ref({});

/* ================= 查询公告列表 ================= */
const fetchNewsList = async () => {
  const res = await axios.get(`${BASE}/list`, {
    params: { title: searchTitle.value }
  });
  newsList.value = res.data;
};

/* 页面初始化加载 */
onMounted(fetchNewsList);

/* ================= 新增公告 ================= */
const handleAdd = () => {
  isEdit.value = false;
  dialogTitle.value = "新增公告";

  form.id = null;
  form.title = "";
  form.content = "";

  dialogVisible.value = true;
};

/* ================= 编辑公告 ================= */
const handleEdit = (row) => {
  isEdit.value = true;
  dialogTitle.value = "编辑公告";

  Object.assign(form, row);

  dialogVisible.value = true;
};

/* ================= 提交新增/编辑 ================= */
const submitForm = async () => {

  if (!form.title || !form.content) {
    ElMessage.warning("标题和内容不能为空");
    return;
  }

  const url = isEdit.value ? "update" : "add";

  const res = await axios.post(`${BASE}/${url}`, form);

  if (res.data.code === 200) {
    ElMessage.success(res.data.msg);
    dialogVisible.value = false;
    fetchNewsList();
  } else {
    ElMessage.error(res.data.msg);
  }
};

/* ================= 查看公告 ================= */
const handleView = (row) => {
  viewData.value = row;
  viewVisible.value = true;
};

/* ================= 删除公告 ================= */
const handleDelete = async (id) => {
  if (!confirm("确认删除？")) return;

  const res = await axios.delete(`${BASE}/delete`, {
    params: { id }
  });

  if (res.data.code === 200) {
    ElMessage.success("删除成功");
    fetchNewsList();
  }
};

/* ================= 批量删除 ================= */
const handleBatchDelete = async () => {

  if (multipleSelection.value.length === 0) {
    ElMessage.warning("请选择数据");
    return;
  }

  const ids = multipleSelection.value.map(i => i.id).join(",");

  const res = await axios.delete(`${BASE}/batchDelete`, {
    params: { ids }
  });

  if (res.data.code === 200) {
    ElMessage.success("批量删除成功");
    fetchNewsList();
  }
};

/* ================= 表格选择变化 ================= */
const handleSelectionChange = (val) => {
  multipleSelection.value = val;
};

/* ================= 时间格式化 ================= */
const formatDate = (time) => {
  if (!time) return "";
  return new Date(time).toLocaleString();
};
</script>

<style scoped>
/* ================= 页面容器 ================= */
.notification-container {
  padding: 20px;
}

/* ================= 搜索区域 ================= */
.search-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

/* 操作按钮靠右 */
.action-buttons {
  margin-left: auto;
}

/* 页面头部 */
.page-header {
  margin-bottom: 15px;
}
</style>