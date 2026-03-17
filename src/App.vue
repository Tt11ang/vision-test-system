<template>
  <div class="app-container">
    <!-- 侧边栏导航 -->
    <aside class="sidebar">
      <div class="logo">
        <h1>视力测试系统</h1>
      </div>
      <nav class="menu">
        <el-menu
          :default-active="activeMenu"
          class="el-menu-vertical-demo"
          @select="handleMenuSelect"
        >
          <el-menu-item index="vision-test">
            <span>视力测试</span>
          </el-menu-item>
          <el-menu-item index="test-history">
            <span>测试历史</span>
          </el-menu-item>
          <el-menu-item index="settings">
            <span>系统设置</span>
          </el-menu-item>
        </el-menu>
      </nav>
    </aside>

    <!-- 主内容区 -->
    <main class="main-content">
      <!-- 顶部工具栏 -->
      <header class="top-bar">
        <div class="user-info">
          <el-dropdown>
            <span class="user-name">测试员</span>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item>个人中心</el-dropdown-item>
                <el-dropdown-item>退出登录</el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </header>

      <!-- 内容区域 -->
      <div class="content">
        <!-- 视力测试 -->
        <div v-if="activeMenu === 'vision-test'" class="vision-test-page">
          <VisionTestComponent />
        </div>

        <!-- 测试历史 -->
        <div v-if="activeMenu === 'test-history'" class="test-history">
          <h2>测试历史</h2>
          <el-table :data="testHistoryData" style="width: 100%">
            <el-table-column prop="date" label="测试日期" width="180" />
            <el-table-column prop="leftEye" label="左眼视力" />
            <el-table-column prop="rightEye" label="右眼视力" />
            <el-table-column prop="distance" label="测试距离" />
            <el-table-column prop="chartType" label="视力表类型" />
            <el-table-column label="操作">
              <template #default="scope">
                <el-button size="small" @click="viewDetail(scope.row)">查看详情</el-button>
                <el-button size="small" type="danger" @click="deleteRecord(scope.row.id)">删除</el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>

        <!-- 系统设置 -->
        <div v-if="activeMenu === 'settings'" class="settings">
          <h2>系统设置</h2>
          <el-form label-width="120px">
            <el-form-item label="默认测试距离">
              <el-select v-model="defaultDistance">
                <el-option label="3米" value="3" />
                <el-option label="4米" value="4" />
                <el-option label="5米" value="5" />
              </el-select>
            </el-form-item>
            <el-form-item label="默认视力表类型">
              <el-select v-model="defaultChartType">
                <el-option label="标准对数视力表" value="snellen" />
                <el-option label="E字视力表" value="e" />
              </el-select>
            </el-form-item>
            <el-form-item label="测试结果保存">
              <el-switch v-model="saveResults" />
            </el-form-item>
            <el-form-item>
              <el-button type="primary" @click="saveSettings">保存设置</el-button>
            </el-form-item>
          </el-form>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import VisionTestComponent from './components/VisionTestComponent.vue'

// 导航状态
const activeMenu = ref('vision-test')

// 测试历史数据
const testHistoryData = ref([])

// 从localStorage中加载测试历史记录
const loadTestHistory = () => {
  const testHistory = JSON.parse(localStorage.getItem('testHistory') || '[]')
  testHistoryData.value = testHistory
}

// 组件挂载时加载测试历史记录
loadTestHistory()

// 系统设置
const defaultDistance = ref('5')
const defaultChartType = ref('snellen')
const saveResults = ref(true)

// 从localStorage中加载系统设置
const loadSettings = () => {
  const settings = JSON.parse(localStorage.getItem('settings') || '{}')
  if (settings.defaultDistance) {
    defaultDistance.value = settings.defaultDistance
  }
  if (settings.defaultChartType) {
    defaultChartType.value = settings.defaultChartType
  }
  if (settings.saveResults !== undefined) {
    saveResults.value = settings.saveResults
  }
}

// 组件挂载时加载系统设置
loadSettings()

// 方法
const handleMenuSelect = (key) => {
  activeMenu.value = key
}

const viewDetail = (row) => {
  // 查看详情逻辑
  alert(`查看测试详情: ${row.date}`)
}

const deleteRecord = (id) => {
  // 从localStorage中获取现有的测试历史记录
  const testHistory = JSON.parse(localStorage.getItem('testHistory') || '[]')
  
  // 过滤掉要删除的记录
  const updatedHistory = testHistory.filter(item => item.id !== id)
  
  // 保存到localStorage
  localStorage.setItem('testHistory', JSON.stringify(updatedHistory))
  
  // 更新测试历史数据
  testHistoryData.value = updatedHistory
  
  alert('记录已删除')
}

const saveSettings = () => {
  // 创建设置对象
  const settings = {
    defaultDistance: defaultDistance.value,
    defaultChartType: defaultChartType.value,
    saveResults: saveResults.value
  }
  
  // 保存到localStorage
  localStorage.setItem('settings', JSON.stringify(settings))
  
  alert('设置已保存')
}
</script>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

/* 侧边栏样式 */
.sidebar {
  width: 250px;
  background-color: #f5f7fa;
  border-right: 1px solid #e4e7ed;
  display: flex;
  flex-direction: column;
}

.logo {
  padding: 20px;
  border-bottom: 1px solid #e4e7ed;
}

.logo h1 {
  margin: 0;
  font-size: 20px;
  color: #1890ff;
}

.menu {
  flex: 1;
  padding-top: 20px;
}

/* 主内容区样式 */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.top-bar {
  height: 60px;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 0 20px;
}

.user-info {
  display: flex;
  align-items: center;
}

.content {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

/* 测试历史样式 */
.test-history {
  margin-top: 20px;
}

/* 设置页面样式 */
.settings {
  margin-top: 20px;
  max-width: 600px;
}
</style>