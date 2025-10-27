<template>
  <div class="echarts-map" ref="mapContainer"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import * as echarts from 'echarts';
import china from '@/assets/map/china.json';
// 导入地区编码映射表（用于将地区名称转换为行政编码adcode）
import allAreaCode from '@/assets/map/area-code.json';
import { transform } from 'typescript';


const mapContainer = ref(null);
let mapEcharts = null;


const historyList = ref([  { code: '100000', name: '中国' }]);  // 地图历史记录，初始为中国地图
let clickTimer = null;




onMounted(() => {
  // 检查容器是否存在
  if (mapContainer.value) {
    // 创建ECharts实例，绑定到容器
    mapEcharts = echarts.init(mapContainer.value);
    // 显示加载动画（提升用户体验）
    mapEcharts.showLoading();
    // 初始化中国地图（使用本地数据）
    initMap(china, '100000', '中国', 1);
    // 绑定地图交互事件（单击、双击、漫游）
    bindMapEvents();
  }
});


onUnmounted(() => {
  // 销毁ECharts实例（释放画布资源）
  if (mapEcharts) {
    mapEcharts.dispose();
    mapEcharts = null;
  }
  // 清除可能残留的计时器
  clearTimeout(clickTimer);
});

/**
 * 绑定地图交互事件
 * 统一管理ECharts的事件监听逻辑
 */
function bindMapEvents() {
  
  // 避免在实例未创建时绑定事件
  if (!mapEcharts) return;

  // 单击事件：延迟250ms执行，用于区分双击
  mapEcharts.on('click', (params) => {
    console.log('点击的省份为' + params.name);
    // 清除上一次单击的延迟计时器（防止连续点击冲突）
    clearTimeout(clickTimer);
    // 250ms后执行单击处理逻辑（若250ms内触发双击则会被清除）
    clickTimer = setTimeout(() => handleClick(params), 250);
  });

  // 双击事件：立即执行返回上一级逻辑
  mapEcharts.on('dblclick', (params) => {
    // 清除单击计时器，确保双击时不触发单击逻辑
    clearTimeout(clickTimer);
    handleDblClick(params);
  });

  // 地图漫游事件（缩放/平移时触发）
  // mapEcharts.on('georoam', handleGeoRoam);
}

/**
 * 处理单击事件：进入下一级地图
 * @param {Object} params - ECharts点击事件参数，包含点击区域信息
 */
function handleClick(params) {
  // 从地区编码表中查找与点击名称匹配的区域信息
  // 使用includes模糊匹配（应对名称可能存在的细微差异）
  const areaInfo = allAreaCode.find(item => 
    item.name.includes(params.name)
  );

  // 如果找到对应的区域信息
  if (areaInfo) {
    console.log('进入回去json数据的函数中了 ')
    // 加载该区域的地图数据（传入行政编码adcode）
    loadMap(areaInfo.adcode)
      .then(data => {
        console.log('获取到的数据是'+data);
        // 加载成功后初始化新地图
        initMap(data, areaInfo.adcode, params.name, 0.8);
        // 将新区域添加到历史记录（自动去重）
        addToHistory(areaInfo.adcode, params.name);
      })
      .catch(err => {
        // 加载失败时输出错误信息
        console.error('加载地图失败:', err);
      });
  }
}

/**
 * 处理双击事件：返回上一级地图
 */
function handleDblClick() {
  // 若历史记录只有1条（即当前已是最顶层），提示用户
  if (historyList.value.length <= 1) {
    alert('已经到达最上一级地图了');
    return;
  }

  // 移除当前层级（数组最后一项）
  historyList.value.pop();
  // 获取上一级地图的信息（数组最后一项）
  const lastLevel = historyList.value[historyList.value.length - 1];

  // 特殊处理：如果上一级是中国地图，直接使用本地数据
  if (lastLevel.code === '100000') {
    initMap(china, '100000', '中国', 1);
  } else {
    // 否则加载上一级的地图数据
    loadMap(lastLevel.code)
      .then(data => {
        initMap(data, lastLevel.code, lastLevel.name, 0.8);
      })
      .catch(err => {
        console.error('加载地图失败:', err);
      });
  }
}

/**
 * 处理地图漫游事件（缩放/平移同步）
 * 解决ECharts中geo组件与series组件漫游不同步的问题
 * @param {Object} params - 漫游事件参数，包含缩放/平移信息
 */
