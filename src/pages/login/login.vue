<template>
	<view class="container">
		<view class="login-box">
			<image class="logo" src="/static/logo.png" mode="aspectFit"></image>
			<view class="title">企业打卡系统</view>
			
			<view class="form">
				<view class="form-item">
					<input type="text" v-model="form.username" placeholder="请输入公号/手机号" />
				</view>
				<view class="form-item">
					<input type="password" v-model="form.password" placeholder="请输入密码" />
				</view>
				<view class="form-item picker-item">
					<picker @change="handleRoleChange" :value="roleIndex" :range="roles">
						<view class="uni-input">角色: {{ roles[roleIndex] }}</view>
					</picker>
				</view>
				<button class="login-btn" @click="handleLogin">登录</button>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
	username: '',
	password: ''
})

const roles = ref(['普通员工', '管理员'])
const roleIndex = ref(0)

const handleRoleChange = (e) => {
	roleIndex.value = e.detail.value
}

const handleLogin = () => {
	if (!form.value.username || !form.value.password) {
		uni.showToast({ title: '请输入信息', icon: 'none' })
		return
	}
	uni.showLoading({ title: '登录中...' })
	setTimeout(() => {
		uni.hideLoading()
		// If username is admin, force admin role
		const isAdmin = form.value.username === 'admin' || roleIndex.value === 1
		const selectedRole = isAdmin ? 'admin' : 'employee'
		
		uni.setStorageSync('user', { 
			name: isAdmin ? '管理员王大锤' : '张三', 
			dept: '保险服务部',
			role: selectedRole
		})
		uni.reLaunch({ url: '/pages/index/index' })
	}, 1000)
}
</script>

<style scoped>
.picker-item {
	padding: 20rpx 0;
	border-bottom: 1px solid #ddd;
	text-align: left;
}
.uni-input {
	font-size: 28rpx;
	color: #666;
}
.container {
	display: flex;
	justify-content: center;
	align-items: center;
	height: 100vh;
	background-color: #f5f5f5;
}
.login-box {
	width: 85%;
	background: #fff;
	padding: 40rpx;
	border-radius: 20rpx;
	box-shadow: 0 10rpx 40rpx rgba(0,0,0,0.1);
	text-align: center;
}
.logo {
	width: 150rpx;
	height: 150rpx;
	margin-bottom: 20rpx;
}
.title {
	font-size: 36rpx;
	font-weight: bold;
	color: #333;
	margin-bottom: 60rpx;
}
.form-item {
	margin-bottom: 30rpx;
}
.form-item input {
	width: 100%;
	height: 90rpx;
	border-bottom: 1px solid #ddd;
	padding: 0 20rpx;
	text-align: left;
}
.login-btn {
	margin-top: 50rpx;
	background-color: #007aff;
	color: #fff;
	border-radius: 45rpx;
	height: 90rpx;
	line-height: 90rpx;
}
</style>
