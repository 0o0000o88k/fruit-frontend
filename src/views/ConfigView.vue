<template>
  <div>

    <!-- ================= 卡片容器 ================= -->
    <el-card>

      <!-- 新增按钮 -->
      <el-button type="primary" @click="openAdd">
        新增轮播
      </el-button>

      <!-- ================= 表格 ================= -->
      <el-table :data="tableData" style="margin-top: 20px">

        <el-table-column prop="id" label="ID" width="80" />

        <el-table-column prop="imgUrl" label="图片URL" />

        <el-table-column prop="linkUrl" label="跳转链接" />

        <el-table-column prop="sortOrder" label="排序" />

        <!-- 操作列 -->
        <el-table-column label="操作">

          <template #default="scope">

            <el-button size="mini" @click="edit(scope.row)">
              编辑
            </el-button>

            <el-button
              size="mini"
              type="danger"
              @click="del(scope.row.id)"
            >
              删除
            </el-button>

          </template>

        </el-table-column>

      </el-table>
    </el-card>

    <!-- ================= 弹窗 ================= -->
    <el-dialog v-model="dialogVisible" title="轮播配置">

      <!-- 表单 -->
      <el-form :model="form">

        <el-form-item label="图片URL">
          <el-input v-model="form.imgUrl" />
        </el-form-item>

        <el-form-item label="跳转链接">
          <el-input v-model="form.linkUrl" />
        </el-form-item>

        <el-form-item label="排序">
          <el-input v-model="form.sortOrder" type="number" />
        </el-form-item>

      </el-form>

      <!-- 弹窗按钮 -->
      <template #footer>

        <el-button @click="dialogVisible = false">
          取消
        </el-button>

        <el-button type="primary" @click="save">
          确定
        </el-button>

      </template>

    </el-dialog>

  </div>
</template>

<script>
import axios from "axios";

export default {

  data() {
    return {
      tableData: [],        // 轮播列表
      dialogVisible: false, // 弹窗控制
      isEdit: false,        // 是否编辑模式

      // 表单数据
      form: {
        id: null,
        imgUrl: "",
        linkUrl: "",
        sortOrder: 0
      }
    };
  },

  mounted() {
    // 页面初始化加载数据
    this.load();
  },

  methods: {

    // ================= 获取轮播列表 =================
    load() {
      axios
        .get("http://localhost:8082/fruit-backend/configQuery")
        .then(res => {
          this.tableData = res.data.configs || [];
        })
        .catch(() => {
          console.log("轮播数据加载失败");
        });
    },

    // ================= 打开新增弹窗 =================
    openAdd() {
      this.form = {
        id: null,
        imgUrl: "",
        linkUrl: "",
        sortOrder: 0
      };

      this.isEdit = false;
      this.dialogVisible = true;
    },

    // ================= 编辑轮播 =================
    edit(row) {
      this.form = { ...row };
      this.isEdit = true;
      this.dialogVisible = true;
    },

    // ================= 保存（新增 / 修改） =================
    save() {
      const request = this.isEdit
        ? axios.put("http://localhost:8082/fruit-backend/config", this.form)
        : axios.post("http://localhost:8082/fruit-backend/config", this.form);

      request
        .then(() => {
          this.dialogVisible = false;
          this.load();
        })
        .catch(() => {
          console.log("保存失败");
        });
    },

    // ================= 删除轮播 =================
    del(id) {
      axios
        .delete(`http://localhost:8082/fruit-backend/config?id=${id}`)
        .then(() => {
          this.load();
        })
        .catch(() => {
          console.log("删除失败");
        });
    }

  }
};
</script>