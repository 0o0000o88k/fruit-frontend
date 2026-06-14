<template>
  <div class="search-page">

    <!-- ================= 返回按钮 ================= -->
    <div style="margin-bottom:12px">
      <button
        @click="$router.push('/')"
        style="padding:5px 12px;border:none;background:#ccc;border-radius:6px;cursor:pointer"
      >
        ← 返回首页
      </button>
    </div>

    <!-- ================= 搜索区域 ================= -->
    <div class="search-box">

      <!-- 搜索输入框 -->
      <input
        v-model="keyword"
        type="text"
        placeholder="搜索水果..."
        @keyup.enter="doSearch"
      />

      <!-- 搜索按钮 -->
      <button @click="doSearch">搜索</button>

    </div>

    <!-- ================= 搜索结果 ================= -->
    <div class="result">

      <!-- 标题 -->
      <h2 v-if="keyword">
        搜索结果：{{ keyword }}
      </h2>

      <p v-else>
        全部水果
      </p>

      <!-- ================= 水果列表 ================= -->
      <div class="fruit-list">

        <div
          class="fruit-card"
          v-for="f in filteredFruits"
          :key="f.id"
        >

          <!-- 图片 -->
          <img
            :src="f.picture ? `${baseURL}/upload/${f.picture}` : defaultImg"
          />

          <!-- 名称 -->
          <h3>{{ f.name }}</h3>

          <!-- 价格 -->
          <p class="price">￥{{ f.price }}</p>

          <!-- 描述 -->
          <p class="desc">{{ f.detail }}</p>

        </div>

        <!-- 空结果提示 -->
        <p v-if="filteredFruits.length === 0 && keyword">
          没有找到相关水果 😢
        </p>

      </div>

    </div>

  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: "SearchView",

  data() {
    return {

      /**
       * 后端接口地址
       */
      baseURL: "http://localhost:8082/fruit-backend",

      /**
       * 搜索关键词
       */
      keyword: "",

      /**
       * 默认图片
       */
      defaultImg: "https://picsum.photos/200/150",

      /**
       * 水果列表数据
       */
      fruitList: []
    };
  },

  computed: {

    /**
     * 当前展示列表（可扩展过滤逻辑）
     */
    filteredFruits() {
      return this.fruitList
    }
  },

  mounted() {

    // 初始化关键词（从路由获取）
    this.keyword = this.$route.query.keyword || ""

    // 初始加载数据（空=全部）
    this.getSearchData()
  },

  watch: {

    /**
     * 路由参数变化监听
     */
    "$route.query.keyword"(val) {
      this.keyword = val || ""
      this.getSearchData()
    },

    /**
     * 输入框变化自动搜索
     */
    keyword() {
      this.getSearchData()
    }
  },

  methods: {

    /* ================= 获取搜索数据 ================= */
    async getSearchData() {
      try {
        const res = await axios.get(
          `${this.baseURL}/fruitQueryList`,
          {
            params: {
              name: this.keyword,
              minPrice: "",
              maxPrice: ""
            }
          }
        )

        this.fruitList = res.data.fruits || []

      } catch (err) {
        console.error(err)
        this.fruitList = []
      }
    },

    /* ================= 执行搜索 ================= */
    doSearch() {

      const key = this.keyword.trim()

      // 空关键词 → 显示全部
      if (!key) {
        this.$router.push({ path: "/search" })
        return
      }

      // 带关键词跳转
      this.$router.push({
        path: "/search",
        query: { keyword: key }
      })
    }
  }
};
</script>

<style scoped>
/* ================= 页面布局 ================= */
.search-page {
  width: 1200px;
  margin: 20px auto;
  font-family: Arial, Helvetica, sans-serif;
}

/* ================= 搜索框 ================= */
.search-box {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 20px;
}

/* 输入框 */
.search-box input {
  flex: 1;
  padding: 6px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  outline: none;
}

/* 按钮 */
.search-box button {
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background: #2ecc71;
  color: #fff;
  cursor: pointer;
}

.search-box button:hover {
  background: #27ae60;
}

/* ================= 水果列表 ================= */
.fruit-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

/* 单个卡片 */
.fruit-card {
  background: #fff;
  padding: 12px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
  text-align: center;
}

/* 图片 */
.fruit-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 8px;
}

/* 标题 */
.fruit-card h3 {
  font-size: 16px;
  margin: 8px 0;
}

/* 价格 */
.price {
  color: #e74c3c;
  font-weight: bold;
}

/* 描述 */
.desc {
  font-size: 12px;
  color: #666;
}
</style>