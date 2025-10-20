<template>

    <dv-full-screen-container >
        <!-- 第一行 标题 -->
        <div style="width:100%;height:72px;">
            <dv-border-box-12  style="width:100%;height:100%;">
                标题内容
            </dv-border-box-12>
        </div>

        <!-- 第二行 左右划分 -->
        <div style="width:100%;height:648px;display:flex;justify-content: space-between;">
            <!-- 左侧 -->
            <div style="width:100%;height:648px;box-sizing:border-box;flex:2;">
                <dv-border-box-12  style="width:100%;height:100%;">
                    左侧内容
                </dv-border-box-12>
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
    </dv-full-screen-container>  
        
    

  </template>

<script setup lang="ts">
import { onMounted } from 'vue';
onMounted(() => {
  console.log('Main component mounted');
});
</script>

<style scoped></style>