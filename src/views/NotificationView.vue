<template>
  <div class="notification-container">
    <div class="page-header">
      <span>首页</span> <span class="separator">●</span>
      <span class="active">通知公告</span>
    </div>

    <!-- 搜索 -->
    <div class="search-bar">
      <el-input
        v-model="searchTitle"
        placeholder="请输入标题"
        style="width: 200px"
        clearable
      />

      <el-button type="success" @click="fetchNewsList">查询</el-button>

      <div class="action-buttons">
        <el-button type="success" plain @click="handleAdd">新增</el-button>
        <el-button type="danger" plain @click="handleBatchDelete">批量删除</el-button>
      </div>
    </div>

    <!-- 表格 -->
    <el-table
      :data="newsList"
      border
      @selection-change="handleSelectionChange"
    >
      <el-table-column type="selection" width="50" />
      <el-table-column type="index" label="序号" width="60" />
      <el-table-column prop="title" label="标题" />
      <el-table-column label="发布时间">
        <template #default="scope">
          {{ formatDate(scope.row.createTime) }}
        </template>
      </el-table-column>

      <el-table-column label="操作" width="260">
        <template #default="scope">
          <el-button type="primary" size="small" @click="handleEdit(scope.row)">编辑</el-button>
          <el-button type="success" size="small" @click="handleView(scope.row)">查看</el-button>
          <el-button type="danger" size="small" @click="handleDelete(scope.row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 弹窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="50%">
      <el-form :model="form">
        <el-form-item label="标题">
          <el-input v-model="form.title" />
        </el-form-item>

        <el-form-item label="内容">
          <el-input type="textarea" rows="6" v-model="form.content" />
        </el-form-item>
      </el-form>

      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="success" @click="submitForm">确定</el-button>
      </template>
    </el-dialog>

    <!-- 查看 -->
    <el-dialog v-model="viewVisible" title="公告详情" width="45%">
      <h3>{{ viewData.title }}</h3>
      <p style="color:#999">{{ formatDate(viewData.createTime) }}</p>
      <div style="margin-top: 10px; line-height: 1.8">
        {{ viewData.content }}
      </div>

      <template #footer>
        <el-button type="primary" @click="viewVisible = false">关闭</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from "vue";
import axios from "axios";
import { ElMessage } from "element-plus";

const BASE = "http://localhost:8082/fruit-backend/news";

const searchTitle = ref("");
const newsList = ref([]);
const multipleSelection = ref([]);

const dialogVisible = ref(false);
const viewVisible = ref(false);
const dialogTitle = ref("新增公告");

const isEdit = ref(false);

const form = reactive({
  id: null,
  title: "",
  content: ""
});

const viewData = ref({});

// ================= 查询 =================
const fetchNewsList = async () => {
  const res = await axios.get(`${BASE}/list`, {
    params: { title: searchTitle.value }
  });
  newsList.value = res.data;
};

onMounted(fetchNewsList);

// ================= 新增 =================
const handleAdd = () => {
  isEdit.value = false;
  dialogTitle.value = "新增公告";
  form.id = null;
  form.title = "";
  form.content = "";
  dialogVisible.value = true;
};

// ================= 编辑 =================
const handleEdit = (row) => {
  isEdit.value = true;
  dialogTitle.value = "编辑公告";
  Object.assign(form, row);
  dialogVisible.value = true;
};

// ================= 提交 =================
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

// ================= 查看 =================
const handleView = (row) => {
  viewData.value = row;
  viewVisible.value = true;
};

// ================= 删除 =================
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

// ================= 批量删除 =================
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

const handleSelectionChange = (val) => {
  multipleSelection.value = val;
};

// ================= 日期 =================
const formatDate = (time) => {
  if (!time) return "";
  return new Date(time).toLocaleString();
};
</script>

<style scoped>
.notification-container {
  padding: 20px;
}
.search-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}
.action-buttons {
  margin-left: auto;
}
.page-header {
  margin-bottom: 15px;
}
</style>