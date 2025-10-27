<template>
    <dv-full-screen-container >
        <!-- 第一行 标题 -->
        <div style="width:100%;height:72px;">
            <dv-border-box-12  style="width:100%;height:100%;">
                标题内容
            </dv-border-box-12>
        </div>
        <!-- 主体部分内容 -->
        <div style="width:100%;height:100%;position: relative;">
          <!-- 第二行 左右划分 -->
          <div style="width:100%;height:648px;display:flex;justify-content: space-between;">
              <!-- 左侧容器  设置相对定位，作为子元素的定位参考 -->
              <div style="width:100%;height:648px;box-sizing:border-box;flex:2;position: relative;">
                  <dv-border-box-12  class="map-wrapper">
                    <!-- 这里是echarts地图，世界地图 在该区域全局显示 -->
                    <ChartWorldMap />  
                  </dv-border-box-12>
                  <div  class="left-wrapper">
                    <ListRight />
                  </div>
                   
              </div>

              <!-- 右侧 -->
              <div style="width:100%;height:648px;box-sizing:border-box;flex:1;">
                  <dv-border-box-12  style="width:100%;height:216px;">
                      右侧内容1
                  </dv-border-box-12>
                  <dv-border-box-12  style="width:100%;height:432px;">
                      右侧内容2
                  </dv-border-box-12>
              </div>
          </div>
          <!-- 第三行 左右划分 -->
          <div style="width:100%;height:360px;display:flex;justify-content: space-between;">
              <!-- 左侧 -->
              <div style="width:100%;height:360px;box-sizing:border-box;flex:2;">
                  <dv-border-box-12  style="width:100%;height:100%;">
                      底部左侧内容
                  </dv-border-box-12>
              </div>

              <!-- 右侧 -->
              <div style="width:100%;height:360px;box-sizing:border-box;flex:1;">
                  <dv-border-box-12  style="width:100%;height:100%;">
                      底部右侧内容
                  </dv-border-box-12>
              </div>
          </div>
        </div>
    </dv-full-screen-container>      
</template>

<script setup lang="ts">
import { onMounted } from 'vue';
import ChartWorldMap from './ChartWorldMap.vue';
import ListRight from './ListRight.vue';
onMounted(() => {
  console.log('Main component mounted');
});
</script>

<style scoped>
.map-wrapper {
  width: 100%;
  height: 100%;
  z-index: 1;
}

.left-wrapper {
  /* 关键：基于父容器（左侧flex:2的div）定位 */
  position: absolute;
  top: 30px;
  /* bottom: 20px; */
  right: 0;
  width: 300px; /* 固定宽度，可根据需求调整 */
  height: 90%;
  z-index: 10; /* 确保在地图上方显示 */
  box-shadow: -2px 0 10px rgba(0, 0, 0, 0.3); /* 增加左侧阴影，增强悬浮感 */
  /* 避免超出父容器范围（可选） */
  box-sizing: border-box;
}

/* 确保父容器的定位生效 */
:deep(.left-container) {
  position: relative;
}

</style>