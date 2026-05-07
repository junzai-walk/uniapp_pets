<template>
	<view class="container">
		<!-- 顶部状态栏占位 -->
		<view class="status-bar" :style="{ height: statusBarHeight + 'px' }"></view>
		
		<!-- 顶部导航栏 -->
		<view class="nav-header">
			<view class="location" @click="chooseLocation">
				<text class="location-icon">📍</text>
				<view class="location-text">
					<text class="location-label">当前位置</text>
					<text class="location-city">{{ city }}</text>
				</view>
			</view>
			<view class="notice-btn" @click="goToMessages">
				<text class="notice-icon">🔔</text>
				<view class="notice-badge" v-if="unreadCount > 0"></view>
			</view>
		</view>

		<!-- 主内容区域 -->
		<scroll-view scroll-y class="main-content">
			<!-- 欢迎语 -->
			<view class="welcome-section">
				<text class="welcome-title">你好，两足兽！👋</text>
				<text class="welcome-sub">今天就开始寻找你的新伙伴吧。</text>
			</view>

			<!-- 搜索框 -->
			<view class="search-box">
				<text class="search-icon">🔍</text>
				<input 
					class="search-input" 
					type="text" 
					v-model="searchKeyword"
					placeholder="搜索品种、年龄..." 
					placeholder-class="search-placeholder"
					confirm-type="search"
					@confirm="handleSearch"
				/>
				<view class="search-btn" @click="handleSearch">
					<text class="search-btn-text">搜</text>
				</view>
			</view>

			<!-- 分类标签 -->
			<scroll-view scroll-x class="category-scroll" :show-scrollbar="false">
				<view class="category-list">
					<view 
						class="category-item" 
						v-for="(cat, index) in categories" 
						:key="index"
						:class="{ active: currentCategory === index }"
						@click="selectCategory(index)"
					>
						<text class="category-emoji">{{ cat.icon }}</text>
						<text class="category-name">{{ cat.name }}</text>
					</view>
				</view>
			</scroll-view>

			<!-- 附近的伙伴 -->
			<view class="section-header">
				<text class="section-title">附近的伙伴</text>
				<text class="section-more" @click="viewAll">查看全部</text>
			</view>

			<!-- 宠物卡片列表 -->
			<view class="pet-grid">
				<view 
					class="pet-card" 
					v-for="(pet, index) in petList" 
					:key="index"
					@click="goToPetDetail(pet)"
				>
					<view class="pet-image-wrap">
						<image class="pet-image" :src="pet.image" mode="aspectFill"></image>
						<view class="pet-like-btn" @click.stop="toggleLike(pet)">
							<text class="like-icon" :class="{ liked: pet.isLiked }">♥</text>
						</view>
						<view class="pet-distance">
							<text class="distance-icon">📍</text>
							<text class="distance-text">{{ pet.distance }} km</text>
						</view>
					</view>
					<view class="pet-info">
						<view class="pet-name-row">
							<text class="pet-name">{{ pet.name }}</text>
							<text class="pet-gender" :class="{ female: pet.gender === 'female', male: pet.gender === 'male' }">
								{{ pet.gender === 'female' ? '♀' : '♂' }}
							</text>
						</view>
						<view class="pet-tags">
							<text class="pet-tag age">{{ pet.age }}</text>
							<text class="pet-tag breed">{{ pet.breed }}</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 底部安全距离 -->
			<view class="bottom-safe"></view>
		</scroll-view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			statusBarHeight: 44,
			city: '上海市',
			unreadCount: 3,
			searchKeyword: '',
			currentCategory: 0,
			categories: [
				{ icon: '🐕', name: '狗狗' },
				{ icon: '🐱', name: '猫咪' },
				{ icon: '🐰', name: '小动物' }
			],
			petList: [
				{
					id: 1,
					name: 'Bella',
					gender: 'female',
					age: '2 岁',
					breed: '金毛',
					distance: '1.2',
					image: 'https://images.unsplash.com/photo-1552053831-71594a27632d?w=400&h=400&fit=crop',
					isLiked: false
				},
				{
					id: 2,
					name: 'Mochi',
					gender: 'male',
					age: '6 个月',
					breed: '暹罗猫',
					distance: '3.5',
					image: 'https://images.unsplash.com/photo-1513360371669-4adf3dd7dff8?w=400&h=400&fit=crop',
					isLiked: true
				},
				{
					id: 3,
					name: 'Bunbun',
					gender: 'female',
					age: '1 岁',
					breed: '兔子',
					distance: '5.0',
					image: 'https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308?w=400&h=400&fit=crop',
					isLiked: false
				},
				{
					id: 4,
					name: 'Rocky',
					gender: 'male',
					age: '3 岁',
					breed: '法斗',
					distance: '0.8',
					image: 'https://images.unsplash.com/photo-1583511655857-d19b40a7a54e?w=400&h=400&fit=crop',
					isLiked: false
				}
			]
		}
	},
	onLoad() {
		this.getSystemInfo()
	},
	methods: {
		getSystemInfo() {
			const systemInfo = uni.getSystemInfoSync()
			this.statusBarHeight = systemInfo.statusBarHeight || 44
		},
		chooseLocation() {
			uni.chooseLocation({
				success: (res) => {
					if (res.address) {
						this.city = res.address.split('')[0] || res.name || '上海市'
					}
				}
			})
		},
		goToMessages() {
			uni.switchTab({
				url: '/pages/messages/messages'
			})
		},
		handleSearch() {
			if (this.searchKeyword.trim()) {
				uni.showToast({
					title: '搜索：' + this.searchKeyword,
					icon: 'none'
				})
			}
		},
		selectCategory(index) {
			this.currentCategory = index
		},
		viewAll() {
			uni.showToast({
				title: '查看全部宠物',
				icon: 'none'
			})
		},
		toggleLike(pet) {
			pet.isLiked = !pet.isLiked
			uni.showToast({
				title: pet.isLiked ? '已添加到收藏' : '已取消收藏',
				icon: 'none'
			})
		},
		goToPetDetail(pet) {
			uni.showToast({
				title: '查看 ' + pet.name + ' 的详情',
				icon: 'none'
			})
		}
	}
}
</script>