function handleGeoRoam(params) {
  if (!mapEcharts) return;

  // 获取当前地图的配置项
  const option = mapEcharts.getOption();
  // 检查配置项是否包含geo和series（防止异常）
  if (!option.geo || !option.series) return;

  // 同步缩放和中心位置
  if (params.zoom != null) {
    // 缩放时：同步geo和series的缩放比例与中心坐标
    option.geo[0].zoom = option.series[0].zoom;
    option.geo[0].center = option.series[0].center;
  } else {
    // 平移时：仅同步中心坐标
    option.geo[0].center = option.series[0].center;
  }

  // 应用更新后的配置项（使同步生效）
  mapEcharts.setOption(option);
}

/**
 * 加载地图GeoJSON数据
 * 从阿里云DataV接口获取，优先尝试_full.json（包含子区域），失败则尝试普通.json
 * @param {String} adcode - 行政区域编码（如110000代表北京市）
 * @returns {Promise} - 包含地图数据的Promise
 */
async function loadMap(adcode) {
  // 定义两种可能的地图数据URL
  const urls = [
    `https://geo.datav.aliyun.com/areas_v3/bound/${adcode}_full.json`, // 包含子区域的详细数据
    `https://geo.datav.aliyun.com/areas_v3/bound/${adcode}.json`       // 基础区域数据
  ];

  // 循环尝试URL，直到成功或全部失败
  for (const url of urls) {
    try {
      // 发起fetch请求
      const response = await fetch(url);
      // 检查HTTP响应状态（200-299为成功）
      if (!response.ok) throw new Error(`HTTP状态码: ${response.status}`);
      // 返回解析后的JSON数据
      return await response.json();
    } catch (err) {
      // 如果是最后一个URL仍失败，则抛出错误
      if (url === urls[urls.length - 1]) {
        throw new Error(`所有地址尝试失败: ${err.message}`);
      }
      // 非最后一个URL失败则继续尝试下一个
    }
  }
}

/**
 * 初始化/更新地图配置
 * 注册地图数据并设置ECharts配置项
 * @param {Object} mapData - 地图GeoJSON数据
 * @param {String} mapName - 地图标识（通常用adcode）
 * @param {String} mapLabel - 地图名称（用于显示）
 */
function initMap(mapData, mapName, mapLabel,zoom) {
  // 实例不存在则退出
  if (!mapEcharts) return;

  // 注册地图：将地图数据与标识绑定（ECharts内部管理）
  echarts.registerMap(mapName, mapData);

  // 定义地图配置项（ECharts的核心配置）
  const options = {
    // 地理坐标系组件（用于定位和显示地图）
    geo: {
      map: mapName,          // 关联已注册的地图标识
      zoom: zoom,               // 初始缩放比例
      roam: false,           // 关闭geo组件自身的漫游（由series控制）
      animation: false,      // 关闭动画（提升性能）
      itemStyle: {           // 区域样式
        areaColor: {         // 区域填充色（径向渐变）
          type: 'radial',    // 径向渐变类型
          x: 0.5, y: 0.5,    // 渐变中心坐标
          r: 0.8,            // 渐变半径
          colorStops: [      // 渐变颜色节点
              { offset: 0, color: 'rgba(147, 235, 248, 1)' }, // 中心颜色
              { offset: 1, color: 'rgba(2, 99, 206, 1)' }    // 边缘颜色
          ],
          globalCoord: false  // 不使用全局坐标
        },
        shadowColor: '#105781', // 区域阴影颜色
        shadowOffsetX: 0,       // 阴影水平偏移
        shadowOffsetY: 15,      // 阴影垂直偏移
        opacity: 0.5  ,         // 区域透明度
      },
    },
    // 系列列表（地图可视化数据）
    series: [
      {
        name: 'map',               // 系列名称
        type: 'map',               // 类型为地图
        zoom: zoom,                  // 初始缩放比例
        map: mapName,              // 关联已注册的地图标识
        selectedMode: false,       // 关闭选中模式（不允许单选/多选）
        roam: false,                // 开启漫游（允许缩放和平移）
        label: {                   // 标签样式（区域名称）
          show: true,              // 显示标签
          color: '#fff0f0'         // 标签颜色
        },
        itemStyle: {               // 区域样式（覆盖geo的配置）
          normal: {
            areaColor: 'rgba(5,135,177,0.6)',
            borderColor: '#1cccff', 
            borderWidth: 1,//隐藏省界线
            borderColor:"#3FBCCE",
            shadowColor: 'rgba(56,192,255,0.3)',
            shadowBlur: 50

          },
          emphasis: {
            areaColor: 'rgba(5,216,252,0.5)',
            label: {
                color: "#ffffff"
            }
          }
        },
        emphasis: {                 // 鼠标 hover 时的样式
          label: {
            color: '#ffffff'        //  hover时标签颜色
          },
          itemStyle: {
            areaColor: '#76bcbc'    // hover时区域颜色
          }
        }
      },
      
    ]
  };

  // 应用配置项，渲染地图
  mapEcharts.setOption(options);
  // 隐藏加载动画（地图渲染完成）
  mapEcharts.hideLoading();
}

