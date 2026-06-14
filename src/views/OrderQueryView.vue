<template>
  <div class="view-card">

    <!-- ================= 页面标题 ================= -->
    <h2>订单管理</h2>

    <!-- ================= 状态筛选 Tabs ================= -->
    <div class="tabs">

      <!-- 各状态按钮 -->
      <button
        v-for="tab in tabs"
        :key="tab"
        :class="{ active: activeTab === tab }"
        @click="switchTab(tab)"
      >
        {{ tab }}
      </button>

      <!-- 全部订单 -->
      <button
        :class="{ active: activeTab === '全部' }"
        @click="switchTab('全部')"
      >
        全部
      </button>

    </div>

    <!-- ================= 工具栏（刷新） ================= -->
    <div class="toolbar">
      <button @click="fetchOrders(activeTab)">刷新</button>
    </div>

    <!-- ================= 订单列表 ================= -->
    <div class="order-list">

      <!-- 单个订单卡片 -->
      <div
        v-for="order in orders"
        :key="order.id"
        class="order-item"
      >

        <!-- 订单基础信息 -->
        <div>订单号：{{ order.id }}</div>
        <div>用户ID：{{ order.userId }}</div>
        <div>地址ID：{{ order.addressId }}</div>
        <div>水果ID：{{ order.fruitId }}</div>
        <div>数量：{{ order.quantity }}</div>
        <div>单价：￥{{ order.price }}</div>
        <div>总价：￥{{ order.totalPrice }}</div>
        <div>下单时间：{{ order.createTime }}</div>

        <!-- ================= 状态修改 ================= -->
        <div>
          状态：
          <select v-model="order.status" @change="updateOrder(order)">
            <option>待支付</option>
            <option>已支付</option>
            <option>待发货</option>
            <option>已发货</option>
            <option>已完成</option>
          </select>
        </div>

        <!-- ================= 操作按钮 ================= -->
        <div class="actions">
          <button class="save" @click="updateOrder(order)">保存</button>
          <button class="delete" @click="deleteOrder(order.id)">删除</button>
        </div>

      </div>

      <!-- 空状态 -->
      <div v-if="orders.length === 0" class="empty">
        暂无订单
      </div>

    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "OrderAdminView",

  data() {
    return {

      /**
       * 订单状态 Tabs
       */
      tabs: [
        "待支付",
        "已支付",
        "待发货",
        "已发货",
        "已完成"
      ],

      /**
       * 当前选中状态
       */
      activeTab: "全部",

      /**
       * 订单列表数据
       */
      orders: []
    };
  },

  mounted() {
    // 初始化加载全部订单
    this.fetchOrders("全部");
  },

  methods: {

    /**
     * 切换订单状态 Tab
     */
    switchTab(tab) {
      this.activeTab = tab;
      this.fetchOrders(tab);
    },

    /**
     * 获取订单列表
     * 支持按状态筛选
     */
    fetchOrders(status) {

      const params = {};

      if (status && status !== "全部") {
        params.status = status;
      }

      axios.get("http://localhost:8082/fruit-backend/orders", {
        params
      }).then(res => {
        this.orders = res.data;
      }).catch(err => {
        console.error("订单查询失败:", err);
        this.orders = [];
      });
    },

    /**
     * 更新订单（状态修改 / 保存）
     */
    updateOrder(order) {

      axios.put("http://localhost:8082/fruit-backend/orders", order)
        .then(res => {

          if (res.data.success) {
            alert("修改成功");
            this.fetchOrders(this.activeTab);
          } else {
            alert("修改失败");
          }

        });

    },

    /**
     * 删除订单
     */
    deleteOrder(id) {

      if (!confirm("确定删除该订单？")) return;

      axios.delete("http://localhost:8082/fruit-backend/orders", {
        params: { id }
      }).then(res => {

        if (res.data.success) {
          alert("删除成功");
          this.fetchOrders(this.activeTab);
        } else {
          alert("删除失败");
        }

      });

    }

  }
};
</script>

<style scoped>
/* ================= 容器 ================= */
.view-card {
  padding: 24px;
  background: #fff;
  border-radius: 12px;
}

/* ================= Tabs ================= */
.tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.tabs button {
  padding: 6px 12px;
  border: 1px solid #ddd;
  background: #fff;
  border-radius: 6px;
}

/* 激活状态 */
.tabs button.active {
  background: #409eff;
  color: #fff;
}

/* ================= 工具栏 ================= */
.toolbar {
  margin-bottom: 10px;
}

/* ================= 订单卡片 ================= */
.order-item {
  border: 1px solid #eee;
  padding: 12px;
  margin-bottom: 10px;
  border-radius: 8px;
}

/* ================= 操作按钮 ================= */
.actions {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}

/* 保存按钮 */
.save {
  background: #4caf50;
  color: white;
}

/* 删除按钮 */
.delete {
  background: #f44336;
  color: white;
}

/* 空状态 */
.empty {
  text-align: center;
  color: #999;
  padding: 20px;
}
</style>