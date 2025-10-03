<template>
     <div class="video-list">
        <h2>视频列表</h2>
        <!-- 视频网格 -->
        <div class="video-grid" :style="{ height: videos.length > 50 ? `${videos.length * itemHeight}px` : 'auto' }">
            <div 
                v-for="(video, index) in (videos.length > 50 ? visibleVideos : videos)" 
                :key="video.id" 
                class="video-item" 
                @click="playVideo(video)"
                :style="videos.length > 50 ? { 
                    position: 'absolute', 
                    top: `${(Math.floor(scrollTop / itemHeight) + index) * itemHeight}px`,
                    left: '0',
                    right: '0',
                    width: 'auto'
                } : {}"
            >
                <div class="video-thumbnail">
                    <img :src="video.thumbnail" :alt="video.title" loading="lazy">
                    <div class="video-duration">{{ video.duration }}</div>
                </div>
                <h3 class="video-title">{{ video.title }}</h3>
            </div>
        </div>
        <!-- 加载状态 -->
         <div v-if="pagination.isLoading" class="loading">
            <div class="loading-spinner"></div>
            <p>正在加载更多视频...</p>
         </div>
         <!-- 没有更多数据 -->
          <div 
          v-if="!pagination.hasMore && !pagination.isLoading && videos.length > 0"
          class="no-more"
          >
            <p>暂无视频数据所有视频已加载完毕</p>
          </div>
          <!-- 空状态 -->
          <div v-if="videos.length === 0 && !pagination.isLoading" class="empty-state">
            <p>暂无视频数据</p>
          </div>
          <!-- 手动加载更多按钮 -->
          <div v-if="pagination.hasMore && !pagination.isLoading" class="load-more-btn">
            <button @click="loadMoreVideos" class="btn-load-more">
            加载更多视频
            </button>
          </div>
          <div class="video-stats">
            <p>共加载了 <strong>{{ videoStats.totalVideos }}</strong> 个视频</p>
          <p>当前第 <strong>{{ videoStats.currentPage }}</strong> 页，共 <strong>{{ videoStats.totalPages }}</strong> 页</p>
          </div>
</div>

</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted, computed, nextTick } from 'vue';
import axios from 'axios';
// 响应式数据-视频列表
const videos = ref([])
// 响应式数据-分页信息
const pagination = reactive({
    currentPage: 1,//当前页码   
    totalPages: 0,//总页数
    isLoading: false,//是否正在加载
    hasMore: true,//是否还有更多数据
})

// 计算属性优化 - 避免在模板中重复计算
const videoStats = computed(() => ({
    totalVideos: videos.value.length,
    currentPage: pagination.currentPage,
    totalPages: pagination.totalPages
}))

// 请求缓存 - 避免重复请求
const requestCache = new Map()
// API调用函数 - 优化版本
const fetchVideos = async (page = 1) => {
    // 检查缓存
    const cacheKey = `videos_page_${page}`
    if (requestCache.has(cacheKey)) {
        return requestCache.get(cacheKey)
    }

    try {
        pagination.isLoading = true
        // 使用Axios调用真实API - 你要求的API地址
        const response = await axios.get(`/api/videos/?page=${page}`, {
            timeout: 10000, // 10秒超时
            headers: {
                'Cache-Control': 'max-age=300' // 5分钟缓存
            }
        })
        
        // 假设API返回的数据格式如下：
        // {
        //   data: [...], // 视频数组
        //   totalPages: 10,
        //   currentPage: 1
        // }
        
        const result = {
            data: response.data.data || response.data,
            totalPages: response.data.totalPages || 10
        }
        
        // 缓存结果
        requestCache.set(cacheKey, result)
        
        return result
    } catch(error) {
        console.error('获取视频失败:', error)
        // API调用失败时返回空数据
        const errorResult = {
            data: [],
            totalPages: 0
        }
        return errorResult
    } finally {
        pagination.isLoading = false
    }
}
//加载更多视频
const loadMoreVideos = async () => {
    if(pagination.isLoading || !pagination.hasMore) return
    const newPage = pagination.currentPage + 1
    const result = await fetchVideos(newPage)
    if (result.data.length > 0) {
        videos.value = [...videos.value, ...result.data]
        pagination.currentPage = newPage
        pagination.totalPages = result.totalPage
        pagination.hasMore = newPage < result.totalPage
    }else{
        pagination.hasMore = false
    }
}
// 删除旧的handleScroll函数，使用下面优化后的版本
//防抖函数-防止频繁调用
const debounce = (func, wait) => {
  let timeout 
  return function executedFunction(...args){
    clearTimeout(timeout)
    timeout = setTimeout(() => func(...args), wait)
  }
}
//播放视频函数 
const playVideo = (video) => {
  console.log('播放视频:', video.title)
  // 使用更优雅的提示方式
  if (window.confirm(`确定要播放视频: ${video.title}？`)) {
    // 这里可以集成实际的视频播放器
    console.log('开始播放视频:', video)
  }
}