<style lang="scss" scoped>
.container {
	display: flex;
	flex-direction: column;
	min-height: 100vh;
	background-color: #F5F5F5;
}

.status-bar {
	background-color: #FFFFFF;
	flex-shrink: 0;
}

.nav-header {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 16rpx 32rpx 20rpx;
	background-color: #FFFFFF;
}

.location {
	display: flex;
	align-items: center;
	gap: 12rpx;
}

.location-icon {
	font-size: 36rpx;
}

.location-text {
	display: flex;
	flex-direction: column;
}

.location-label {
	font-size: 22rpx;
	color: #999999;
}

.location-city {
	font-size: 28rpx;
	color: #333333;
	font-weight: 600;
	line-height: 1.3;
}

.notice-btn {
	position: relative;
	width: 72rpx;
	height: 72rpx;
	display: flex;
	align-items: center;
	justify-content: center;
}

.notice-icon {
	font-size: 42rpx;
}

.notice-badge {
	position: absolute;
	top: 8rpx;
	right: 12rpx;
	width: 16rpx;
	height: 16rpx;
	background-color: #FF4444;
	border-radius: 50%;
	border: 2rpx solid #FFFFFF;
}

.main-content {
	flex: 1;
	padding: 24rpx 24rpx 0;
}

.welcome-section {
	margin-bottom: 28rpx;
}

.welcome-title {
	font-size: 48rpx;
	font-weight: bold;
	color: #1A1A1A;
	display: block;
	margin-bottom: 8rpx;
}

.welcome-sub {
	font-size: 28rpx;
	color: #666666;
}

