<template>
	<view class="container">
		<view class="header">
			<view class="user-info">
				<text class="user-name">{{ user.name || '未登录' }}</text>
				<text class="user-dept">{{ user.dept || '-' }}</text>
			</view>
			<view class="date">
				<text>{{ today }}</text>
			</view>
		</view>
		
		<view class="clock-box" @click="handleClockIn">
			<view class="clock-circle" :class="{ 'clocked': isClockedIn }">
				<text class="time">{{ currentTime }}</text>
				<text class="status">{{ isClockedIn ? '已打卡' : (isWorking ? '下班打卡' : '上班打卡') }}</text>
			</view>
		</view>
		
		<view class="info-list">
			<view class="info-item">
				<text class="label">打卡地点</text>
				<text class="value">{{ location || '获取位置中...' }}</text>
			</view>
			<view class="info-item">
				<text class="label">打卡明细</text>
				<text class="value">08:55 上班 | - 下班</text>
			</view>
		</view>
		
		<view v-if="user.role === 'admin'" class="admin-overview">
			<view class="overview-item">
				<text class="ov-val">98%</text>
				<text class="ov-lab">全员打卡率</text>
			</view>
			<view class="overview-item">
				<text class="ov-val danger">3</text>
				<text class="ov-lab">今日迟到</text>
			</view>
			<view class="overview-item">
				<text class="ov-val hl">15</text>
				<text class="ov-lab">待审批日志</text>
			</view>
		</view>

		<view class="nav-grid">
			<view class="nav-item" @click="goLogList">
				<view class="icon log-icon">📋</view>
				<text>{{ user.role === 'admin' ? '全员日志' : '我的日志' }}</text>
			</view>
			<view class="nav-item" @click="goAttendance">
				<view class="icon att-icon">📊</view>
				<text>{{ user.role === 'admin' ? '考勤看板' : '考勤统计' }}</text>
			</view>
			<view class="nav-item" @click="goLog">
				<view class="icon write-icon">📝</view>
				<text>填写日志</text>
			</view>
			<view class="nav-item">
				<view class="icon apply-icon">📅</view>
				<text>申请休假</text>
			</view>
			<view class="nav-item" @click="goFeedback">
				<view class="icon feed-icon">🛠️</view>
				<text>问题反馈</text>
			</view>
			<view class="nav-item" @click="goProfile">
				<view class="icon prof-icon">👤</view>
				<text>个人资料</text>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const user = ref(uni.getStorageSync('user') || {})
const today = ref(new Date().toLocaleDateString())
const currentTime = ref('00:00:00')
const isClockedIn = ref(false)
const isWorking = ref(false)
const location = ref('深圳市南山区南山街道')

onMounted(() => {
	setInterval(() => {
		const now = new Date()
		currentTime.value = now.toTimeString().split(' ')[0]
	}, 1000)
	
	if (!user.value.name) {
		uni.navigateTo({ url: '/pages/login/login' })
	}
})

const handleClockIn = () => {
	uni.showLoading({ title: '打卡中...' })
	setTimeout(() => {
		uni.hideLoading()
		isClockedIn.value = true
		uni.showToast({ title: '打卡成功', icon: 'success' })
	}, 1500)
}

const goLog = () => {
	uni.navigateTo({ url: '/pages/log/log' })
}

const goLogList = () => {
	uni.navigateTo({ url: '/pages/log/logList' })
}

const goAttendance = () => {
	uni.navigateTo({ url: '/pages/mine/attendance' })
}

const goFeedback = () => {
	uni.navigateTo({ url: '/pages/mine/feedback' })
}

const goProfile = () => {
	uni.navigateTo({ url: '/pages/mine/profile' })
}
</script>

<style scoped>
.admin-overview {
	display: flex;
	justify-content: space-around;
	background: #fff;
	padding: 30rpx;
	border-radius: 20rpx;
	margin-bottom: 30rpx;
	box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.05);
}
.overview-item {
	text-align: center;
	display: flex;
	flex-direction: column;
}
.ov-val {
	font-size: 36rpx;
	font-weight: bold;
	color: #007aff;
}
.ov-val.danger { color: #ff4d4f; }
.ov-val.hl { color: #52c41a; }
.ov-lab {
	font-size: 22rpx;
	color: #999;
	margin-top: 10rpx;
}
.container {
	padding: 30rpx;
	background: #f8f8f8;
	min-height: 100vh;
}
.header {
	padding: 40rpx 0;
	display: flex;
	justify-content: space-between;
	align-items: center;
}
.user-name {
	font-size: 40rpx;
	font-weight: bold;
}
.user-dept {
	font-size: 24rpx;
	color: #999;
	margin-left: 20rpx;
}
.clock-box {
	display: flex;
	justify-content: center;
	padding: 100rpx 0;
}
.clock-circle {
	width: 320rpx;
	height: 320rpx;
	border-radius: 50%;
	background: linear-gradient(135deg, #007aff, #0056b3);
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	color: #fff;
	box-shadow: 0 10rpx 40rpx rgba(0, 122, 255, 0.4);
}
.clocked {
	background: #4cd964;
	box-shadow: 0 10rpx 40rpx rgba(76, 217, 100, 0.4);
}
.time {
	font-size: 50rpx;
	font-weight: bold;
}
.status {
	font-size: 28rpx;
	margin-top: 20rpx;
}
.info-list {
	background: #f9f9f9;
	padding: 20rpx;
	border-radius: 20rpx;
	margin-bottom: 40rpx;
}
.info-item {
	padding: 20rpx 0;
	display: flex;
	justify-content: space-between;
}
.nav-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	gap: 20rpx;
}
.nav-item {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 20rpx;
	background: #f0f0f0;
	border-radius: 20rpx;
}
.icon {
	font-size: 50rpx;
	margin-bottom: 10rpx;
}
</style>
