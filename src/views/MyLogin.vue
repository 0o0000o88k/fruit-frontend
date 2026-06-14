<template>
  <!-- ================= 登录页面容器 ================= -->
  <div class="login-page">
    <div class="login-box">

      <!-- 标题 -->
      <h2>登录</h2>

      <!-- 登录表单 -->
      <form class="login-form">

        <!-- ===== 用户名 ===== -->
        <label>
          用户名
          <input
            v-model="username"
            type="text"
            placeholder="请输入用户名"
          />
        </label>

        <!-- ===== 密码 ===== -->
        <label>
          密码
          <input
            v-model="password"
            type="password"
            placeholder="请输入密码"
          />
        </label>

        <!-- ===== 登录按钮 ===== -->
        <button
          type="button"
          @click="login"
        >
          登录
        </button>

        <!-- ===== 底部区域（注册 + 角色选择） ===== -->
        <div class="bottom-area">

          <!-- 注册入口 -->
          <router-link
            to="/register"
            class="register-link"
          >
            注册账号
          </router-link>

          <!-- 角色选择 -->
          <select v-model="role">
            <option value="user">用户</option>
            <option value="admin">管理员</option>
          </select>

        </div>

      </form>

    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "MyLogin",

  data() {
    return {
      /**
       * 登录角色（user / admin）
       */
      role: "user",

      /**
       * 用户名（默认测试账号）
       */
      username: "zhangsan",

      /**
       * 密码（默认测试密码）
       */
      password: "123456"
    };
  },

  watch: {
    /**
     * 当角色切换时，自动填充默认账号
     */
    role(newRole) {
      if (newRole === "admin") {
        this.username = "admin1";
        this.password = "123456";
      } else {
        this.username = "zhangsan";
        this.password = "123456";
      }
    }
  },

  methods: {

    /**
     * 登录请求
     * 向后端提交用户名、密码、角色
     */
    login() {
      const params = new URLSearchParams();

      params.append("username", this.username);
      params.append("password", this.password);
      params.append("role", this.role);

      axios.post(
        "http://localhost:8082/fruit-backend/login",
        params
      ).then(res => {

        const data = res.data;

        // ===== 登录成功 =====
        if (data.code === 200) {

          // 保存用户信息到本地缓存
          localStorage.setItem(
            "user",
            JSON.stringify({
              id: data.id,
              username: data.username,
              sex: data.sex,
              phone: data.phone,
              picture: data.picture,
              money: data.money,
              role: data.role
            })
          );

          // 根据角色跳转不同页面
          if (data.role === "admin") {
            this.$router.push("/admin");
          } else {
            this.$router.push("/");
          }

        } else {
          // 登录失败提示
          alert(data.msg);
        }
      });
    }
  }
};
</script>

<style scoped>
/* ================= 页面整体布局 ================= */
.login-page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f5f7fa;
}

/* ================= 登录框 ================= */
.login-box {
  width: 420px;
  padding: 30px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(0,0,0,.1);
}

/* 标题 */
h2 {
  text-align: center;
  margin-bottom: 25px;
}

/* 表单布局 */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

/* 输入框 */
input {
  width: 100%;
  padding: 10px;
  margin-top: 5px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

/* 登录按钮 */
button {
  padding: 12px;
  border: none;
  border-radius: 6px;
  background: #409eff;
  color: white;
  cursor: pointer;
}

/* 底部区域（注册 + 角色选择） */
.bottom-area {
  margin-top: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* 注册链接 */
.register-link {
  text-decoration: none;
  color: #409eff;
}

/* 角色选择 */
select {
  width: 100px;
  padding: 6px;
  border: 1px solid #ddd;
  border-radius: 5px;
}
</style>