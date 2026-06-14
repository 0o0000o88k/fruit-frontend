<template>
  <div class="activity-page">

    <h2 class="title">🎉 活动中心</h2>

    <!-- ===================== 每日领券 ===================== -->
    <div class="card">
      <h3>🎁 每日领券</h3>
      <p class="desc">每天可领取一次随机优惠券</p>

      <button class="btn receive-btn" @click="receiveCoupon">
        立即领取
      </button>
    </div>

    <!-- ===================== 砸金蛋 ===================== -->
    <div class="card">
      <h3>🥚 幸运砸金蛋</h3>
      <p class="desc">每天最多可砸 3 次</p>

      <button class="btn egg-btn" @click="smashEgg">
        开始砸蛋
      </button>
    </div>

    <!-- ===================== 我的优惠券 ===================== -->
    <div class="card">
      <h3>🎫 我的优惠券</h3>

      <!-- 空状态 -->
      <div v-if="couponList.length === 0" class="empty">
        暂无优惠券
      </div>

      <!-- 优惠券列表 -->
      <div
        v-for="item in couponList"
        :key="item.id"
        class="coupon-item"
      >
        <!-- 左侧金额 -->
        <div class="coupon-left">
          <span class="money">￥{{ item.reduceAmount }}</span>
        </div>

        <!-- 右侧信息 -->
        <div class="coupon-right">
          <p class="name">{{ item.name }}</p>

          <!-- 使用门槛 -->
          <small>满 {{ item.fullAmount }} 可用</small>

          <!-- 优惠券状态 -->
          <div class="status">
            状态：
            <span v-if="item.status === '未使用'">🟢 未使用</span>
            <span v-else-if="item.status === '已使用'">⚫ 已使用</span>
            <span v-else>🔴 已过期</span>
          </div>

          <!-- 到期时间 -->
          <small class="time">
            到期：{{ formatTime(item.expireTime) }}
          </small>
        </div>
      </div>

    </div>

  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "ActivityView",

  data() {
    return {
      couponList: [] // 用户优惠券列表
    };
  },

  mounted() {
    // 页面加载后自动获取优惠券
    this.loadCoupons();
  },

  methods: {

    // =========================
    // 获取当前登录用户ID
    // =========================
    getUserId() {
      const user = localStorage.getItem("user");
      if (!user) return null;

      try {
        return JSON.parse(user).id;
      } catch (e) {
        return null;
      }
    },

    // =========================
    // 加载我的优惠券
    // =========================
    loadCoupons() {
      const userId = this.getUserId();
      if (!userId) return;

      axios.get("http://localhost:8082/fruit-backend/coupon", {
        params: { userId }
      }).then(res => {

        if (res.data.code === 200) {
          this.couponList = res.data.data || [];
        } else {
          this.couponList = [];
        }

      }).catch(() => {
        console.log("加载优惠券失败");
      });
    },

    // =========================
    // 领取优惠券
    // =========================
    receiveCoupon() {
      const userId = this.getUserId();

      if (!userId) {
        alert("请先登录");
        return;
      }

      axios.post(
        "http://localhost:8082/fruit-backend/coupon/receive",
        null,
        {
          params: { userId }
        }
      ).then(res => {

        const msg = res.data.msg || "";
        const name = res.data.data?.couponName || "";

        alert(name ? `${msg}：${name}` : msg);

        // 重新刷新优惠券列表
        this.loadCoupons();

      }).catch(() => {
        alert("领取失败");
      });
    },

    // =========================
    // 砸金蛋功能
    // =========================
    smashEgg() {
      const user = JSON.parse(localStorage.getItem("user"));

      if (!user) {
        alert("请先登录");
        return;
      }

      axios.post(
        "http://localhost:8082/fruit-backend/egg",
        null,
        {
          params: {
            userId: user.id
          }
        }
      ).then(res => {

        if (res.data.code === 200) {

          alert(
            "🎉 " +
            (res.data.couponName || "中奖") +
            "\n剩余次数：" +
            (res.data.remainChance ?? 0)
          );

          // 刷新优惠券
          this.loadCoupons();

        } else {
          alert(res.data.msg);
        }

      });
    },

    // =========================
    // 时间格式化工具
    // =========================
    formatTime(time) {
      if (!time) return "";

      const date = new Date(time);

      return `${date.getFullYear()}-${
        String(date.getMonth() + 1).padStart(2, '0')
      }-${
        String(date.getDate()).padStart(2, '0')
      } ${
        String(date.getHours()).padStart(2, '0')
      }:${
        String(date.getMinutes()).padStart(2, '0')
      }`;
    }

  }
};
</script>

<style scoped>
.activity-page {
  max-width: 900px;
  margin: 20px auto;
  padding: 20px;
}

.title {
  text-align: center;
  margin-bottom: 25px;
}

.card {
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,.08);
}

.desc {
  color: #666;
  margin-bottom: 15px;
}

.btn {
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  color: white;
}

.receive-btn {
  background: #ff9800;
}

.egg-btn {
  background: #e91e63;
}

.empty {
  text-align: center;
  color: #999;
  padding: 20px;
}

.coupon-item {
  display: flex;
  margin-top: 12px;
  border: 1px solid #eee;
  border-radius: 10px;
  overflow: hidden;
}

.coupon-left {
  width: 120px;
  background: #ff5722;
  color: white;
  text-align: center;
  padding: 15px;
}

.money {
  font-size: 20px;
  font-weight: bold;
}

.coupon-right {
  flex: 1;
  padding: 15px;
}

.status {
  margin-top: 5px;
  font-size: 13px;
}

.time {
  display: block;
  color: #999;
  margin-top: 5px;
}
</style>