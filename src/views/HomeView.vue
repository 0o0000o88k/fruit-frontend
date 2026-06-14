<template>
  <div class="home">
    <!-- ================= 顶部导航 ================= -->
    <header class="header">
      <div class="logo">🍎 水果商城</div>

      <!-- 导航菜单 -->
      <nav class="nav">
        <router-link to="/">首页</router-link>
        <router-link to="/activity">活动中心</router-link>
      </nav>

      <!-- 用户区（登录/未登录切换） -->
      <div class="user">
        <template v-if="!isLogin">
          <router-link to="/login">登录</router-link>
          <router-link to="/register">注册</router-link>
        </template>

        <template v-else>
          <router-link to="/profile">👤 {{ username }}</router-link>
          <router-link to="/cart">🛒购物车</router-link>
          <router-link to="/orders">📦我的订单</router-link>
          <a href="javascript:void(0)" @click="logout">退出登录</a>
        </template>
      </div>

      <!-- 搜索框 -->
      <div class="search">
        <input
          type="text"
          v-model="searchText"
          placeholder="搜索水果..."
          @keyup.enter="search"
        />
        <button @click="search">搜索</button>
      </div>
    </header>

    <!-- ================= 轮播图 ================= -->
    <section class="banner">
      <div
        class="banner-box"
        :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
      >
        <img
          v-for="b in banners"
          :key="b.id"
          :src="b.img_url"
        />
      </div>
    </section>

    <!-- ================= 公告模块 ================= -->
    <section class="news">
      <h2>📢 最新公告</h2>

      <ul v-if="newsList.length">
        <li
          v-for="n in newsList"
          :key="n.id"
          class="news-item"
          @click="showNews(n)"
        >
          <span>{{ n.title }}</span>
          <span class="news-time">{{ formatTime(n.createTime) }}</span>
        </li>
      </ul>

      <div v-else class="empty-news">
        暂无公告
      </div>

      <!-- 公告弹窗 -->
      <div v-if="showModal" class="modal-overlay" @click="closeModal">
        <div class="modal-content" @click.stop>
          <h3>{{ currentNews.title }}</h3>
          <p>{{ currentNews.content }}</p>
          <button @click="closeModal">关闭</button>
        </div>
      </div>
    </section>

    <!-- ================= 促销活动 ================= -->
    <section class="promo">
      <h2>🔥 促销活动</h2>

      <div class="promo-list">
        <div class="promo-card" v-for="p in promos" :key="p.id">
          <h3>{{ p.title }}</h3>

          <div class="fruit-name">
            🍎 {{ p.fruitName }}
          </div>

          <div class="price">
            活动价：￥{{ p.discountPrice }}/kg
          </div>

          <div class="time">
            活动时间：
            {{ formatTime(p.startTime) }}
            ~
            {{ formatTime(p.endTime) }}
          </div>
        </div>
      </div>
    </section>

    <!-- ================= 商品区 ================= -->
    <section class="product-section">

      <!-- 商品头部 + 排序 -->
      <div class="product-head">
        <h2>🍓 热门水果</h2>

        <div class="sort-buttons">

          <!-- 价格排序 -->
          <button type="button" class="sort-btn" @click.prevent="togglePriceSort">
            价格
            <span :class="{ up: priceOrder === 'asc', down: priceOrder === 'desc' }">
              {{ priceOrder === 'asc' ? '↑' : priceOrder === 'desc' ? '↓' : '⇄' }}
            </span>
          </button>

          <!-- 点击量排序 -->
          <button type="button" class="sort-btn" @click.prevent="toggleClickSort">
            点击量
            <span :class="{ up: clickOrder === 'asc', down: clickOrder === 'desc' }">
              {{ clickOrder === 'asc' ? '↑' : clickOrder === 'desc' ? '↓' : '⇄' }}
            </span>
          </button>

          <!-- 默认排序 -->
          <button
            type="button"
            class="sort-btn"
            :class="{ active: sortType === 'default' }"
            @click.prevent="changeSort('default')"
          >
            默认排序
          </button>
        </div>
      </div>

      <!-- 商品列表 -->
      <div class="product-list">

        <div
          class="product-card"
          v-for="f in filteredFruits"
          :key="f.id"
          @click="goDetail(f)"
        >
          <img :src="f.picture ? `${baseURL}/upload/${f.picture}` : defaultImg" />
          <h3>{{ f.name }}</h3>
          <p class="desc">{{ f.detail }}</p>
          <p class="price">￥{{ f.price }}/kg</p>
          <p class="clicknum">点击量：{{ f.clicknum }}</p>

          <!-- 加入购物车（阻止冒泡） -->
          <button @click.stop="addCart(f.id)">加入购物车</button>
        </div>

      </div>

      <!-- 加载提示 -->
      <div class="load-more" v-if="hasMore">
        <p v-if="loading">加载中...</p>
        <p v-else>下拉加载更多...</p>
      </div>

    </section>

    <!-- ================= 页脚 ================= -->
    <footer class="footer">
      © 2026 水果商城
    </footer>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: "HomeView",

  data() {
    return {
      // ========= 基础配置 =========
      baseURL: "http://localhost:8082/fruit-backend",
      defaultImg: "https://picsum.photos/300/200",

      // ========= 轮播 =========
      currentIndex: 0,
      timer: null,
      banners: [],

      // ========= 用户 =========
      isLogin: false,
      username: "",
      cartCount: 0,

      // ========= 搜索 =========
      searchText: "",

      // ========= 懒加载 =========
      loadStep: 4,
      loaded: 4,
      loading: false,

      // ========= 数据 =========
      allFruits: [],
      newsList: [],
      promos: [],

      // ========= 公告弹窗 =========
      showModal: false,
      currentNews: {},

      // ========= 排序 =========
      sortType: 'default',
      priceOrder: null,
      clickOrder: null,
    };
  },

  computed: {
    /**
     * 商品过滤 + 排序 + 分页
     */
    filteredFruits() {
      let list = [...this.allFruits]
        .filter(f => f.name.includes(this.searchText));

      // 价格排序
      if (this.sortType === 'price') {
        if (this.priceOrder === 'asc') {
          list.sort((a, b) => a.price - b.price);
        } else if (this.priceOrder === 'desc') {
          list.sort((a, b) => b.price - a.price);
        }
      }

      // 点击量排序
      else if (this.sortType === 'click') {
        if (this.clickOrder === 'asc') {
          list.sort((a, b) => (a.clicknum || 0) - (b.clicknum || 0));
        } else if (this.clickOrder === 'desc') {
          list.sort((a, b) => (b.clicknum || 0) - (a.clicknum || 0));
        }
      }

      return list.slice(0, this.loaded);
    },

    /**
     * 是否还有更多商品
     */
    hasMore() {
      return this.loaded < (this.allFruits || []).length;
    }
  },

  mounted() {
    // 初始化数据
    this.startBanner();
    this.getBannersFromBackend();
    this.getFruitFromBackend();
    this.getNewsData();
    this.getPromosData();

    // 监听滚动
    window.addEventListener("scroll", this.handleScroll);

    // 登录状态恢复
    const user = localStorage.getItem("user");
    if (user) {
      const userInfo = JSON.parse(user);
      if (userInfo.role === "user") {
        this.isLogin = true;
        this.username = userInfo.username;
      }
    }
  },

  beforeUnmount() {
    clearInterval(this.timer);
    window.removeEventListener("scroll", this.handleScroll);
  },

  methods: {

    /* ================= 促销 ================= */
    async getPromosData() {
      try {
        const res = await axios.get(`${this.baseURL}/promotion`);
        if (res.data.code === 200) {
          this.promos = res.data.promotions || [];
        }
      } catch (e) {
        console.error("促销加载失败", e);
      }
    },

    /* ================= 时间格式化 ================= */
    formatTime(time) {
      if (!time) return "";
      const d = new Date(time);
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    },

    /* ================= 公告 ================= */
    showNews(news) {
      this.currentNews = news;
      this.showModal = true;
    },

    closeModal() {
      this.showModal = false;
      this.currentNews = {};
    },

    async getNewsData() {
      try {
        const res = await axios.get(`${this.baseURL}/news/list`, {
          params: { title: "" }
        });

        if (Array.isArray(res.data)) {
          this.newsList = res.data;
        }
      } catch (e) {
        console.error("公告加载失败", e);
      }
    },

    /* ================= 轮播图 ================= */
    startBanner() {
      this.timer = setInterval(() => {
        this.currentIndex =
          (this.currentIndex + 1) % (this.banners.length || 1);
      }, 3000);
    },

    async getBannersFromBackend() {
      try {
        const res = await axios.get(`${this.baseURL}/configQuery`);
        this.banners = (res.data.configs || []).map(item => ({
          id: item.id,
          img_url: `${this.baseURL}/upload/${item.imgUrl}`
        }));
      } catch (err) {
        console.error("轮播图加载失败", err);
      }
    },

    /* ================= 商品 ================= */
    async getFruitFromBackend() {
      try {
        const res = await axios.get(`${this.baseURL}/fruitQueryList`, {
          params: {
            name: this.searchText,
            minPrice: "",
            maxPrice: ""
          }
        });
        this.allFruits = res.data.fruits || [];
      } catch (err) {
        console.error("水果加载失败", err);
      }
    },

    /* ================= 搜索 ================= */
    search() {
      const key = this.searchText.trim();
      if (!key) return;
      this.$router.push({ path: "/search", query: { keyword: key } });
    },

    /* ================= 懒加载 ================= */
    loadMore() {
      if (this.loading || this.loaded >= this.allFruits.length) return;
      this.loading = true;

      setTimeout(() => {
        this.loaded = Math.min(
          this.loaded + this.loadStep,
          this.allFruits.length
        );
        this.loading = false;
      }, 500);
    },

    handleScroll() {
      const scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
      const windowHeight = window.innerHeight;
      const scrollHeight = document.documentElement.scrollHeight;

      if (scrollTop + windowHeight + 100 >= scrollHeight) {
        this.loadMore();
      }
    },

    /* ================= 加购 ================= */
    addCart(fruitId, quantity = 1) {
      const user = JSON.parse(localStorage.getItem("user"));

      if (!user || !user.id) {
        alert("请先登录");
        this.$router.push("/login");
        return;
      }

      axios.post(`${this.baseURL}/cart`, null, {
        params: {
          action: "add",
          userId: user.id,
          fruitId,
          quantity
        }
      }).then(res => {
        if (res.data.code === 200) {
          alert("加入购物车成功");
          this.cartCount += quantity;
        } else {
          alert(res.data.msg);
        }
      }).catch(() => {
        alert("网络异常");
      });
    },

    /* ================= 登录退出 ================= */
    logout() {
      localStorage.removeItem("user");
      this.isLogin = false;
      this.username = "";
      if (this.$route.path.startsWith("/admin")) {
        this.$router.push("/");
      }
    },

    /* ================= 排序 ================= */
    togglePriceSort() {
      const top = document.documentElement.scrollTop;
      this.sortType = 'price';
      this.clickOrder = null;

      if (!this.priceOrder) this.priceOrder = 'asc';
      else if (this.priceOrder === 'asc') this.priceOrder = 'desc';
      else {
        this.priceOrder = null;
        this.sortType = 'default';
      }

      this.$nextTick(() => window.scrollTo(0, top));
    },

    toggleClickSort() {
      const top = document.documentElement.scrollTop;
      this.sortType = 'click';
      this.priceOrder = null;

      if (!this.clickOrder) this.clickOrder = 'asc';
      else if (this.clickOrder === 'asc') this.clickOrder = 'desc';
      else {
        this.clickOrder = null;
        this.sortType = 'default';
      }

      this.$nextTick(() => window.scrollTo(0, top));
    },

    changeSort(type) {
      const top = document.documentElement.scrollTop;
      this.sortType = type;
      this.priceOrder = null;
      this.clickOrder = null;

      this.$nextTick(() => window.scrollTo(0, top));
    },

    /* ================= 商品详情 ================= */
    async goDetail(fruit) {
      fruit.clicknum = (fruit.clicknum || 0) + 1;

      try {
        await axios.get(`${this.baseURL}/fruitAddClick`, {
          params: { id: fruit.id }
        });
      } catch (err) {
        console.error("点击量更新失败", err);
      }

      const route = this.$router.resolve({
        path: `/fruit-detail/${fruit.id}`
      });

      window.open(route.href, '_blank');
    }
  }
};
</script>

