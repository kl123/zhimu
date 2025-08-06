<template>
  <!-- 标题区域：Lottie + 文字 -->
  <view class="topic">
    <canvas id="lottie_demo" type="2d" style="width: 80px; height: 80px;"></canvas>
    智牧小程序
  </view>
  <!-- 公告通知栏 -->
  <view class="notice">
    <canvas id="lottie_demo2" type="2d" style="width: 100px; height: 80px;"></canvas>
    <text style="color: orange;">[紧急] 3号牛舍温度异常升高！ </text>
  </view>
  <!-- 视频画面区域 -->
  <canvas id="video_canvas" type="2d" class="video-canvas"></canvas>

  <!-- 信箱图标 -->
  <img src="@/static/feed/信箱.png" @click="toPlace()" class="letter">
</template>

<script setup>
import { onMounted } from 'vue';
import lottie from 'lottie-miniprogram';
import lottieJson from '../../static/blackCat.json';
import lottieDanger from '../../static/warning.json';

// WebSocket 地址
const WS_URL = 'ws://82.156.222.207:8888';

let websocket = null;
let canvas = null;
let ctx = null;

// 📦 帧缓冲队列
let frameBuffer = [];
const BUFFER_SIZE = 10; // 缓冲10帧后开始播放
let isPlaying = false;
let playbackInterval = null;

// 上一帧文件路径（用于清理）
let prevFramePath = null;

// 初始化 Lottie 动画
function initLottie() {
  const query = uni.createSelectorQuery();
  query
    .select('#lottie_demo')
    .fields({ node: true, size: true })
    .exec((res) => {
      if (!res[0] || !res[0].node) {
        console.error('获取 lottie canvas 失败');
        return;
      }

      const canvas = res[0].node;
      const context = canvas.getContext('2d');
      lottie.setup(canvas);
      lottie.loadAnimation({
        loop: true,
        autoplay: true,
        animationData: lottieJson,
        rendererSettings: { context },
      });
    });
}

function initLottie2() {
  const query = uni.createSelectorQuery();
  query
    .select('#lottie_demo2')
    .fields({ node: true, size: true })
    .exec((res) => {
      if (!res[0] || !res[0].node) {
        console.error('获取 lottie canvas 失败');
        return;
      }

      const canvas = res[0].node;
      const context = canvas.getContext('2d');
      lottie.setup(canvas);
      lottie.loadAnimation({
        loop: true,
        autoplay: true,
        animationData: lottieDanger,
        rendererSettings: { context },
      });
    });
}

// 初始化视频 Canvas
function initVideoCanvas() {
  const query = uni.createSelectorQuery();
  query
    .select('#video_canvas')
    .fields({ node: true, size: true })
    .exec((res) => {
      if (!res[0] || !res[0].node) {
        console.error('获取视频 canvas 失败');
        return;
      }

      canvas = res[0].node;
      ctx = canvas.getContext('2d');
      canvas.width = res[0].width;
      canvas.height = res[0].height;

      connectWebSocket();
    });
}

// 连接 WebSocket
function connectWebSocket() {
  websocket = uni.connectSocket({
    url: WS_URL,
    success: () => console.log('WebSocket 连接已发起'),
  });

  websocket.onOpen(() => {
    console.log('WebSocket 已连接');
  });

  websocket.onError((err) => {
    console.error('WebSocket 错误:', err);
  });

  websocket.onClose(() => {
    console.log('WebSocket 已关闭');
    // 清理资源
    if (playbackInterval) {
      clearInterval(playbackInterval);
      playbackInterval = null;
    }
    frameBuffer = [];
    isPlaying = false;
    prevFramePath = null;

    // 重连
    setTimeout(connectWebSocket, 3000);
  });

  // 👇 接收图像帧：只缓存，不立即绘制
  websocket.onMessage((res) => {
    if (typeof res.data === 'string') return; // 只处理二进制

    // 缓存帧
    frameBuffer.push(res.data);

    // 缓冲满后开始播放
    if (!isPlaying && frameBuffer.length >= BUFFER_SIZE) {
      startPlayback();
    }
  });
}

// 启动播放（定时从缓冲区取帧）
function startPlayback() {
  if (isPlaying) return;
  isPlaying = true;
  console.log(`🎬 开始播放，当前缓冲 ${frameBuffer.length} 帧`);

  const fps = 30;
  const interval = 1000 / fps; // 每帧33ms

  playbackInterval = setInterval(async () => {
    if (frameBuffer.length === 0) {
      // console.log('⏸️ 帧缓冲为空，暂停播放');
      return;
    }

    const arrayBuffer = frameBuffer.shift();
    try {
      await renderFrame(arrayBuffer);
    } catch (err) {
      console.error('渲染帧失败:', err);
    }
  }, interval);
}

// 渲染单帧：写文件 → 绘制 → 清理旧文件
async function renderFrame(arrayBuffer) {
  const fs = uni.getFileSystemManager();
  const timestamp = Date.now();
  const filePath = `${uni.env.USER_DATA_PATH}/frame_${timestamp}.jpg`;

  // 写入文件
  await new Promise((resolve, reject) => {
    fs.writeFile({
      filePath,
      data: arrayBuffer,
      encoding: 'binary',
      success: resolve,
      fail: reject,
    });
  });

  // 创建图像
  const img = canvas.createImage();
  return new Promise((resolve, reject) => {
    img.onload = () => {
      ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
      
      // 清理上一帧文件（避免占用太多空间）
      if (prevFramePath) {
        fs.unlink({
          filePath: prevFramePath,
          success: () => {},
          fail: err => console.warn('删除旧帧失败:', err)
        });
      }
      prevFramePath = filePath;
      resolve();
    };

    img.onerror = (err) => {
      console.error('图像加载失败:', err);
      reject(err);
    };

    img.src = filePath;
  });
}

//跳转
const toPlace = ()=>{
  console.log("asas");
  uni.navigateTo({
      url: "/pages/news/news"
    });
}
onMounted(() => {
  initLottie();
  initLottie2();
  initVideoCanvas();
});
</script>

<style scoped>
/* 标题栏 */
.topic {
  font-size: 30px;
  color: aqua;
  letter-spacing: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100px;
  width: 100%;
  border-radius: 10px;
  background: linear-gradient(135deg, #269138, #009FFD);
}

.notice{
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 10px;
  height: 70px;
  width: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 10px;
  
}

/* 视频画布 */
.video-canvas {
  margin-top: 10px;
  width: 100%;
  height: 600rpx;
  background-color: #000;
}

/* 信箱图标 */
.letter {
  height: 30px;
  width: 40px;
  position: fixed;
  bottom: 100px;
  right: 10px;
  z-index: 999;
}
</style>