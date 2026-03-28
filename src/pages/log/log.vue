<template>
	<view class="container">
		<view class="header">
			<text class="title">填写工作日志</text>
			<text class="date">{{ today }}</text>
		</view>
		
		<view class="form">
			<view class="form-item">
				<text class="label">日志类型</text>
				<picker @change="bindPickerChange" :value="index" :range="array">
					<view class="uni-input">{{ array[index] }}</view>
				</picker>
			</view>
			
			<view class="form-item textarea-item">
				<text class="label">工作内容</text>
				<textarea v-model="content" placeholder="请输入具体工作内容..." />
			</view>
			
			<view class="form-item">
				<text class="label">图片附件 (最多3张)</text>
				<view class="image-list">
					<view class="image-item" v-for="(img, idx) in imageList" :key="idx">
						<image :src="img" mode="aspectFill" @click="previewImage(img)" />
						<view class="delete-icon" @click.stop="removeImage(idx)">×</view>
					</view>
					<view class="upload-btn" @click="chooseImage" v-if="imageList.length < 3">
						<text class="plus">+</text>
					</view>
				</view>
			</view>
			
			<button class="submit-btn" @click="submit">提交日志</button>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue'

const today = ref(new Date().toLocaleDateString())
const array = ref(['日报', '周报', '临时报告', '出差日志'])
const index = ref(0)
const content = ref('')
const imageList = ref([])

const bindPickerChange = (e) => {
	index.value = e.detail.value
}

const chooseImage = () => {
	uni.chooseImage({
		count: 3 - imageList.value.length,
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
		uni.showToast({ title: '请输入内容', icon: 'none' })
		return
	}
	uni.showLoading({ title: '提交中...' })
	setTimeout(() => {
		uni.hideLoading()
		uni.showToast({ title: '提交成功', icon: 'success' })
		setTimeout(() => {
			uni.navigateBack()
		}, 1500)
	}, 1000)
}
</script>

<style scoped>
.container {
	padding: 30rpx;
}
.header {
	margin-bottom: 40rpx;
}
.title {
	font-size: 36rpx;
	font-weight: bold;
}
.date {
	font-size: 24rpx;
	color: #999;
	margin-left: 20rpx;
}
.form {
	background: #fff;
	padding: 20rpx;
	border-radius: 20rpx;
}
.form-item {
	margin-bottom: 30rpx;
	border-bottom: 1px solid #eee;
	padding: 20rpx 0;
}
.label {
	font-size: 30rpx;
	color: #666;
	margin-bottom: 10rpx;
	display: block;
}
textarea {
	width: 100%;
	height: 300rpx;
	background: #f9f9f9;
	padding: 20rpx;
	border-radius: 10rpx;
	box-sizing: border-box;
}
.submit-btn {
	margin-top: 60rpx;
	background-color: #007aff;
	color: #fff;
	border-radius: 45rpx;
}
.image-list {
	display: flex;
	flex-wrap: wrap;
	gap: 20rpx;
}
.image-item {
	width: 180rpx;
	height: 180rpx;
	position: relative;
}
.image-item image {
	width: 100%;
	height: 100%;
	border-radius: 10rpx;
}
.delete-icon {
	position: absolute;
	top: -10rpx;
	right: -10rpx;
	width: 40rpx;
	height: 40rpx;
	background: rgba(0,0,0,0.5);
	color: #fff;
	border-radius: 50%;
	display: flex;
	justify-content: center;
	align-items: center;
	font-size: 32rpx;
}
.upload-btn {
	width: 180rpx;
	height: 180rpx;
	background: #f0f0f0;
	border: 1px dashed #ccc;
	border-radius: 10rpx;
	display: flex;
	justify-content: center;
	align-items: center;
}
.plus {
	font-size: 60rpx;
	color: #999;
}
</style>