<style>
/* ===== 全局基础 ===== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f5f6f7;
  font-family: Arial, Helvetica, sans-serif;
}

.home {
  width: 100%;
  padding-top: 80px;
}

/* ===== 统一内容宽度容器 ===== */
.container {
  width: 1200px;
  margin: 0 auto;
}

/* ===== header ===== */
.header {
  width: 1200px;
  margin: 15px auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 20px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  gap: 15px;
  position: fixed;
  left: 50%;
  top: 0;
  transform: translateX(-50%);
  z-index: 999;
  margin-top:8px;
}
.logo {
  font-size: 20px;
  font-weight: bold;
  white-space: nowrap;
}
.nav {
  flex: 1;
  display: flex;
  justify-content: center;
  gap: 22px;
  flex-wrap: wrap;
}
.nav a {
  text-decoration: none;
  color: #444;
  font-size: 14px;
  transition: 0.2s;
}
.nav a:hover {
  color: #2ecc71;
}
.user {
  display: flex;
  align-items: center;
  gap: 12px;
  white-space: nowrap;
  font-size: 14px;
}
.search {
  display: flex;
  align-items: center;
  gap: 6px;
}
.search input {
  width: 180px;
  padding: 6px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  outline: none;
}
.search button {
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background: #2ecc71;
  color: #fff;
  cursor: pointer;
}

