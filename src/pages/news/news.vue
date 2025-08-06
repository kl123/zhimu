<template>
  <view class="mailbox-container">
    <!-- 顶部导航栏 -->
    <view class="tab-header">
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'environment' }"
        @click="switchTab('environment')">
        环境消息预警
      </view>
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'animal' }"
        @click="switchTab('animal')">
        动物安全预警
      </view>
    </view>
  
    <!-- 消息列表区域 -->
    <view class="mail-list-container">
      <view class="mail-list">
        <view v-for="mail in displayedMails" :key="mail.id" @click="openMail(mail)"
          class="mail-card"
          :class="[
            mail.level === 'danger' ? 'danger-mail' : '',
            mail.solved !== 'true' ? 'mail-unread' : 'mail-read'
          ]">
          <!-- 小红点提示 -->
          <view v-if="mail.solved !== 'true'" class="mail-dot"></view>
          <view class="mail-content-row">
            <text class="mail-content">{{ mail.content }}</text>
            <text v-if="mail.level === 'danger'" class="mail-danger-tag">危险</text>
          </view>
          <view class="mail-date">{{ formatTime(mail.createTime) }}</view>
        </view>
      </view>
      <view v-if="displayedMails.length === 0" class="mail-empty">暂无消息</view>
    </view>
  
    <!-- 消息详情弹窗 -->
    <view v-if="showDetail && currentMail" class="mail-detail-mask" @click.self="closeDetail">
      <view class="mail-detail-box">
        <view class="mail-detail-title">ID: {{ currentMail.id }}</view>
        <view class="mail-detail-date">类型: {{ currentMail.type || '-' }} | 等级: {{ currentMail.level || '-' }}</view>
        <view class="mail-detail-content">内容: {{ currentMail.content }}</view>
        <view class="mail-detail-date">创建时间: {{ formatTime(currentMail.createTime) }}</view>
        <view class="mail-detail-date" v-if="currentMail.solved === 'true' && currentMail.solveTime">解决时间: {{ formatTime(currentMail.solveTime) }}</view>
        <view class="mail-detail-status">
          状态: 
          <text :class="currentMail.solved === 'true' ? 'status-solved' : 'status-unsolved'">
            {{ currentMail.solved === 'true' ? '已处理' : '未处理' }}
          </text>
        </view>
        
        <!-- 只有当消息未处理时才显示处理按钮 -->
        <view v-if="currentMail.solved !== 'true'" class="action-buttons">
          <button class="btn-solve" @click="handleSolve">确认处理</button>
          <button class="btn-cancel" @click="closeDetail">暂不处理</button>
        </view>
        <button v-else class="mail-detail-close" @click="closeDetail">关闭</button>
      </view>
    </view>
  </view>
  </template>
  
  <script>
  // 信箱页面逻辑
  export default {
    data() {
      return {
        mails: [], // 消息列表
        showDetail: false, // 是否显示详情弹窗
        currentMail: null, // 当前选中的消息
        activeTab: 'environment', // 当前激活的标签页
        processing: false // 防止重复提交
      }
    },
    onLoad() {
      this.fetchMails();
      // 启动定时器定时拉取新消息
      this.timer = setInterval(() => {
        this.fetchMails(true);
      }, 5000); // 每5秒拉取一次
    },
    onUnload() {
      // 页面卸载时清理定时器
      if (this.timer) clearInterval(this.timer);
    },
    computed: {
      // 根据当前激活的标签页显示对应的消息，并按危险等级排序
      displayedMails() {
        // 先筛选出当前标签页类型的消息
        const filteredMails = this.mails.filter(m => m.type === this.activeTab);
        
        // 再按危险等级排序：危险消息在前，普通消息在后
        const dangerList = filteredMails.filter(m => m.level === 'danger');
        const normalList = filteredMails.filter(m => m.level !== 'danger');
        
        return [...dangerList, ...normalList];
      }
    },
    methods: {
      // 切换标签页
      switchTab(tab) {
        this.activeTab = tab;
      },
      // 获取消息列表
      async fetchMails(isInterval = false) {
        try {
          const res = await uni.request({
            url: 'http://127.0.0.1:8084/wechat/conditionSelectMessage',
            method: 'POST',
            data: {}
          });
  
          console.log('完整响应:', res);
          console.log('完整 data:', JSON.parse(JSON.stringify(res.data)));
  
          const data = res.data;
  
          // 判断是否成功获取数据
          if (data && data.code === 1 && Array.isArray(data.data)) {
            let list = data.data.map((item, index) => ({
              id: item.id || index + 1,
              content: item.content || '无内容',
              level: item.level || '',
              type: item.type || '',
              solved: item.solved || 'false',
              createTime: item.createTime || new Date().toISOString(),
              solveTime: item.solveTime || null
            }));
  
            if (isInterval) {
              // 只追加新消息，已有消息不刷新，保留本地已读状态
              const oldMails = this.mails.slice();
              const oldIds = oldMails.map(m => m.id);
              // 新消息：后端返回但本地没有的
              const newMails = list.filter(m => !oldIds.includes(m.id));
              // 合并，已读状态优先本地
              const mergedMails = [...oldMails];
              newMails.forEach(m => mergedMails.push(m));
              this.mails = mergedMails;
            } else {
              // 首次加载，直接赋值
              this.mails = list;
            }
  
            console.log('最终 mails:', this.mails);
          } else {
            uni.showToast({ title: '消息获取失败', icon: 'none' });
            console.warn('后端返回非预期格式:', data);
          }
        } catch (e) {
          console.error('请求异常:', e);
          if (!isInterval) uni.showToast({ title: '网络错误', icon: 'none' });
        }
      },
      // 时间格式化方法
      formatTime(timeStr) {
        if (!timeStr) return '-';
        const d = new Date(timeStr);
        if (isNaN(d.getTime())) return timeStr;
        const pad = n => n < 10 ? '0' + n : n;
        return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
      },
      // 点击消息，显示详情弹窗
      openMail(mail) {
        this.currentMail = { ...mail }; // 创建副本，避免直接修改原对象
        this.showDetail = true;
      },
      // 处理消息 - 用户点击"确认处理"按钮
      async handleSolve() {
        if (this.processing) return; // 防止重复提交
        
        // 显示加载提示
        uni.showLoading({ title: '处理中...' });
        
        try {
          // 更新本地状态
          this.currentMail.solved = 'true';
          this.currentMail.solveTime = new Date().toISOString();
          
          // 更新列表中的对应消息
          const mailIndex = this.mails.findIndex(m => m.id === this.currentMail.id);
          if (mailIndex !== -1) {
            this.mails[mailIndex].solved = 'true';
            this.mails[mailIndex].solveTime = new Date().toISOString();
          }
          
          // 发送请求更新后台状态
          await this.updateMessageStatus(this.currentMail.id);
          
        } catch (e) {
          console.error('处理消息异常:', e);
          // 如果出现异常，恢复状态
          this.currentMail.solved = 'false';
          this.currentMail.solveTime = null;
          const mailIndex = this.mails.findIndex(m => m.id === this.currentMail.id);
          if (mailIndex !== -1) {
            this.mails[mailIndex].solved = 'false';
            this.mails[mailIndex].solveTime = null;
          }
          uni.showToast({ 
            title: '操作失败', 
            icon: 'none',
            duration: 3000
          });
        } finally {
          uni.hideLoading();
          this.processing = false;
        }
      },
      // 更新消息状态到后台
      async updateMessageStatus(messageId) {
        if (this.processing) return; // 防止重复提交
        
        this.processing = true;
        try {
          console.log('准备发送更新请求:', {
            url: 'http://127.0.0.1:8084/wechat/reviseMessageById',
            data: {
              id: messageId,
              solved: 'true',
              solveTime: new Date().toISOString()
            }
          });
          
          const res = await uni.request({
            url: 'http://127.0.0.1:8084/wechat/reviseMessageById',
            method: 'POST',
            data: {
              id: messageId,
              solved: 'true',
              solveTime: new Date().toISOString()
            },
            header: {
              'Content-Type': 'application/json'
            }
          });
          
          console.log('更新请求响应:', res);
          
          const data = res.data;
          if (data && data.code !== 1) {
            console.warn('更新消息状态失败:', data.msg || '未知错误');
            // 如果更新失败，可以考虑将状态改回未处理
            const mail = this.mails.find(m => m.id === messageId);
            if (mail) {
              mail.solved = 'false';
              mail.solveTime = null;
            }
            uni.showToast({ title: '状态更新失败', icon: 'none' });
          } else {
            console.log('消息状态更新成功');
            uni.showToast({ title: '已处理', icon: 'success' });
          }
        } catch (e) {
          console.error('更新消息状态请求异常:', e);
          // 如果请求异常，将状态改回未处理
          const mail = this.mails.find(m => m.id === messageId);
          if (mail) {
            mail.solved = 'false';
            mail.solveTime = null;
          }
          uni.showToast({ 
            title: '网络错误或接口不可达', 
            icon: 'none',
            duration: 3000
          });
        } finally {
          this.processing = false;
        }
      },
      // 关闭详情弹窗
      closeDetail() {
        this.showDetail = false;
        this.currentMail = null;
      }
    }
  }
  </script>
  
  <style scoped>
  .mailbox-container {
    padding: 0 60rpx 40rpx 60rpx;
    min-height: 100vh;
    background: #fff;
  }
  
  /* 顶部导航栏样式 */
  .tab-header {
    display: flex;
    height: 80rpx;
    background: #f8f8f8;
    border-radius: 12rpx;
    margin: 40rpx 0;
    overflow: hidden;
  }
  
  .tab-item {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 30rpx;
    color: #666;
    transition: all 0.3s;
  }
  
  .tab-item.active {
    background: #3cc51f;
    color: #fff;
    font-weight: bold;
  }
  
  .mailbox-header {
    padding: 40rpx 0 20rpx 0;
    text-align: center;
  }
  .mailbox-title {
    font-size: 40rpx;
    font-weight: bold;
    color: #333;
  }
  .mail-list-container {
    margin-top: 40rpx;
  }
  .mail-list {
    display: flex;
    flex-direction: column;
    gap: 32rpx;
    margin: 0;
    padding: 0;
  }
  .mail-card {
    background: #f7f8fa;
    border-radius: 24rpx;
    box-shadow: 0 8rpx 32rpx rgba(0,0,0,0.10);
    padding: 40rpx 36rpx 32rpx 36rpx;
    transition: box-shadow 0.2s, background 0.2s;
    cursor: pointer;
    position: relative;
    min-height: 100rpx;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  /* 危险消息红色 */
  .danger-mail {
    color: #e53935;
    font-weight: bold;
    background: #fff1f0;
  }
  /* 未读消息高亮（与危险消息样式可叠加） */
  .mail-unread {
    background: #fffbe6;
    color: #e6a23c;
    font-weight: bold;
  }
  /* 已读消息样式 */
  .mail-read {
    background: #fff;
    color: #444;
  }
  .mail-content-row {
    display: flex;
    align-items: center;
  }
  .mail-content {
    font-size: 30rpx;
    color: #444;
    flex: 1;
  }
  .mail-danger-tag {
    font-size: 24rpx;
    color: #fff;
    background: #e53935;
    border-radius: 8rpx;
    padding: 2rpx 12rpx;
    margin-left: 16rpx;
  }
  .mail-date {
    font-size: 24rpx;
    color: #aaa;
    text-align: right;
    margin-top: 8rpx;
  }
  .mail-empty {
    text-align: center;
    color: #bbb;
    font-size: 28rpx;
    margin-top: 60rpx;
  }
  .mail-detail-mask {
    position: fixed;
    left: 0;
    top: 0;
    width: 100vw;
    height: 100vh;
    background: rgba(0,0,0,0.3);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .mail-detail-box {
    background: #fff;
    border-radius: 20rpx;
    padding: 48rpx 36rpx 36rpx 36rpx;
    min-width: 500rpx;
    max-width: 90vw;
    box-shadow: 0 8rpx 32rpx rgba(0,0,0,0.12);
    position: relative;
  }
  .mail-detail-title {
    font-size: 36rpx;
    font-weight: bold;
    color: #222;
    margin-bottom: 12rpx;
  }
  .mail-detail-date {
    font-size: 24rpx;
    color: #aaa;
    margin-bottom: 24rpx;
  }
  .mail-detail-content {
    font-size: 30rpx;
    color: #444;
    margin-bottom: 32rpx;
  }
  .mail-detail-status {
    font-size: 28rpx;
    color: #666;
    margin-bottom: 32rpx;
  }
  .status-solved {
    color: #3cc51f;
    font-weight: bold;
  }
  .status-unsolved {
    color: #e53935;
    font-weight: bold;
  }
  .action-buttons {
    display: flex;
    gap: 20rpx;
    margin-bottom: 20rpx;
  }
  .btn-solve {
    flex: 1;
    background: #3cc51f;
    color: #fff;
    border: none;
    border-radius: 12rpx;
    font-size: 30rpx;
    padding: 16rpx 0;
    margin: 0;
  }
  .btn-cancel {
    flex: 1;
    background: #ccc;
    color: #333;
    border: none;
    border-radius: 12rpx;
    font-size: 30rpx;
    padding: 16rpx 0;
    margin: 0;
  }
  .mail-detail-close {
    width: 100%;
    background: #3cc51f;
    color: #fff;
    border: none;
    border-radius: 12rpx;
    font-size: 30rpx;
    padding: 16rpx 0;
    margin: 0;
  }
  .mailbox-header-fixed {
    position: sticky;
    top: 0;
    left: 0;
    width: 100%;
    background: #fff;
    z-index: 100;
    padding: 40rpx 0 20rpx 0;
    text-align: center;
    box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
  }
  .mail-dot {
    position: absolute;
    top: 18rpx;
    right: 24rpx;
    width: 18rpx;
    height: 18rpx;
    background: #e53935;
    border-radius: 50%;
    z-index: 2;
    box-shadow: 0 2rpx 8rpx rgba(229,57,53,0.18);
    border: 2rpx solid #fff;
  }
  </style>