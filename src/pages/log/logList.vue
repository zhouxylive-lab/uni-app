<template>
	<view class="container">
		<view v-if="user.role === 'admin'" class="admin-header">
			<view class="search-bar">
				<input type="text" v-model="searchQuery" placeholder="搜索员工姓名..." />
				<view class="search-btn">查询</view>
			</view>
			<view class="stats-mini">
				<view class="mini-item">今日已交: <text class="hl">32</text></view>
				<view class="mini-item">未交: <text class="hl danger">16</text></view>
			</view>
		</view>

		<view class="log-list">
			<view class="log-card" v-for="(log, idx) in filteredLogs" :key="idx">
				<view class="card-header">
					<view class="user-info">
						<text class="avatar">{{ log.userName[0] }}</text>
						<text class="name">{{ log.userName }}</text>
						<text class="type">{{ log.type }}</text>
					</view>
					<text class="time">{{ log.time }}</text>
				</view>
				<view class="card-body">
					<text class="content">{{ log.content }}</text>
					<view class="images" v-if="log.images && log.images.length">
						<image v-for="(img, i) in log.images" :key="i" :src="img" mode="aspectFill" />
					</view>
				</view>
				<view class="card-footer" v-if="user.role === 'admin'">
					<view class="btn comment">点评</view>
					<view class="btn liked">👍 已阅</view>
				</view>
			</view>
		</view>
		
		<view class="fab-btn" @click="goAddLog">
			<text class="plus">+</text>
		</view>
	</view>
</template>

<script setup>
import { ref, computed } from 'vue'

const user = ref(uni.getStorageSync('user') || {})
const searchQuery = ref('')

const logs = ref([
	{ 
		userName: '张三', 
		type: '日报', 
		time: '2026-03-27 18:20', 
		content: '完成了保险理赔模块的压力测试，修复了3个高优先级Bug。对接了第三方支付接口的对账逻辑。',
		images: []
	},
	{ 
		userName: '李四', 
		type: '日报', 
		time: '2026-03-27 17:45', 
		content: '整理了下周的展业计划，拜访了3位意向客户。整理了客户反馈的问题集锦。',
		images: ['/static/logo.png']
	},
	{ 
		userName: '王五', 
		type: '周报', 
		time: '2026-03-27 16:30', 
		content: '本周主要工作是开发小程序端首页装饰组件，目前进度80%。另外协助HR部门优化了招聘页面的加载时间。',
		images: []
	}
])

const filteredLogs = computed(() => {
	let result = logs.value
	if (user.value.role !== 'admin') {
		result = logs.value.filter(l => l.userName === user.value.name)
	}
	if (searchQuery.value) {
		result = result.filter(l => l.userName.includes(searchQuery.value))
	}
	return result
})

const goAddLog = () => {
	uni.navigateTo({ url: '/pages/log/log' })
}
</script>

<style scoped>
.container {
	padding: 20rpx;
	background: #f8f8f8;
	min-height: 100vh;
}
.admin-header {
	background: #fff;
	padding: 20rpx;
	border-radius: 15rpx;
	margin-bottom: 20rpx;
}
.search-bar {
	display: flex;
	margin-bottom: 20rpx;
}
.search-bar input {
	flex: 1;
	background: #f0f2f5;
	padding: 15rpx 25rpx;
	border-radius: 10rpx;
	font-size: 28rpx;
}
.search-btn {
	margin-left: 20rpx;
	background: #007aff;
	color: #fff;
	padding: 15rpx 30rpx;
	border-radius: 10rpx;
	font-size: 28rpx;
}
.stats-mini {
	display: flex;
	font-size: 24rpx;
	color: #666;
}
.mini-item { margin-right: 30rpx; }
.hl { font-weight: bold; color: #333; }
.danger { color: #ff4d4f; }

.log-card {
	background: #fff;
	padding: 25rpx;
	border-radius: 20rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.05);
}
.card-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 20rpx;
}
.user-info {
	display: flex;
	align-items: center;
}
.avatar {
	width: 60rpx;
	height: 60rpx;
	background: #007aff;
	color: #fff;
	border-radius: 50%;
	display: flex;
	justify-content: center;
	align-items: center;
	font-size: 28rpx;
	margin-right: 15rpx;
}
.name { font-weight: bold; font-size: 30rpx; }
.type {
	font-size: 22rpx;
	background: #e6f7ff;
	color: #1890ff;
	padding: 2rpx 12rpx;
	border-radius: 6rpx;
	margin-left: 15rpx;
}
.time { font-size: 24rpx; color: #999; }
.content {
	font-size: 28rpx;
	color: #333;
	line-height: 1.6;
	display: block;
}
.images {
	display: flex;
	gap: 10rpx;
	margin-top: 20rpx;
}
.images image {
	width: 150rpx;
	height: 150rpx;
	border-radius: 10rpx;
}
.card-footer {
	border-top: 1px solid #f0f0f0;
	margin-top: 20rpx;
	padding-top: 20rpx;
	display: flex;
	justify-content: flex-end;
	gap: 20rpx;
}
.btn {
	font-size: 26rpx;
	padding: 10rpx 25rpx;
	border-radius: 30rpx;
}
.comment { background: #f0f2f5; color: #666; }
.liked { background: #fff1f0; color: #f5222d; }

.fab-btn {
	position: fixed;
	right: 40rpx;
	bottom: 120rpx;
	width: 100rpx;
	height: 100rpx;
	background: #007aff;
	border-radius: 50%;
	display: flex;
	justify-content: center;
	align-items: center;
	box-shadow: 0 10rpx 30rpx rgba(0,122,255,0.4);
}
.plus { color: #fff; font-size: 60rpx; margin-bottom: 10rpx; }
</style>