/* ===== banner ===== */
.banner {
  width: 1200px;
  height: 300px;
  margin: 15px auto;
  overflow: hidden;
  border-radius: 12px;
  position: relative;
}
.banner-box {
  display: flex;
  height: 100%;
  transition: transform 0.5s ease;
}
.banner-box img {
  width: 100%;
  height: 100%;
  flex-shrink: 0;
  object-fit: cover;
  display: block;
}

/* ===== 公告 ===== */
.news {
  width: 1200px;
  margin: 20px auto;
  background: #fff;
  padding: 15px;
  border-radius: 12px;
}
.news h2 {
  margin-bottom: 10px;
}
.news li {
  list-style: none;
  padding: 6px 0;
  border-bottom: 1px solid #eee;
  font-size: 14px;
}

/* ===== 促销 ===== */
.promo {
  width: 1200px;
  margin: 20px auto;
}
.promo-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}
.promo-card {
  background: #fff;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}
.price {
  color: #e74c3c;
  font-weight: bold;
}

/* ===== 商品区 ===== */
.product-section {
  width: 1200px;
  margin: 20px auto;
}
/* 标题+排序同行 */
.product-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}
.sort-buttons {
  display: flex;
  gap: 12px;
}
.sort-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  border: none;
  background: transparent;
  font-size: 15px;
  cursor: pointer;
  color: #333;
}
.sort-btn span {
  font-size: 16px;
  color: #ccc;
  transition: color 0.2s;
}
.sort-btn span.up {
  color: #2ecc71;
}
.sort-btn span.down {
  color: #e74c3c;
}
.sort-btn:hover {
  color: #2ecc71;
}
.sort-btn.active {
  color: #2ecc71;
  font-weight: bold;
}