// 虚拟滚动相关
const visibleVideos = ref([])
const containerHeight = ref(0)
const itemHeight = 300 // 每个视频项的高度
const visibleCount = ref(0)
const scrollTop = ref(0)

// 计算可见的视频项
const updateVisibleVideos = () => {
  const start = Math.floor(scrollTop.value / itemHeight)
  const end = Math.min(start + visibleCount.value + 1, videos.value.length)
  visibleVideos.value = videos.value.slice(start, end)
}

// 优化滚动处理
const handleScroll = () => {
  const scrollTopValue = window.pageYOffset || document.documentElement.scrollTop
  const windowHeight = window.innerHeight
  const documentHeight = document.documentElement.scrollHeight
  
  scrollTop.value = scrollTopValue
  
  // 当滚动到距离底部100px时，触发加载
  if (scrollTopValue + windowHeight >= documentHeight - 100) {
    loadMoreVideos()
  }
  
  // 更新可见视频（如果启用虚拟滚动）
  if (videos.value.length > 50) { // 只有视频数量较多时才启用虚拟滚动
    updateVisibleVideos()
  }
}

//使用防抖的滚动处理函数
const debouncedHandleScroll = debounce(handleScroll, 100)
//初始化数据
onMounted(async() => {
    const result = await fetchVideos(1)
    videos.value = result.data
    pagination.totalPages = result.totalPages
    pagination.hasMore = pagination.currentPage < result.totalPages
    
    // 计算可见视频数量
    await nextTick()
    containerHeight.value = window.innerHeight
    visibleCount.value = Math.ceil(containerHeight.value / itemHeight) + 2
    
    // 初始化可见视频
    if (videos.value.length > 50) {
      updateVisibleVideos()
    }
    
    // 添加防抖滚动监听
    window.addEventListener('scroll', debouncedHandleScroll, { passive: true })
})
//组件卸载时移除监听器
onUnmounted(() => {
    window.removeEventListener('scroll', debouncedHandleScroll)
})

</script>

<style scoped>
.video-list {
  padding: 0; /* 移除内边距，让父容器控制间距 */
  width: 100%;
}

.video-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 25px;
  margin-top: 20px;
  position: relative; /* 为虚拟滚动添加相对定位 */
  width: 100%;
  box-sizing: border-box;
  max-width: none; /* 移除最大宽度限制 */
}

/* 视频项样式 */
.video-item {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
  cursor: pointer;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}

.video-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.video-thumbnail {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.video-thumbnail img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.video-duration {
  position: absolute;
  bottom: 8px;
  right: 8px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
}

.video-title {
  padding: 12px;
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: #333;
}

.loading, .no-more {
  text-align: center;
  padding: 20px;
  color: #666;
}

.loading {
  background: #f5f5f5;
  border-radius: 8px;
  margin-top: 20px;
}
/* 加载动画 */
.loading-spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 10px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  background: #f8f9fa;
  border-radius: 8px;
  margin-top: 20px;
}

.loading p {
  margin: 0;
  color: #666;
  font-size: 14px;
}

.no-more {
  text-align: center;
  padding: 30px 20px;
  color: #28a745;
  background: #d4edda;
  border-radius: 8px;
  margin-top: 20px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #6c757d;
  background: #f8f9fa;
  border-radius: 8px;
  margin-top: 20px;
}

.empty-state p {
  font-size: 18px;
  margin: 0;
}
/* 手动加载按钮 */
.load-more-btn {
  text-align: center;
  margin-top: 30px;
}

.btn-load-more {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 25px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.btn-load-more:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-load-more:active {
  transform: translateY(0);
}
.video-stats {
  background: #e9ecef;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
  text-align: center;
}

.video-stats p {
  margin: 5px 0;
  color: #495057;
  font-size: 14px;
}

.video-stats strong {
  color: #667eea;
}
</style>