/**
 * 添加区域到历史记录（自动去重）
 * @param {String} code - 区域行政编码
 * @param {String} name - 区域名称
 */
function addToHistory(code, name) {
  // 检查历史记录中是否已存在该区域（通过code判断）
  const exists = historyList.value.some(item => item.code === code);
  // 不存在则添加到历史记录
  if (!exists) {
    historyList.value.push({ code, name });
  }
}


const geoCoordMap = {
    "北京": [116.46, 39.92],
    "四川": [104.06, 30.67],
    "浙江": [120.19, 30.26],
    "山东": [117, 36.65],
    "福建": [119.3, 26.08],
    "上海": [121.48, 31.22],
    "重庆": [106.54, 29.59],
    "江西": [115.89, 28.68],
    "广东": [113.23, 23.16],
    "山西": [112.53, 37.87],
    "黑龙江": [126.63, 45.75],
    "陕西": [108.95, 34.27],
    "辽宁": [123.38, 41.8],
    "海南": [110.35, 20.02],
    "湖南": [113, 28.21],
    "宁夏": [106.27, 38.47],
    "河北": [114.48, 38.03],
    "云南": [102.73, 25.04],
    "湖北": [114.31, 30.52],
    "内蒙古": [111.65, 40.82],
    "天津": [117.2, 39.13],
    "贵州": [106.71, 26.57],
    "甘肃": [103.73, 36.03],
    "江苏": [118.78, 32.04],
    "吉林": [125.35, 43.88],
    "河南": [113.65, 34.76],
    "青海": [101.74, 36.56],
    "安徽": [117.27, 31.86],
    "广西": [108.33, 22.84],
    "西藏": [91.11, 29.97],
    "新疆": [87.68, 43.77]
};


//数据部分
const data = [
    {name:"北京",value:88},
    {name:"四川",value:88},
    {name:"浙江",value:87},
    {name:"山东",value:87},
    {name:"福建",value:87},
    {name:"上海",value:87},
    {name:"重庆",value:87},
    {name:"云南",value:87},
    {name:"江西",value:86},
    {name:"广东",value:85},
    {name:"山西",value:84},
    {name:"黑龙江",value:83},
    {name:"陕西",value:83},
    {name:"辽宁",value:82},
    {name:"海南",value:82},
    {name:"湖南",value:82},
    {name:"宁夏",value:82},
    {name:"河北",value:82},
    {name:"湖北",value:81},
    {name:"内蒙古",value:81},
    {name:"天津",value:80},
    {name:"贵州",value:80},
    {name:"甘肃",value:80},
    {name:"江苏",value:80},
    {name:"吉林",value:80},
    {name:"河南",value:79},
    {name:"青海",value:79},
    {name:"广西",value:78},
    {name:"安徽",value:77},
    {name:"新疆",value:76},
    {name:"西藏",value:76}
];

const convertData = function(data) {
    const res = [];
    for (const i = 0; i < data.length; i++) {
        const geoCoord = geoCoordMap[data[i].name];
        if (geoCoord) {
            res.push({
                name: data[i].name,
                value: geoCoord.concat(data[i].value)
            });
        }
    }
    return res;
};
</script>

<style scoped>
/* 地图容器样式 */
.echarts-map {
  /* position: fixed; 固定定位，占满整个视口 */
  top: 0;
  left: 0;
  width: 100%;    /* 宽度100% */
  height: 100%;   /* 高度100% */
  /* 背景图设置 */
  background: url('./image/background.png') no-repeat;
  background-size: cover; /* 背景图自适应容器，保持比例并覆盖 */
  background-color: #76bcbc
}
</style>