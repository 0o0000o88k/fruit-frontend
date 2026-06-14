<template>
  <div class="register-view">

    <!-- ================= 注册卡片 ================= -->
    <el-card class="register-card">

      <!-- 页面标题 -->
      <h2 class="title">用户注册</h2>

      <!-- ================= 注册表单 ================= -->
      <el-form
        ref="registerForm"
        :model="form"
        :rules="rules"
        label-width="80px"
      >

        <!-- 账号 -->
        <el-form-item label="账号" prop="username">
          <el-input
            v-model="form.username"
            placeholder="请输入账号"
          />
        </el-form-item>

        <!-- 密码 -->
        <el-form-item label="密码" prop="password">
          <el-input
            v-model="form.password"
            type="password"
            show-password
            placeholder="请输入密码"
          />
        </el-form-item>

        <!-- 性别 -->
        <el-form-item label="性别" prop="sex">
          <el-radio-group v-model="form.sex">
            <el-radio value="男">男</el-radio>
            <el-radio value="女">女</el-radio>
          </el-radio-group>
        </el-form-item>

        <!-- 手机号 -->
        <el-form-item label="手机号" prop="phone">
          <el-input
            v-model="form.phone"
            placeholder="请输入手机号"
          />
        </el-form-item>

        <!-- 头像（可选） -->
        <el-form-item label="头像">
          <el-input
            v-model="form.picture"
            placeholder="请输入头像地址(可选)"
          />
        </el-form-item>

        <!-- ================= 操作按钮 ================= -->
        <el-form-item>

          <!-- 注册按钮 -->
          <el-button type="primary" @click="submitForm">
            注册
          </el-button>

          <!-- 重置按钮 -->
          <el-button @click="resetForm">
            重置
          </el-button>

          <!-- 去登录 -->
          <router-link to="/login" class="login-link">
            去登录
          </router-link>

        </el-form-item>

      </el-form>

    </el-card>

  </div>
</template>

<script>
import axios from "axios"
import { ElMessage } from "element-plus"

export default {
  name: "RegisterView",

  data() {
    return {

      /**
       * 表单数据
       */
      form: {
        username: "myname",
        password: "123456",
        sex: "男",
        phone: "",
        picture: "",
        money: 0
      },

      /**
       * 表单校验规则
       */
      rules: {

        // ===== 账号校验 =====
        username: [
          {
            required: true,
            message: "请输入账号",
            trigger: "blur"
          },
          {
            pattern: /^[a-zA-Z0-9_]{3,20}$/,
            message: "账号只能包含字母、数字、下划线，长度3-20位",
            trigger: "blur"
          }
        ],

        // ===== 密码校验 =====
        password: [
          {
            required: true,
            message: "请输入密码",
            trigger: "blur"
          },
          {
            pattern: /^.{6,20}$/,
            message: "密码长度6-20位",
            trigger: "blur"
          }
        ],

        // ===== 手机号校验 =====
        phone: [
          {
            required: true,
            message: "请输入手机号",
            trigger: "blur"
          },
          {
            pattern: /^1[3-9]\d{9}$/,
            message: "手机号格式错误",
            trigger: "blur"
          }
        ]
      }
    }
  },

  methods: {

    /* ================= 提交注册 ================= */
    submitForm() {

      this.$refs.registerForm.validate(async (valid) => {

        if (!valid) return

        try {

          const res = await axios.post(
            "http://localhost:8082/fruit-backend/register",
            this.form
          )

          if (res.data.code === 200) {

            ElMessage.success(res.data.msg)

            setTimeout(() => {
              this.$router.push("/login")
            }, 1000)

          } else {
            ElMessage.error(res.data.msg)
          }

        } catch (e) {
          ElMessage.error("服务器连接失败")
        }

      })
    },

    /* ================= 重置表单 ================= */
    resetForm() {
      this.$refs.registerForm.resetFields()
    }
  }
}
</script>

<style scoped>
/* ================= 页面布局 ================= */
.register-view {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f5f7fa;
}

/* ================= 卡片 ================= */
.register-card {
  width: 500px;
}

/* 标题 */
.title {
  text-align: center;
  margin-bottom: 25px;
}

/* 登录链接 */
.login-link {
  margin-left: 20px;
  text-decoration: none;
  color: #409eff;
}
</style>

<style scoped>
.register-view {
  min-height: 100vh;

  display: flex;
  justify-content: center;
  align-items: center;

  background: #f5f7fa;
}

.register-card {
  width: 500px;
}

.title {
  text-align: center;
  margin-bottom: 25px;
}

.login-link {
  margin-left: 20px;
  text-decoration: none;
  color: #409eff;
}
</style>