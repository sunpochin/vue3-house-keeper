<script setup>
import Dashboard from './components/Dashboard.vue'
import { Home, Bell, Settings, Activity } from '@lucide/vue'
</script>

<template>
  <div class="app-container">
    <nav class="sidebar glass">
      <div class="logo">
        <Activity :size="32" class="logo-icon" />
        <span class="gradient-text">House Keeper</span>
      </div>
      <div class="nav-links">
        <a href="#" class="nav-item active">
          <Home :size="20" />
          <span>儀表板</span>
        </a>
        <a href="#" class="nav-item">
          <Bell :size="20" />
          <span>警報紀錄</span>
        </a>
        <a href="#" class="nav-item">
          <Settings :size="20" />
          <span>設定</span>
        </a>
      </div>
      <div class="footer">
        <p>v1.0.0</p>
      </div>
    </nav>

    <main class="main-content">
      <header class="top-header">
        <h1>房產監控系統</h1>
        <div class="status-badge">
          <span class="pulse"></span>
          正在連線至後端...
        </div>
      </header>
      
      <Dashboard />
    </main>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
  width: 100%;
}

.sidebar {
  width: 260px;
  height: calc(100vh - 40px);
  margin: 20px;
  display: flex;
  flex-direction: column;
  padding: 24px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 48px;
}

.logo-icon {
  color: #60a5fa;
}

.nav-links {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border-radius: 12px;
  color: #94a3b8;
  text-decoration: none;
  transition: all 0.2s;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.05);
  color: white;
}

.nav-item.active {
  background: rgba(59, 130, 246, 0.1);
  color: #60a5fa;
  border-left: 3px solid #60a5fa;
}

.main-content {
  flex: 1;
  padding: 40px;
  overflow-y: auto;
}

.top-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
}

h1 {
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
}

.status-badge {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(16, 185, 129, 0.1);
  color: #10b981;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 500;
}

.pulse {
  width: 8px;
  height: 8px;
  background: #10b981;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7); }
  70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(16, 185, 129, 0); }
  100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
}

.footer {
  color: #475569;
  font-size: 0.75rem;
  text-align: center;
}
</style>
