<template>
  <div class="vision-test">
    <h2>视力测试</h2>
    
    <!-- 测试控制区 -->
    <div class="test-controls">
      <el-form label-width="80px">
        <el-form-item label="测试距离">
          <el-select v-model="testDistance" @change="calculateFontSize">
            <el-option label="3米" value="3" />
            <el-option label="4米" value="4" />
            <el-option label="5米" value="5" />
          </el-select>
        </el-form-item>
        <el-form-item label="视力表类型">
          <el-select v-model="chartType" @change="loadChart">
            <el-option label="标准对数视力表" value="snellen" />
            <el-option label="E字视力表" value="e" />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="startTest">开始测试</el-button>
          <el-button @click="resetTest">重置测试</el-button>
        </el-form-item>
      </el-form>
    </div>
    
    <!-- 视力表显示区 -->
    <div class="chart-container">
      <div class="vision-chart" :style="{ fontSize: fontSize + 'px' }">
        <div v-for="(row, index) in chartData" :key="index" class="chart-row">
          <div class="row-label">{{ row.label }}</div>
          <div class="row-content">
            <span v-for="(char, charIndex) in row.chars" :key="charIndex" class="chart-char" :style="{ transform: 'rotate(' + char.rotation + 'deg)' }">
              E
            </span>
          </div>
        </div>
      </div>
    </div>
    
    <!-- 测试结果区 -->
    <div class="test-result" v-if="testStarted" ref="resultSection">
      <h3>测试结果</h3>
      <el-form label-width="100px">
        <el-form-item label="左眼视力">
          <el-input v-model="leftEyeVision" placeholder="请输入左眼视力" />
        </el-form-item>
        <el-form-item label="右眼视力">
          <el-input v-model="rightEyeVision" placeholder="请输入右眼视力" />
        </el-form-item>
        <el-form-item label="测试时间">
          <el-input v-model="testTime" disabled />
        </el-form-item>
        <el-form-item>
          <el-button type="success" @click="saveResult">保存结果</el-button>
        </el-form-item>
      </el-form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 测试参数
const testDistance = ref('5')
const chartType = ref('snellen')
const testStarted = ref(false)
const fontSize = ref(100)
const resultSection = ref(null)

// 测试结果
const leftEyeVision = ref('')
const rightEyeVision = ref('')
const testTime = ref('')

// 视力表数据
const chartData = ref([
  { label: '4.0', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.1', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.2', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.3', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.4', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.5', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.6', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.7', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.8', chars: ['E', 'E', 'E', 'E'] },
  { label: '4.9', chars: ['E', 'E', 'E', 'E'] },
  { label: '5.0', chars: ['E', 'E', 'E', 'E'] },
  { label: '5.1', chars: ['E', 'E', 'E', 'E'] },
  { label: '5.2', chars: ['E', 'E', 'E', 'E'] }
])

// 计算字体大小
const calculateFontSize = () => {
  // 根据测试距离调整字体大小
  const distance = parseInt(testDistance.value)
  fontSize.value = 100 * (distance / 5)
}

// 加载视力表
const loadChart = () => {
  // 根据选择的视力表类型加载不同的数据
  if (chartType.value === 'snellen') {
    chartData.value = [
      { label: '4.0', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.1', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.2', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.3', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.4', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.5', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.6', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.7', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.8', chars: ['E', 'E', 'E', 'E'] },
      { label: '4.9', chars: ['E', 'E', 'E', 'E'] },
      { label: '5.0', chars: ['E', 'E', 'E', 'E'] },
      { label: '5.1', chars: ['E', 'E', 'E', 'E'] },
      { label: '5.2', chars: ['E', 'E', 'E', 'E'] }
    ]
  } else if (chartType.value === 'e') {
    chartData.value = [
      { label: '0.1', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.12', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.15', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.2', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.25', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.3', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.4', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.5', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.6', chars: ['E', 'E', 'E', 'E'] },
      { label: '0.8', chars: ['E', 'E', 'E', 'E'] },
      { label: '1.0', chars: ['E', 'E', 'E', 'E'] },
      { label: '1.2', chars: ['E', 'E', 'E', 'E'] },
      { label: '1.5', chars: ['E', 'E', 'E', 'E'] }
    ]
  }
  
  // 为每个E字添加方向（旋转角度）
  chartData.value.forEach(row => {
    row.chars = row.chars.map(() => {
      const rotations = [0, 90, 180, 270]
      const randomRotation = rotations[Math.floor(Math.random() * rotations.length)]
      return { rotation: randomRotation }
    })
  })
}

// 开始测试
const startTest = () => {
  testStarted.value = true
  // 设置测试时间
  const now = new Date()
  testTime.value = now.toLocaleString()
  // 滚动到测试结果区域
  setTimeout(() => {
    if (resultSection.value) {
      resultSection.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
  }, 100)
}

// 重置测试
const resetTest = () => {
  testStarted.value = false
  leftEyeVision.value = ''
  rightEyeVision.value = ''
  testTime.value = ''
}

// 保存结果
const saveResult = () => {
  // 创建测试结果对象
  const testResult = {
    id: Date.now(),
    date: testTime.value,
    leftEye: leftEyeVision.value,
    rightEye: rightEyeVision.value,
    distance: testDistance.value + '米',
    chartType: chartType.value === 'snellen' ? '标准对数视力表' : 'E字视力表'
  }
  
  // 从localStorage中获取现有的测试历史记录
  const testHistory = JSON.parse(localStorage.getItem('testHistory') || '[]')
  
  // 添加新的测试结果
  testHistory.push(testResult)
  
  // 保存到localStorage
  localStorage.setItem('testHistory', JSON.stringify(testHistory))
  
  // 显示保存成功的提示
  alert('测试结果已保存')
  
  // 重置测试
  resetTest()
}

// 组件挂载时初始化
onMounted(() => {
  calculateFontSize()
  loadChart()
  // 确保视力表数据正确加载
  console.log('视力表数据:', chartData.value)
})
</script>

<style scoped>
.vision-test {
  padding: 20px;
}

.test-controls {
  background-color: #f5f7fa;
  border-radius: 4px;
  padding: 20px;
  margin-bottom: 20px;
}

.chart-container {
  background-color: white;
  border: 1px solid #e4e7ed;
  border-radius: 4px;
  padding: 40px;
  margin-bottom: 20px;
  text-align: center;
}

.vision-chart {
  display: inline-block;
}

.chart-row {
  display: flex;
  align-items: center;
  margin-bottom: 30px;
  justify-content: center;
}

.row-label {
  width: 60px;
  font-size: 16px;
  font-weight: bold;
  margin-right: 20px;
  text-align: right;
}

.row-content {
  display: flex;
  gap: 20px;
}

.chart-char {
  font-weight: bold;
  font-family: Arial, sans-serif;
  display: inline-block;
  width: 1em;
  height: 1em;
  text-align: center;
  line-height: 1em;
  transform-origin: center;
  margin: 0 10px;
}

.test-result {
  background-color: #f5f7fa;
  border-radius: 4px;
  padding: 20px;
}
</style>