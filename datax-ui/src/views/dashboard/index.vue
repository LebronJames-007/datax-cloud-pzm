<template>
  <div class="dashboard-container">
    <div class="stats-grid">
      <div class="stat-card" v-for="(item, index) in stats" :key="index">
        <div class="stat-info">
          <p class="label">{{ item.label }}</p>
          <p class="value">{{ item.value }}<span class="unit">{{ item.unit }}</span></p>
        </div>
        <div class="icon-box" :style="{ background: item.bg }">
          <i :class="item.icon"></i>
        </div>
      </div>
    </div>

    <div class="middle-row">
      <div class="chart-wrapper main-panel">
        <div class="panel-header">
          <div class="title-wrapper">
            <span class="decorator"></span>
            <span class="title">数据质量多维评估</span>
          </div>
        </div>
        <div ref="qualityChart" class="chart-content"></div>
      </div>
      <div class="chart-wrapper side-panel">
        <div class="panel-header">
          <div class="title-wrapper">
            <span class="decorator"></span>
            <span class="title">资产类别权重</span>
          </div>
        </div>
        <div ref="assetChart" class="chart-content"></div>
      </div>
    </div>

    <div class="bottom-row">
      <div class="panel-header">
        <div class="title-wrapper">
          <span class="decorator"></span>
          <span class="title">全库资产同步概览</span>
        </div>
      </div>
      <el-table :data="staticTable" class="professional-table" size="medium" stripe border>
        <el-table-column prop="source" label="来源系统" width="200" align="center" />
        <el-table-column prop="tableName" label="资产对象" min-width="150" align="center" />
        <el-table-column prop="count" label="静态总量" width="180" align="center">
          <template slot-scope="scope">
            <span class="count-num">{{ scope.row.count }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="updateTime" label="归档日期" width="180" align="center" />
        <el-table-column label="健康度评分" width="500" >
          <template slot-scope="scope">
            <div class="progress-wrapper">
              <el-progress
                :percentage="scope.row.score"
                :color="getProgressColor(scope.row.score)"
                :stroke-width="14"
                stroke-linecap="round"
              ></el-progress>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script>
import * as echarts from 'echarts';

export default {
  name: 'Dashboard',
  data() {
    return {
      stats: [
        { label: '系统接入总数', value: '3', unit: '个', bg: 'linear-gradient(135deg, #0052D9, #409EFF)', icon: 'el-icon-monitor' },
        { label: '元数据表总量', value: '22', unit: '张', bg: 'linear-gradient(135deg, #26C5AD, #67C23A)', icon: 'el-icon-collection' },
        { label: '字段总记录数', value: '1,120', unit: '个', bg: 'linear-gradient(135deg, #FF9F1C, #FFBB00)', icon: 'el-icon-data-analysis' },
        { label: '已发布标准', value: '9', unit: '项', bg: 'linear-gradient(135deg, #7B61FF, #9575CD)', icon: 'el-icon-document-checked' },
        { label: '质量监控规则', value: '13', unit: '条', bg: 'linear-gradient(135deg, #0052D9, #002D7D)', icon: 'el-icon-set-up' },
        { label: '异常数据记录', value: '11201', unit: '条', bg: 'linear-gradient(135deg, #FF4757, #D84315)', icon: 'el-icon-warning-outline' },
        { label: '共享API接口', value: '12', unit: '个', bg: 'linear-gradient(135deg, #00BCD4, #4DD0E1)', icon: 'el-icon-connection' },
        { label: '资产数据总量', value: '4,758,936', unit: '条', bg: 'linear-gradient(135deg, #34495E, #5D6D7E)', icon: 'el-icon-coin' }
      ],
      staticTable: [
        { source: '一卡通系统', tableName: 'ac_basic_card_account_tb', count: '1,997,917', updateTime: '2025-12-20', score: 97 },
        { source: '一卡通系统', tableName: 'ac_basic_person_tb', count: '937,527', updateTime: '2025-12-20', score: 98 },
        { source: '智能调度系统', tableName: 'kf_2024_yeartable', count: '114,366', updateTime: '2025-12-20', score: 99 },
        { source: '机务系统', tableName: '采购记录', count: '16,895', updateTime: '2025-12-20', score: 100 }
      ]
    }
  },
  mounted() {
    this.initCharts();
    window.addEventListener('resize', this.resizeHandler);
  },
  methods: {
    getProgressColor(score) {
      if (score >= 90) return '#26C5AD';
      if (score >= 80) return '#FF9F1C';
      return '#FF4757';
    },
    initCharts() {
      // --- 柱状图：加深坐标轴文字 ---
      const qChart = echarts.init(this.$refs.qualityChart);
      qChart.setOption({
        tooltip: { trigger: 'axis', backgroundColor: '#fff', textStyle: { color: '#333' } },
        grid: { top: '35', left: '10', right: '10', bottom: '10', containLabel: true },
        xAxis: {
          type: 'category',
          data: ['唯一性', '完整性', '准确性', '一致性', '关联性', '及时性'],
          axisLine: { lineStyle: { color: '#909399' } },
          axisTick: { show: false },
          axisLabel: { color: '#333', fontWeight: 'bold', fontSize: 13 } // 显著加深加粗
        },
        yAxis: {
          type: 'value',
          splitLine: { lineStyle: { type: 'dashed', color: '#E4E7ED' } },
          axisLabel: { color: '#333' } // 显著加深
        },
        series: [
          {
            type: 'bar',
            barWidth: '30%',
            itemStyle: { color: 'rgba(0, 82, 217, 0.05)', borderRadius: [10, 10, 0, 0] },
            barGap: '-100%',
            data: [100, 100, 100, 100, 100, 100],
            animation: false
          },
          {
            type: 'bar',
            barWidth: '30%',
            data: [98, 99, 99, 100, 100, 100],
            itemStyle: {
              color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: '#0052D9' },
                { offset: 1, color: '#409EFF' }
              ]),
              borderRadius: [10, 10, 0, 0]
            },
            label: { show: true, position: 'top', color: '#0052D9', fontWeight: 'bold' }
          }
        ]
      });

      // --- 环形图：中心增强 ---
      const aChart = echarts.init(this.$refs.assetChart);
      aChart.setOption({
        title: {
          text: '24',
          subtext: '总资产(项)',
          left: 'center',
          top: '38%',
          textStyle: { fontSize: 22, color: '#333', fontWeight: 'bold' },
          subtextStyle: { fontSize: 13, color: '#333', fontWeight: 500 } // 加深副标题
        },
        legend: {
          bottom: '0',
          icon: 'circle',
          textStyle: { color: '#333', fontWeight: 'bold' } // 加深图例
        },
        series: [{
          type: 'pie',
          radius: ['58%', '75%'],
          center: ['50%', '45%'],
          itemStyle: { borderRadius: 6, borderColor: '#fff', borderWidth: 3 },
          label: { show: false },
          data: [
            { value: 33.33, name: '基础数据', itemStyle: { color: '#0052D9' } },
            { value: 41.67, name: '供应链数据', itemStyle: { color: '#26C5AD' } },
            { value: 8.33, name: '内部工单', itemStyle: { color: '#FF9F1C' } },
            { value: 16.67, name: '消费流水', itemStyle: { color: '#FF4757' } }
          ]
        }]
      });
    },
    resizeHandler() {
      echarts.getInstanceByDom(this.$refs.qualityChart)?.resize();
      echarts.getInstanceByDom(this.$refs.assetChart)?.resize();
    }
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.resizeHandler);
  }
}
</script>

