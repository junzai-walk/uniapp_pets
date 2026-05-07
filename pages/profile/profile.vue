<template>
	<view class="container">
		<!-- 用户信息头部 -->
		<view class="profile-header">
			<view class="profile-bg"></view>
			<view class="profile-main">
				<view class="avatar-section">
					<image class="avatar" src="/static/logo.png" mode="aspectFill"></image>
					<view class="edit-avatar-btn" @click="changeAvatar">
						<text class="edit-icon">📷</text>
					</view>
				</view>
				<view class="user-info">
					<view class="name-row">
						<text class="username">两足兽主人</text>
						<view class="vip-badge" @click="goVip">
							<text class="vip-text">VIP会员</text>
						</view>
					</view>
					<text class="user-id">ID: 888666</text>
					<text class="user-bio">热爱小动物，希望给每个毛孩子一个温暖的家 🐾</text>
				</view>
			</view>

			<!-- 数据统计 -->
			<view class="stats-bar">
				<view class="stat-item" @click="viewMyPets">
					<text class="stat-num">3</text>
					<text class="stat-label">我的宠物</text>
				</view>
				<view class="stat-divider"></view>
				<view class="stat-item" @click="viewFavorites">
					<text class="stat-num">12</text>
					<text class="stat-label">收藏</text>
				</view>
				<view class="stat-divider"></view>
				<view class="stat-item" @click="viewFollowers">
					<text class="stat-num">256</text>
					<text class="stat-label">粉丝</text>
				</view>
				<view class="stat-divider"></view>
				<view class="stat-item" @click="viewFollowing">
					<text class="stat-num">89</text>
					<text class="stat-label">关注</text>
				</view>
			</view>
		</view>

		<!-- 功能菜单列表 -->
		<scroll-view scroll-y class="menu-list">
			<!-- 我发布的 -->
			<view class="menu-group">
				<view class="group-title">
					<text class="group-title-text">我的发布</text>
				</view>
				<view class="menu-item" @click="goMyPublish('adopt')">
					<view class="menu-icon adopt">
						<text>🏠</text>
					</view>
					<text class="menu-text">领养信息</text>
					<text class="menu-extra">2 条</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="goMyPublish('mate')">
					<view class="menu-icon mate">
						<text>💕</text>
					</view>
					<text class="menu-text">配对信息</text>
					<text class="menu-extra">1 条</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="goMyPublish('lost')">
					<view class="menu-icon lost">
						<text>🔍</text>
					</view>
					<text class="menu-text">寻宠启事</text>
					<text class="menu-extra">0 条</text>
					<text class="arrow">›</text>
				</view>
			</view>

			<!-- 常用功能 -->
			<view class="menu-group">
				<view class="group-title">
					<text class="group-title-text">常用功能</text>
				</view>
				<view class="menu-item" @click="goSettings">
					<view class="menu-icon setting">
						<text>⚙️</text>
					</view>
					<text class="menu-text">账号设置</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="goAddress">
					<view class="menu-icon address">
						<text>📍</text>
					</view>
					<text class="menu-text">地址管理</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="goFeedback">
					<view class="menu-icon feedback">
						<text>💬</text>
					</view>
					<text class="menu-text">意见反馈</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="goAbout">
					<view class="menu-icon about">
						<text>ℹ️</text>
					</view>
					<text class="menu-text">关于我们</text>
					<text class="arrow">›</text>
				</view>
				<view class="menu-item" @click="contactService">
					<view class="menu-icon service">
						<text>🎧</text>
					</view>
					<text class="menu-text">联系客服</text>
					<text class="arrow">›</text>
				</view>
			</view>

			<!-- 退出登录 -->
			<view class="logout-btn" @click="handleLogout">
				<text class="logout-text">退出登录</text>
			</view>

			<view class="bottom-safe"></view>
		</scroll-view>
	</view>
</template>

<script>
export default {
	data() {
		return {}
	},
	methods: {
		changeAvatar() {
			uni.chooseImage({
				count: 1,
				sizeType: ['compressed'],
				sourceType: ['album', 'camera'],
				success: (res) => {
					uni.showToast({
						title: '头像已选择',
						icon: 'success'
					})
				}
			})
		},
		goVip() {
			uni.showToast({ title: 'VIP功能开发中', icon: 'none' })
		},
		viewMyPets() {
			uni.showToast({ title: '我的宠物', icon: 'none' })
		},
		viewFavorites() {
			uni.switchTab({ url: '/pages/favorites/favorites' })
		},
		viewFollowers() {
			uni.showToast({ title: '粉丝列表', icon: 'none' })
		},
		viewFollowing() {
			uni.showToast({ title: '关注列表', icon: 'none' })
		},
		goMyPublish(type) {
			uni.showToast({ title: type === 'adopt' ? '领养信息' : type === 'mate' ? '配对信息' : '寻宠启事', icon: 'none' })
		},
		goSettings() {
			uni.showToast({ title: '账号设置', icon: 'none' })
		},
		goAddress() {
			uni.showToast({ title: '地址管理', icon: 'none' })
		},
		goFeedback() {
			uni.showToast({ title: '意见反馈', icon: 'none' })
		},
		goAbout() {
			uni.showToast({ title: '关于我们', icon: 'none' })
		},
		contactService() {
			uni.showModal({
				title: '客服联系方式',
				content: '客服电话：400-123-4567\n工作时间：9:00 - 18:00',
				showCancel: false
			})
		},
		handleLogout() {
			uni.showModal({
				title: '提示',
				content: '确定要退出登录吗？',
				success: (res) => {
					if (res.confirm) {
						uni.showToast({
							title: '已退出登录',
							icon: 'success'
						})
					}
				}
			})
		}
	}
}
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background-color: #F5F5F5;
	display: flex;
	flex-direction: column;
}

