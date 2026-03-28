<template>
	<view class="container">
		<view v-if="user.role === 'admin'" class="admin-panel">
			<view class="selector-box">
				<text class="label">选择员工：</text>
				<picker @change="handleUserChange" :value="userIndex" :range="staffList" range-key="name">
					<view class="picker-value">{{ staffList[userIndex].name }}</view>
				</picker>
			</view>
			
			<view class="admin-summary">
				<view class="summary-card">
					<text class="card-title">全员统计 (本月)</text>
					<view class="card-grid">
						<view class="grid-item">
							<text class="num">48</text>
							<text class="txt">总人数</text>
						</view>
						<view class="grid-item">
							<text class="num danger">5</text>
							<text class="txt">异常打卡</text>
						</view>
						<view class="grid-item">
							<text class="num warning">2</text>
							<text class="txt">缺勤</text>
						</view>
					</view>
				</view>
			</view>
		</view>

		<view class="header">
			<text class="title">{{ user.role === 'admin' ? staffList[userIndex].name + ' 的考勤' : '个人考勤统计' }}</text>
			<view class="stats">
				<view class="stat-item">
					<text class="label">正常(天)</text>
					<text class="value">{{ currentStats.normal }}</text>
				</view>
				<view class="stat-item">
					<text class="label">迟到/早退</text>
					<text class="value danger">{{ currentStats.late }}</text>
				</view>
				<view class="stat-item">
					<text class="label">缺勤</text>
					<text class="value danger">{{ currentStats.absent }}</text>
				</view>
			</view>
		</view>

		<view class="history-list">
			<view class="history-item" v-for="(item, index) in history" :key="index">
				<view class="left">
					<text class="date">{{ item.date }}</text>
					<text class="week">{{ item.week }}</text>
				</view>
				<view class="right">
					<view class="record">
						<text class="time">上班 {{ item.onTime }}</text>
						<text class="status" :class="item.onStatus === '正常' ? 'success' : 'danger'">{{ item.onStatus }}</text>
					</view>
					<view class="record">
						<text class="time">下班 {{ item.offTime }}</text>
						<text class="status" :class="item.offStatus === '正常' ? 'success' : 'danger'">{{ item.offStatus }}</text>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const user = ref(uni.getStorageSync('user') || {})
const userIndex = ref(0)
const staffList = ref([
	{ name: '张三', stats: { normal: 21, late: 1, absent: 0 } },
	{ name: '李四', stats: { normal: 19, late: 3, absent: 1 } },
	{ name: '王五', stats: { normal: 22, late: 0, absent: 0 } }
])

const currentStats = ref(staffList.value[0].stats)

const history = ref([
	{ date: '03-27', week: '周五', onTime: '08:55', onStatus: '正常', offTime: '18:05', offStatus: '正常' },
	{ date: '03-26', week: '周四', onTime: '09:05', onStatus: '迟到', offTime: '18:10', offStatus: '正常' },
	{ date: '03-25', week: '周三', onTime: '08:50', onStatus: '正常', offTime: '18:00', offStatus: '正常' },
	{ date: '03-24', week: '周二', onTime: '08:58', onStatus: '正常', offTime: '18:15', offStatus: '正常' },
	{ date: '03-23', week: '周一', onTime: '08:45', onStatus: '正常', offTime: '17:55', offStatus: '正常' }
])

onMounted(() => {
	if (user.value.role === 'admin') {
		currentStats.value = staffList.value[userIndex.value].stats
	} else {
		currentStats.value = { normal: 21, late: 1, absent: 0 }
	}
})

const handleUserChange = (e) => {
	userIndex.value = e.detail.value
	currentStats.value = staffList.value[userIndex.value].stats
	// Mock refreshing data...
}
</script>


<style scoped>
.container {
	padding: 30rpx;
	background: #f5f5f5;
	min-height: 100vh;
}
.admin-panel {
	margin-bottom: 30rpx;
}
.selector-box {
	background: #fff;
	padding: 20rpx 30rpx;
	border-radius: 20rpx;
	display: flex;
	align-items: center;
	margin-bottom: 20rpx;
}
.selector-box .label {
	font-size: 28rpx;
	color: #666;
}
.picker-value {
	font-size: 28rpx;
	color: #007aff;
	font-weight: bold;
}
.summary-card {
	background: #fff;
	padding: 30rpx;
	border-radius: 20rpx;
}
.card-title {
	font-size: 28rpx;
	font-weight: bold;
	color: #333;
	margin-bottom: 20rpx;
	display: block;
}
.card-grid {
	display: flex;
	justify-content: space-around;
	text-align: center;
}
.grid-item {
	display: flex;
	flex-direction: column;
}
.grid-item .num {
	font-size: 36rpx;
	font-weight: bold;
	color: #007aff;
}
.grid-item .num.danger { color: #ff4d4f; }
.grid-item .num.warning { color: #faad14; }
.grid-item .txt {
	font-size: 22rpx;
	color: #999;
	margin-top: 5rpx;
}
.header {
	background: #fff;
	padding: 30rpx;
	border-radius: 20rpx;
	margin-bottom: 30rpx;
}
.title {
	font-size: 36rpx;
	font-weight: bold;
	display: block;
	margin-bottom: 40rpx;
}
.stats {
	display: flex;
	justify-content: space-around;
	text-align: center;
}
.stat-item {
	display: flex;
	flex-direction: column;
}
.stat-item .label {
	font-size: 24rpx;
	color: #999;
	margin-bottom: 10rpx;
}
.stat-item .value {
	font-size: 40rpx;
	font-weight: bold;
}
.stat-item .danger {
	color: #ff4d4f;
}
.history-list {
	background: #fff;
	padding: 0 30rpx;
	border-radius: 20rpx;
}
.history-item {
	display: flex;
	padding: 30rpx 0;
	border-bottom: 1px solid #eee;
}
.history-item .left {
	width: 150rpx;
	display: flex;
	flex-direction: column;
	border-right: 1px solid #eee;
}
.history-item .date {
	font-size: 32rpx;
	font-weight: bold;
}
.history-item .week {
	font-size: 24rpx;
	color: #999;
}
.history-item .right {
	flex: 1;
	padding-left: 40rpx;
}
.history-item .record {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 10rpx;
}
.history-item .time {
	font-size: 28rpx;
	color: #333;
}
.history-item .status {
	font-size: 24rpx;
	padding: 4rpx 10rpx;
	border-radius: 6rpx;
}
.history-item .success {
	color: #4cd964;
	background: #e1f7e7;
}
</style>