<style lang="scss" scoped>
.dashboard-container {
  padding: 20px;
  background-color: #f0f2f5; // 略微加深背景，增加白色卡片的对比度
  min-height: calc(100vh - 107px);
  display: flex;
  flex-direction: column;
  gap: 20px;
  overflow-x: hidden;
}

/* 卡片样式 */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.stat-card {
  background: #ffffff;
  padding: 24px;
  border-radius: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  border: 1px solid #fff;
  transition: all 0.3s;

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 24px rgba(0, 82, 217, 0.15);
  }

  .label { color: #606266; font-size: 14px; font-weight: 500; margin: 0 0 8px 0; }
  .value {
    font-size: 28px;
    font-weight: 800;
    color: #303133;
    margin: 0;
    .unit { font-size: 13px; margin-left: 4px; color: #909399; font-weight: 400; }
  }
}

.icon-box {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  i { color: #fff; font-size: 24px; }
}

/* 图表容器 */
.middle-row {
  display: flex;
  gap: 20px;
  height: 380px;
}

.chart-wrapper, .bottom-row {
  background: #ffffff;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
}

.main-panel { flex: 1.6; }
.side-panel { flex: 1; }

.panel-header {
  margin-bottom: 20px;
  .title-wrapper {
    display: flex;
    align-items: center;
    .decorator {
      width: 4px;
      height: 18px;
      background: #0052D9;
      margin-right: 12px;
      border-radius: 2px;
    }
    .title { font-size: 17px; font-weight: 700; color: #303133; }
  }
}

.chart-content { flex: 1; }

/* 表格样式 */
.bottom-row { flex: 1; }

.professional-table {
  ::v-deep {
    .el-table__header th {
      background-color: #f5f7fa !important;
      color: #303133;
      font-weight: 700;
      height: 54px; // 增加表头高度
    }
    .el-progress-bar {
      padding-right: 60px; // 为右侧的百分比文字留出固定空间
      margin-right: -60px; // 抵消 padding，确保条能伸得更长
    }
    .el-table__row td {
      height: 60px; // 【关键】增加行高，让居中的内容更有呼吸感
    }
    .count-num {
      font-weight: bold;
      color: #0052D9;
      font-size: 16px;
    }
  }
}
.progress-wrapper {
  padding: 0 15px;
}
</style>