/* 搜索框 */
.search-box {
	display: flex;
	align-items: center;
	background-color: #FFFFFF;
	border-radius: 50rpx;
	padding: 8rpx 8rpx 8rpx 28rpx;
	margin-bottom: 28rpx;
	box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.04);
}

.search-icon {
	font-size: 30rpx;
	margin-right: 16rpx;
	flex-shrink: 0;
}

.search-input {
	flex: 1;
	font-size: 28rpx;
	color: #333333;
	height: 60rpx;
}

.search-placeholder {
	color: #BBBBBB;
	font-size: 28rpx;
}

.search-btn {
	width: 64rpx;
	height: 64rpx;
	background-color: #00C853;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
	margin-left: 12rpx;
}

.search-btn-text {
	color: #FFFFFF;
	font-size: 26rpx;
	font-weight: bold;
}

/* 分类标签 */
.category-scroll {
	white-space: nowrap;
	margin-bottom: 28rpx;
}

.category-list {
	display: inline-flex;
	gap: 20rpx;
}

.category-item {
	display: inline-flex;
	align-items: center;
	gap: 10rpx;
	padding: 18rpx 32rpx;
	background-color: #FFFFFF;
	border-radius: 40rpx;
	border: 2rpx solid transparent;
	transition: all 0.2s;
	
	&.active {
		background-color: #00C853;
		border-color: #00C853;
		
		.category-name {
			color: #FFFFFF;
		}
	}
}

.category-emoji {
	font-size: 30rpx;
}

.category-name {
	font-size: 28rpx;
	color: #333333;
	font-weight: 500;
}

/* 区块标题 */
.section-header {
	display: flex;
	align-items: center;
	justify-content: space-between;
	margin-bottom: 24rpx;
}

.section-title {
	font-size: 34rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.section-more {
	font-size: 26rpx;
	color: #00C853;
	font-weight: 500;
}

/* 宠物网格 */
.pet-grid {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 20rpx;
}

.pet-card {
	background-color: #FFFFFF;
	border-radius: 24rpx;
	overflow: hidden;
	box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.06);
}

.pet-image-wrap {
	position: relative;
	width: 100%;
	height: 320rpx;
}

.pet-image {
	width: 100%;
	height: 100%;
}

.pet-like-btn {
	position: absolute;
	top: 16rpx;
	right: 16rpx;
	width: 56rpx;
	height: 56rpx;
	background-color: rgba(255, 255, 255, 0.9);
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
}

.like-icon {
	font-size: 32rpx;
	color: #CCCCCC;
	
	&.liked {
		color: #FF6B6B;
	}
}

.pet-distance {
	position: absolute;
	left: 16rpx;
	bottom: 16rpx;
	display: flex;
	align-items: center;
	gap: 6rpx;
	background-color: rgba(0, 0, 0, 0.45);
	border-radius: 20rpx;
	padding: 6rpx 14rpx;
}

.distance-icon {
	font-size: 20rpx;
}

.distance-text {
	font-size: 22rpx;
	color: #FFFFFF;
}

.pet-info {
	padding: 20rpx;
}

.pet-name-row {
	display: flex;
	align-items: center;
	justify-content: space-between;
	margin-bottom: 10rpx;
}

.pet-name {
	font-size: 30rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.pet-gender {
	font-size: 28rpx;
	
	&.female {
		color: #FF6B9D;
	}
	
	&.male {
		color: #5BBFFF;
	}
}

.pet-tags {
	display: flex;
	gap: 12rpx;
}

.pet-tag {
	font-size: 22rpx;
	padding: 4rpx 14rpx;
	border-radius: 8rpx;
	
	&.age {
		color: #00C853;
		background-color: #E8F5E9;
	}
	
	&.breed {
		color: #666666;
		background-color: #F5F5F5;
	}
}

.bottom-safe {
	height: 40rpx;
}
</style>
