<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { MapPin, TrendingUp, AlertTriangle, Clock } from '@lucide/vue'

const status = ref({
  isRunning: true,
  lastCheck: '10 分鐘前',
  totalProperties: 1,
  totalAlerts: 0
})

const alerts = ref([
  // 預設 Mock 資料
  { id: 1, title: '高雄市左營區優質透天', price: '2,580 萬', source: '591', matchedAt: '2026-05-15 18:30', status: 'new' },
  { id: 2, title: '近捷運站景觀戶', price: '1,850 萬', source: '信義房屋', matchedAt: '2026-05-14 12:15', status: 'old' }
])

const stats = ref([
  { label: '監控中物件', value: '1', icon: MapPin, color: '#3b82f6' },
  { label: '偵測到疑似物件', value: '12', icon: TrendingUp, color: '#a855f7' },
  { label: '今日新增警報', value: '2', icon: AlertTriangle, color: '#f59e0b' },
  { label: '平均掃描週期', value: '15m', icon: Clock, color: '#10b981' }
])

// 繁體中文註解：嘗試從後端 API 獲取資料
onMounted(async () => {
  try {
    // 假設 API 運行在 3000 port (根據 server.js)
    const response = await axios.get('http://localhost:3000/api/v1/alerts', {
      headers: { 'x-api-key': 'your-api-key-here' } // 這裡應該從環境變數讀取
    })
    if (response.data) {
      alerts.value = response.data
    }
  } catch (error) {
    console.error('無法連接至 API:', error)
  }
})
</script>

<template>
  <div class="dashboard-grid">
    <!-- Stats Cards -->
    <div class="stats-row">
      <div v-for="stat in stats" :key="stat.label" class="stat-card glass card">
        <div class="stat-icon" :style="{ backgroundColor: stat.color + '20', color: stat.color }">
          <component :is="stat.icon" :size="24" />
        </div>
        <div class="stat-info">
          <span class="stat-label">{{ stat.label }}</span>
          <span class="stat-value">{{ stat.value }}</span>
        </div>
      </div>
    </div>

    <!-- Main Content Grid -->
    <div class="content-grid">
      <!-- Alerts Table -->
      <div class="alerts-section glass">
        <div class="section-header">
          <h2>最新警報紀錄</h2>
          <button class="btn-refresh">重新整理</button>
        </div>
        <div class="table-container">
          <table class="alerts-table">
            <thead>
              <tr>
                <th>來源</th>
                <th>標題</th>
                <th>價格</th>
                <th>偵測時間</th>
                <th>狀態</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="alert in alerts" :key="alert.id">
                <td><span class="badge source">{{ alert.source }}</span></td>
                <td class="title-cell">{{ alert.title }}</td>
                <td class="price-cell">{{ alert.price }}</td>
                <td class="time-cell">{{ alert.matchedAt }}</td>
                <td>
                  <span :class="['badge', 'status', alert.status]">
                    {{ alert.status === 'new' ? '新發現' : '已查看' }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Target Property Info -->
      <div class="target-section glass">
        <div class="section-header">
          <h2>監控目標</h2>
        </div>
        <div class="property-card">
          <div class="property-image">
             <!-- 繁體中文註解：房產示意圖 -->
            <img src="https://images.unsplash.com/photo-1580587771525-78b9dba3b914?auto=format&fit=crop&q=80&w=400" alt="Target Property" />
          </div>
          <div class="property-details">
            <h3>左營區舊家</h3>
            <p class="address"><MapPin :size="16" /> 高雄市左營區...</p>
            <div class="criteria">
              <span class="tag">高匹配度</span>
              <span class="tag">排除法</span>
            </div>
            <p class="description">正在持續監測各大平台是否出現符合此地址或特徵的賣房資訊。</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dashboard-grid {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.stats-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 24px;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 20px;
}

.stat-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-info {
  display: flex;
  flex-direction: column;
}

.stat-label {
  font-size: 0.875rem;
  color: #94a3b8;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
}

.content-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 32px;
}

.alerts-section, .target-section {
  padding: 24px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

h2 {
  font-size: 1.25rem;
  margin: 0;
}

.table-container {
  overflow-x: auto;
}

.alerts-table {
  width: 100%;
  border-collapse: collapse;
}

.alerts-table th {
  text-align: left;
  color: #475569;
  font-size: 0.875rem;
  padding: 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.alerts-table td {
  padding: 16px 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.title-cell {
  font-weight: 500;
}

.price-cell {
  color: #f59e0b;
  font-weight: 600;
}

.time-cell {
  color: #64748b;
  font-size: 0.875rem;
}

.badge {
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
}

.source {
  background: rgba(96, 165, 250, 0.1);
  color: #60a5fa;
}

.status.new {
  background: rgba(16, 185, 129, 0.1);
  color: #10b981;
}

.status.old {
  background: rgba(148, 163, 184, 0.1);
  color: #94a3b8;
}

.property-card {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.property-image img {
  width: 100%;
  border-radius: 12px;
  object-fit: cover;
  height: 180px;
}

.property-details h3 {
  margin: 0 0 8px 0;
}

.address {
  display: flex;
  align-items: center;
  gap: 4px;
  color: #94a3b8;
  font-size: 0.875rem;
  margin-bottom: 12px;
}

.criteria {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.tag {
  background: rgba(255, 255, 255, 0.05);
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.75rem;
}

.description {
  font-size: 0.875rem;
  color: #64748b;
  line-height: 1.6;
}

@media (max-width: 1024px) {
  .content-grid {
    grid-template-columns: 1fr;
  }
}
</style>
