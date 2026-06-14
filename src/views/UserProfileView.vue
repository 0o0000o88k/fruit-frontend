<template>
  <div class="view-card">

    <!-- ================= 页面标题 ================= -->
    <h2>个人中心</h2>

    <!-- ================= 个人信息区域 ================= -->
    <section class="profile-section">
      <dl>

        <!-- 用户名 -->
        <dt>用户名</dt>
        <dd>admin</dd>

        <!-- 角色 -->
        <dt>角色</dt>
        <dd>管理员</dd>

        <!-- 上次登录地址 -->
        <dt>上次登录地址</dt>
        <dd>保定</dd>

        <!-- 上次登录时间 -->
        <dt>上次登录时间</dt>
        <dd>2026-05-17 15:14:33</dd>

      </dl>
    </section>

  </div>
</template>

<script>
/* ================= 组件定义 ================= */
export default {
  name: 'UserProfileView'
}
</script>

<style scoped>

/* ================= 卡片整体样式 ================= */
.view-card {
  padding: 24px;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 12px 24px rgba(16, 39, 80, 0.08);
}

/* ================= 信息展示区域布局 ================= */
.profile-section dl {
  display: grid;
  grid-template-columns: 120px 1fr;
  row-gap: 12px;
  column-gap: 16px;
}

/* ================= 左侧字段名 ================= */
dt {
  color: #6b7a93;
  font-weight: 600;
}

/* ================= 右侧内容 ================= */
dd {
  margin: 0;
  color: #23354a;
}

</style>