<template>
  <div class="profile-page">

    <!-- ================= 用户信息卡片 ================= -->
    <div class="card user-card">

      <!-- 用户头像 -->
      <img :src="user.picture || defaultAvatar" class="avatar" />

      <!-- 用户基础信息 -->
      <div class="info">
        <h2>{{ user.username }}</h2>
        <p>性别：{{ user.sex || '未填写' }}</p>
        <p>手机号：{{ user.phone || '未填写' }}</p>
        <p class="money">余额：¥{{ user.money }}</p>
      </div>

    </div>

    <!-- ================= 地址管理区域 ================= -->
    <div class="card">

      <!-- 地址头部 -->
      <div class="header">
        <h3>📍 收货地址</h3>
        <button class="add-btn" @click="openAdd">新增地址</button>
      </div>

      <!-- 空状态 -->
      <div v-if="addressList.length === 0" class="empty">
        暂无收货地址
      </div>

      <!-- 地址列表 -->
      <div
        v-for="item in sortedAddressList"
        :key="item.id"
        class="address-item"
      >

        <!-- 地址左侧信息 -->
        <div class="left">

          <div class="top">
            <b>{{ item.recipient }}</b>
            <span>{{ item.phone }}</span>

            <!-- 默认地址标识 -->
            <span
              v-if="item.is_default == 1 || item.is_default == '1'"
              class="tag"
            >
              默认
            </span>
          </div>

          <div class="detail">
            {{ item.detail }}
          </div>

        </div>

        <!-- 地址操作 -->
        <div class="right">

          <!-- 设置默认 -->
          <button
            v-if="item.is_default != 1 && item.is_default != '1'"
            @click="setDefault(item.id)"
          >
            设为默认
          </button>

          <!-- 编辑 -->
          <button class="edit" @click="openEdit(item)">
            编辑
          </button>

          <!-- 删除 -->
          <button class="del" @click="deleteAddress(item.id)">
            删除
          </button>

        </div>

      </div>
    </div>

    <!-- ================= 弹窗（新增/编辑地址） ================= -->
    <div v-if="showDialog" class="mask">
      <div class="dialog">

        <h3>
          {{ form.id ? '编辑地址' : '新增地址' }}
        </h3>

        <input v-model="form.recipient" placeholder="收件人" />
        <input v-model="form.phone" placeholder="手机号" />
        <textarea v-model="form.detail" placeholder="详细地址"></textarea>

        <div class="btns">
          <button @click="showDialog = false">取消</button>
          <button @click="saveAddress">保存</button>
        </div>

      </div>
    </div>

  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "ProfileView",

  data() {
    return {

      /**
       * 用户信息（从 localStorage 获取）
       */
      user: {},

      /**
       * 收货地址列表
       */
      addressList: [],

      /**
       * 弹窗显示控制
       */
      showDialog: false,

      /**
       * 表单数据（新增/编辑）
       */
      form: {
        id: null,
        recipient: "",
        phone: "",
        detail: ""
      },

      /**
       * 默认头像
       */
      defaultAvatar:
        "https://cdn-icons-png.flaticon.com/512/149/149071.png"
    };
  },

  computed: {

    /**
     * 默认地址排前面
     */
    sortedAddressList() {
      return this.addressList
        .slice()
        .sort((a, b) => b.is_default - a.is_default);
    }
  },

  mounted() {
    this.loadUser();
    this.loadAddress();
  },

  methods: {

    /* ================= 用户信息 ================= */
    loadUser() {
      const user = JSON.parse(localStorage.getItem("user") || "{}");
      console.log("用户信息:", user);
      this.user = user;
    },

    /* ================= 地址列表 ================= */
    async loadAddress() {

      const user = JSON.parse(localStorage.getItem("user") || "{}");

      if (!user.id) {
        this.addressList = [];
        return;
      }

      try {
        const res = await axios.get(
          "http://localhost:8082/fruit-backend/address/list",
          { params: { userId: user.id } }
        );

        // 字段映射：isDefault -> is_default
        this.addressList = (res.data || []).map(item => ({
          ...item,
          is_default: Number(item.isDefault)
        }));

      } catch (err) {
        console.error("加载地址失败:", err);
        this.addressList = [];
      }
    },

    /* ================= 新增地址 ================= */
    openAdd() {
      this.form = {
        id: null,
        recipient: "",
        phone: "",
        detail: ""
      };
      this.showDialog = true;
    },

    /* ================= 编辑地址 ================= */
    openEdit(item) {
      this.form = { ...item };
      this.showDialog = true;
    },

    /* ================= 保存（新增 / 修改） ================= */
    async saveAddress() {

      const user = JSON.parse(localStorage.getItem("user") || "{}");

      if (!user.id) {
        alert("用户未登录，无法保存地址");
        return;
      }

      const url = this.form.id
        ? "http://localhost:8082/fruit-backend/address/update"
        : "http://localhost:8082/fruit-backend/address/add";

      const payload = {
        ...this.form,
        userId: user.id
      };

      try {
        await axios.post(url, payload);

        this.showDialog = false;
        this.loadAddress();

      } catch (err) {
        console.error("保存地址失败:", err);
      }
    },

    /* ================= 删除地址 ================= */
    async deleteAddress(id) {
      if (!confirm("确定删除该地址吗？")) return;

      try {
        await axios.get(
          "http://localhost:8082/fruit-backend/address/delete",
          { params: { id } }
        );

        this.loadAddress();
      } catch (err) {
        console.error("删除地址失败:", err);
      }
    },

    /* ================= 设置默认地址 ================= */
    async setDefault(id) {

      const user = JSON.parse(localStorage.getItem("user") || "{}");
      if (!user.id) return;

      try {
        await axios.get(
          "http://localhost:8082/fruit-backend/address/default",
          {
            params: { id, userId: user.id }
          }
        );

        this.loadAddress();

      } catch (err) {
        console.error("设置默认地址失败:", err);
        alert("设置默认地址失败");
      }
    }
  }
};
</script>

<style scoped>
/* ================= 页面布局 ================= */
.profile-page {
  max-width: 900px;
  margin: 20px auto;
  padding: 10px;
  padding-top: 80px;
}

/* ================= 卡片通用 ================= */
.card {
  background: #fff;
  padding: 20px;
  margin-bottom: 15px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
}

/* ================= 用户卡片 ================= */
.user-card {
  display: flex;
  gap: 20px;
  align-items: center;
}

.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
}

.money {
  color: #ff6700;
  font-weight: bold;
}

/* ================= 地址头部 ================= */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.add-btn {
  background: #67c23a;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 6px;
}

/* ================= 地址列表 ================= */
.address-item {
  display: flex;
  justify-content: space-between;
  border: 1px solid #eee;
  padding: 12px;
  margin-top: 10px;
  border-radius: 8px;
}

/* 地址信息 */
.top {
  display: flex;
  gap: 10px;
  align-items: center;
}

/* 默认标签 */
.tag {
  background: red;
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 12px;
}

/* 操作按钮 */
.right button {
  margin-left: 6px;
}

.edit {
  background: #409eff;
  color: white;
  border: none;
  padding: 4px 8px;
  border-radius: 4px;
}

.del {
  background: #f56c6c;
  color: white;
  border: none;
  padding: 4px 8px;
  border-radius: 4px;
}

/* ================= 弹窗遮罩 ================= */
.mask {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 弹窗 */
.dialog {
  width: 360px;
  background: white;
  padding: 20px;
  border-radius: 10px;
}

.dialog input,
.dialog textarea {
  width: 100%;
  margin: 8px 0;
  padding: 8px;
}

/* 弹窗按钮 */
.btns {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}
</style>