<template>
	<view class="container">
		<view class="profile-header">
			<view class="avatar-box" @click="changeAvatar">
				<image :src="user.avatar || '/static/logo.png'" mode="aspectFill" />
				<view class="edit-avatar">📷</view>
			</view>
			<text class="user-id">ID: {{ user.id || '240328001' }}</text>
		</view>
		
		<view class="form-card">
			<view class="form-item">
				<text class="label">姓名</text>
				<input type="text" v-model="user.name" placeholder="请输入您的真实姓名" />
			</view>
			
			<view class="form-item">
				<text class="label">部门</text>
				<picker @change="deptChange" :value="deptIdx" :range="deptList">
					<view class="picker-val">{{ deptList[deptIdx] }}</view>
				</picker>
			</view>
			
			<view class="form-item">
				<text class="label">岗位</text>
				<input type="text" v-model="user.post" placeholder="请输入职位信息" />
			</view>
			
			<view class="form-item">
				<text class="label">手机号码</text>
				<input type="number" v-model="user.phone" placeholder="请输入最新的联系电话" />
			</view>
			
			<view class="form-item no-border">
				<text class="label">常用打卡地点</text>
				<view class="location-box">
					<text class="location-val">{{ user.location || '深圳市南山区南山街道' }}</text>
					<text class="update-loc" @click="updateLocation">🔄 更新</text>
				</view>
			</view>
		</view>
		
		<view class="footer">
			<button class="save-btn" @click="saveProfile">保存个人资料</button>
			<text class="logout" @click="logout">退出当前账号</text>
		</view>
	</view>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const user = ref(uni.getStorageSync('user') || {
	name: '林语堂',
	dept: '产品研发部',
	post: '高级前端工程师',
	phone: '13800138000',
	id: '240328001',
	location: '南山智园',
	avatar: ''
})

const deptList = ref(['产品研发部', '市场营销部', '行政管理部', '技术支持部', '人力资源部'])
const deptIdx = ref(0)

onMounted(() => {
	const idx = deptList.value.indexOf(user.value.dept)
	if (idx > -1) deptIdx.value = idx
})

const deptChange = (e) => {
	deptIdx.value = e.detail.value
	user.value.dept = deptList.value[deptIdx.value]
}

const changeAvatar = () => {
	uni.chooseImage({
		count: 1,
		success: (res) => {
			user.value.avatar = res.tempFilePaths[0]
		}
	})
}

const updateLocation = () => {
	uni.getLocation({
		type: 'gcj02',
		success: (res) => {
			user.value.location = `当前位置 (${res.latitude.toFixed(4)}, ${res.longitude.toFixed(4)})`
		}
	})
}

const saveProfile = () => {
	uni.setStorageSync('user', user.value)
	uni.showLoading({ title: '保存中...' })
	setTimeout(() => {
		uni.hideLoading()
		uni.showToast({ title: '资料更新成功', icon: 'success' })
		setTimeout(() => {
			uni.navigateBack()
		}, 1500)
	}, 1000)
}

const logout = () => {
	uni.showModal({
		title: '提示',
		content: '确定要退出登录吗？',
		success: (res) => {
			if (res.confirm) {
				uni.removeStorageSync('user')
				uni.reLaunch({ url: '/pages/login/login' })
			}
		}
	})
}
</script>

<style scoped>
.container {
	padding: 30rpx;
	background: #fcfcfc;
	min-height: 100vh;
}
.profile-header {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 60rpx 0;
}
.avatar-box {
	position: relative;
	width: 180rpx;
	height: 180rpx;
	border-radius: 50%;
	border: 6rpx solid #fff;
	box-shadow: 0 10rpx 30rpx rgba(0,0,0,0.1);
	margin-bottom: 25rpx;
}
.avatar-box image {
	width: 100%;
	height: 100%;
	border-radius: 50%;
}
.edit-avatar {
	position: absolute;
	right: 0;
	bottom: 0;
	background: #007aff;
	width: 50rpx;
	height: 50rpx;
	border-radius: 50%;
	display: flex;
	justify-content: center;
	align-items: center;
	font-size: 24rpx;
	border: 3rpx solid #fff;
}
.user-id {
	font-size: 24rpx;
	color: #999;
}
.form-card {
	background: #fff;
	border-radius: 20rpx;
	padding: 30rpx;
	box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.03);
}
.form-item {
	padding: 30rpx 0;
	border-bottom: 1rpx solid #f0f0f0;
	display: flex;
	justify-content: space-between;
	align-items: center;
}
.no-border {
	border-bottom: none;
}
.label {
	font-size: 28rpx;
	color: #666;
	width: 200rpx;
}
input {
	flex: 1;
	text-align: right;
	font-size: 28rpx;
	color: #333;
}
.picker-val {
	font-size: 28rpx;
	color: #333;
}
.location-box {
	flex: 1;
	display: flex;
	justify-content: flex-end;
	align-items: center;
}
.location-val {
	font-size: 24rpx;
	color: #888;
	margin-right: 15rpx;
}
.update-loc {
	font-size: 24rpx;
	color: #007aff;
}
.footer {
	margin-top: 80rpx;
	display: flex;
	flex-direction: column;
	align-items: center;
}
.save-btn {
	width: 90%;
	height: 90rpx;
	line-height: 90rpx;
	background: #007aff;
	color: #fff;
	border-radius: 45rpx;
	font-weight: bold;
	margin-bottom: 30rpx;
}
.logout {
	font-size: 28rpx;
	color: #ff4d4f;
	padding: 20rpx;
}
</style>