/* 头部区域 */
.profile-header {
	background-color: #FFFFFF;
	position: relative;
}

.profile-bg {
	height: 180rpx;
	background: linear-gradient(135deg, #00C853 0%, #69F0AE 100%);
}

.profile-main {
	display: flex;
	padding: 0 32rpx 24rpx;
	margin-top: -60rpx;
	position: relative;
	z-index: 1;
}

.avatar-section {
	position: relative;
	margin-right: 24rpx;
}

.avatar {
	width: 140rpx;
	height: 140rpx;
	border-radius: 50%;
	border: 6rpx solid #FFFFFF;
	box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.1);
}

.edit-avatar-btn {
	position: absolute;
	right: 0;
	bottom: 0;
	width: 44rpx;
	height: 44rpx;
	background-color: #00C853;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	border: 3rpx solid #FFFFFF;
}

.edit-icon {
	font-size: 22rpx;
}

.user-info {
	flex: 1;
	display: flex;
	flex-direction: column;
	gap: 8rpx;
	padding-top: 8rpx;
}

.name-row {
	display: flex;
	align-items: center;
	gap: 16rpx;
}

.username {
	font-size: 36rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.vip-badge {
	background: linear-gradient(135deg, #FFD700, #FFA000);
	border-radius: 20rpx;
	padding: 4rpx 16rpx;
}

.vip-text {
	font-size: 20rpx;
	color: #FFFFFF;
	font-weight: 500;
}

.user-id {
	font-size: 24rpx;
	color: #999999;
}

.user-bio {
	font-size: 24rpx;
	color: #666666;
	line-height: 1.4;
	margin-top: 4rpx;
}

/* 统计栏 */
.stats-bar {
	display: flex;
	align-items: center;
	padding: 24rpx 32rpx;
	background-color: #FAFAFA;
	border-radius: 24rpx;
	margin: 0 32rpx 24rpx;
}

.stat-item {
	flex: 1;
	display: flex;
	flex-direction: column;
	align-items: center;
}

.stat-num {
	font-size: 34rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.stat-label {
	font-size: 24rpx;
	color: #999999;
	margin-top: 6rpx;
}

.stat-divider {
	width: 1rpx;
	height: 48rpx;
	background-color: #EEEEEE;
}

/* 功能菜单 */
.menu-list {
	flex: 1;
	padding: 20rpx 24rpx;
}

.menu-group {
	background-color: #FFFFFF;
	border-radius: 20rpx;
	margin-bottom: 20rpx;
	overflow: hidden;
}

.group-title {
	padding: 24rpx 28rpx 12rpx;
}

.group-title-text {
	font-size: 26rpx;
	color: #999999;
	font-weight: 500;
}

.menu-item {
	display: flex;
	align-items: center;
	padding: 24rpx 28rpx;
	border-bottom: 1rpx solid #F5F5F5;
	
	&:last-child {
		border-bottom: none;
	}
	
	&:active {
		background-color: #FAFAFA;
	}
}

.menu-icon {
	width: 64rpx;
	height: 64rpx;
	border-radius: 14rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-right: 20rpx;
	font-size: 32rpx;

	&.adopt { background-color: #E8F5E9; }
	&.mate { background-color: #FCE4EC; }
	&.lost { background-color: #E3F2FD; }
	&.setting { background-color: #F3E5F5; }
	&.address { background-color: #E8F5E9; }
	&.feedback { background-color: #FFF3E0; }
	&.about { background-color: #E0F7FA; }
	&.service { background-color: #FBE9E7; }
}

.menu-text {
	flex: 1;
	font-size: 30rpx;
	color: #333333;
}

.menu-extra {
	font-size: 26rpx;
	color: #999999;
	margin-right: 12rpx;
}

.arrow {
	font-size: 32rpx;
	color: #CCCCCC;
}

/* 退出按钮 */
.logout-btn {
	margin-top: 32rpx;
	background-color: #FFFFFF;
	border-radius: 20rpx;
	padding: 28rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	
	&:active {
		background-color: #FAFAFA;
	}
}

.logout-text {
	font-size: 30rpx;
	color: #FF4444;
}

.bottom-safe {
	height: 60rpx;
}
</style>
