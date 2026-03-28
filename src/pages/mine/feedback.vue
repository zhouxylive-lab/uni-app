<template>
	<view class="container">
		<view class="form">
			<view class="form-item textarea-item">
				<text class="label">反馈内容</text>
				<textarea v-model="content" placeholder="请详细描述您遇到的问题或建议..." />
			</view>
			
			<view class="form-item">
				<text class="label">拍照/上传附件</text>
				<view class="image-list">
					<view class="image-item" v-for="(img, idx) in imageList" :key="idx">
						<image :src="img" mode="aspectFill" @click="previewImage(img)" />
						<view class="delete-icon" @click.stop="removeImage(idx)">×</view>
					</view>
					<view class="upload-btn" @click="takePhoto" v-if="imageList.length < 5">
						<view class="camera-icon">📷</view>
						<text class="plus">+</text>
					</view>
				</view>
				<view class="tip">点击图标直接拍照或从相册选择</view>
			</view>
			
			<view class="form-item">
				<text class="label">联系方式</text>
				<input type="text" v-model="contact" placeholder="手机号/微信号 (选填)" />
			</view>
			
			<button class="submit-btn" @click="submit">提交反馈</button>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue'

const content = ref('')
const contact = ref('')
const imageList = ref([])

const takePhoto = () => {
	uni.chooseImage({
		count: 5 - imageList.value.length,
		sourceType: ['camera', 'album'], // Options for both
		success: (res) => {
			imageList.value = [...imageList.value, ...res.tempFilePaths]
		}
	})
}

const removeImage = (idx) => {
	imageList.value.splice(idx, 1)
}

const previewImage = (url) => {
	uni.previewImage({
		urls: imageList.value,
		current: url
	})
}

const submit = () => {
	if (!content.value) {
		uni.showToast({ title: '请输入反馈内容', icon: 'none' })
		return
	}
	uni.showLoading({ title: '正在提交...' })
	setTimeout(() => {
		uni.hideLoading()
		uni.showToast({ title: '反馈成功，感谢您的建议', icon: 'success' })
		setTimeout(() => {
			uni.navigateBack()
		}, 1500)
	}, 1200)
}
</script>

<style scoped>
.container {
	padding: 30rpx;
	background: #f8f8f8;
	min-height: 100vh;
}
.form {
	background: #fff;
	padding: 30rpx;
	border-radius: 20rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.05);
}
.form-item {
	margin-bottom: 40rpx;
}
.label {
	font-size: 30rpx;
	font-weight: bold;
	color: #333;
	margin-bottom: 20rpx;
	display: block;
}
textarea {
	width: 100%;
	height: 300rpx;
	background: #fcfcfc;
	border: 1px solid #eee;
	padding: 20rpx;
	border-radius: 12rpx;
	box-sizing: border-box;
}
input {
	height: 80rpx;
	border-bottom: 1px solid #eee;
	font-size: 28rpx;
}
.image-list {
	display: flex;
	flex-wrap: wrap;
	gap: 20rpx;
}
.image-item {
	width: 160rpx;
	height: 160rpx;
	position: relative;
}
.image-item image {
	width: 100%;
	height: 100%;
	border-radius: 12rpx;
}
.delete-icon {
	position: absolute;
	top: -12rpx;
	right: -12rpx;
	width: 36rpx;
	height: 36rpx;
	background: #ff4d4f;
	color: #fff;
	border-radius: 50%;
	display: flex;
	justify-content: center;
	align-items: center;
	font-size: 24rpx;
}
.upload-btn {
	width: 160rpx;
	height: 160rpx;
	background: #f9f9f9;
	border: 2rpx dashed #d9d9d9;
	border-radius: 12rpx;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}
.camera-icon {
	font-size: 44rpx;
}
.plus {
	font-size: 32rpx;
	color: #bfbfbf;
}
.tip {
	font-size: 24rpx;
	color: #999;
	margin-top: 15rpx;
}
.submit-btn {
	margin-top: 60rpx;
	background: linear-gradient(to right, #007aff, #0056b3);
	color: #fff;
	border-radius: 50rpx;
	font-weight: bold;
	box-shadow: 0 6rpx 20rpx rgba(0, 122, 255, 0.3);
}
</style>