.product-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
}
.product-card {
  background: #fff;
  padding: 12px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
  transition: 0.2s;
}
.product-card:hover {
  transform: translateY(-3px);
}
.product-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 8px;
}
.product-card h3 {
  font-size: 16px;
  margin: 8px 0;
}
.desc {
  font-size: 12px;
  color: #666;
}
.clicknum {
  font-size: 12px;
  color: #999;
}
.product-card button {
  margin-top: 8px;
  width: 100%;
  padding: 6px;
  border: none;
  border-radius: 6px;
  background: #2ecc71;
  color: #fff;
  cursor: pointer;
}

/* ===== 加载 ===== */
.load-more {
  text-align: center;
  margin: 15px 0;
  color: #888;
}

/* ===== footer ===== */
.footer {
  width: 1200px;
  margin: 30px auto;
  text-align: center;
  color: #999;
  font-size: 12px;
}

/* ===== 响应式 ===== */
@media (max-width: 1200px) {
  .header,
  .banner,
  .news,
  .promo,
  .product-section,
  .footer {
    width: 95%;
  }
  .product-head {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }
  .product-list {
    grid-template-columns: repeat(2, 1fr);
  }
  .promo-list {
    grid-template-columns: repeat(2, 1fr);
  }
  .nav {
    display: none;
  }
}
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: #fff;
  padding: 20px;
  border-radius: 12px;
  width: 500px;
  max-width: 90%;
  box-shadow: 0 2px 10px rgba(0,0,0,0.2);
  position: relative;
}

.modal-content h3 {
  margin-bottom: 12px;
}

.modal-content p {
  max-height: 300px;
  overflow-y: auto;
  margin-bottom: 20px;
}

.modal-content button {
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background: #2ecc71;
  color: #fff;
  cursor: pointer;
}
.news-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
  cursor: pointer;
  transition: all 0.2s;
}

.news-item:hover {
  color: #2ecc71;
  padding-left: 8px;
}

.news-time {
  color: #999;
  font-size: 12px;
  flex-shrink: 0;
  margin-left: 20px;
}
</style>