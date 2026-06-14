<template>
  <div class="admin-container">

    <!-- ================= 左侧导航栏 ================= -->
    <aside class="sidebar">

      <!-- Logo -->
      <div class="logo">🍎 管理系统</div>

      <!-- 菜单列表 -->
      <ul class="menu">

        <!-- 个人中心 -->
        <li>
          <router-link to="/admin/profile">个人中心</router-link>
        </li>

        <!-- 管理员列表 -->
        <li>
          <router-link to="/admin/users">管理员列表</router-link>
        </li>

        <!-- 用户管理 -->
        <li>
          <router-link to="/admin/user-manage">用户管理</router-link>
        </li>

        <!-- 水果信息管理 -->
        <li>
          <router-link to="/admin/fruit-info">水果信息</router-link>
        </li>

        <!-- 促销活动 -->
        <li>
          <router-link to="/admin/promotions">促销活动</router-link>
        </li>

        <!-- 轮播图管理 -->
        <li>
          <router-link to="/admin/config">轮播图管理</router-link>
        </li>

        <!-- 订单管理 -->
        <li>
          <router-link to="/admin/orders">订单管理</router-link>
        </li>

        <!-- 通知公告 -->
        <li>
          <router-link to="/admin/notifications">通知公告</router-link>
        </li>

        <!-- 返回商城 -->
        <li>
          <router-link to="/">返回商城</router-link>
        </li>

      </ul>
    </aside>

    <!-- ================= 右侧内容区域 ================= -->
    <main class="main-content">
      <!-- 子路由出口 -->
      <router-view />
    </main>

  </div>
</template>

<script>
export default {
  name: "AdminView"
};
</script>

<style scoped>
/* ================= 主容器 ================= */
.admin-container {
  display: flex;
  min-height: 100vh;
  background-color: #f0f2f5;
  font-family: "Segoe UI", "PingFang SC", sans-serif;
}

/* ================= 左侧导航栏 ================= */
.sidebar {
  width: 220px;
  background-color: #2c3e50;
  color: white;
  display: flex;
  flex-direction: column;
}

/* Logo区域 */
.logo {
  height: 70px;
  font-size: 24px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  border-bottom: 1px solid rgba(255,255,255,0.2);
}

/* 菜单整体 */
.menu {
  list-style: none;
  padding: 0;
  margin: 0;
  flex: 1;
}

/* 菜单项 */
.menu li {
  border-bottom: 1px solid rgba(255,255,255,0.1);
}

/* 菜单链接 */
.menu li a {
  display: block;
  padding: 15px 20px;
  color: #ecf0f1;
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}

/* hover效果 */
.menu li a:hover {
  background-color: #34495e;
  color: #fff;
}

/* 当前激活路由 */
.menu li a.router-link-active {
  background-color: #1abc9c;
  color: white;
}

/* ================= 右侧内容区域 ================= */
.main-content {
  flex: 1;
  padding: 30px;
  background-color: #ecf0f1;
}
</style>