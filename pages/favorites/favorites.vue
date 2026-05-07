<template>
	<view class="container">
		<!-- 顶部标题区 -->
		<view class="header">
			<text class="header-title">我的收藏</text>
			<text class="header-count">共 {{ favoriteList.length }} 只</text>
		</view>

		<!-- 空状态 -->
		<view class="empty-state" v-if="favoriteList.length === 0">
			<text class="empty-icon">💝</text>
			<text class="empty-text">还没有收藏的宠物</text>
			<text class="empty-sub">去首页发现你喜欢的伙伴吧~</text>
			<view class="empty-btn" @click="goHome">
				<text class="empty-btn-text">去逛逛</text>
			</view>
		</view>

		<!-- 收藏列表 -->
		<scroll-view scroll-y class="favorite-list" v-else>
			<view 
				class="pet-card" 
				v-for="(pet, index) in favoriteList" 
				:key="index"
				@click="goToPetDetail(pet)"
			>
				<image class="pet-image" :src="pet.image" mode="aspectFill"></image>
				<view class="pet-info">
					<view class="pet-name-row">
						<text class="pet-name">{{ pet.name }}</text>
						<text class="pet-gender" :class="{ female: pet.gender === 'female', male: pet.gender === 'male' }">
							{{ pet.gender === 'female' ? '♀' : '♂' }}
						</text>
					</view>
					<view class="pet-meta">
						<text class="pet-age">{{ pet.age }}</text>
						<text class="meta-divider">·</text>
						<text class="pet-breed">{{ pet.breed }}</text>
					</view>
					<view class="pet-distance-row">
						<text class="distance-icon">📍</text>
						<text class="distance-text">{{ pet.distance }} km</text>
					</view>
				</view>
				<view class="like-btn active" @click.stop="removeFavorite(pet, index)">
					<text class="like-icon">♥</text>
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
			favoriteList: [
				{
					id: 2,
					name: 'Mochi',
					gender: 'male',
					age: '6 个月',
					breed: '暹罗猫',
					distance: '3.5',
					image: 'https://images.unsplash.com/photo-1513360371669-4adf3dd7dff8?w=400&h=400&fit=crop'
				},
				{
					id: 5,
					name: 'Luna',
					gender: 'female',
					age: '1 岁',
					breed: '布偶猫',
					distance: '2.8',
					image: 'https://images.unsplash.com/photo-1533738363-b7f9aef128ce?w=400&h=400&fit=crop'
				},
				{
					id: 6,
					name: 'Max',
					gender: 'male',
					age: '4 岁',
					breed: '柯基犬',
					distance: '1.5',
					image: 'https://images.unsplash.com/photo-1612536057832-2ff7ead58194?w=400&h=400&fit=crop'
				}
			]
		}
	},
	onShow() {
		this.loadFavorites()
	},
	methods: {
		loadFavorites() {
			// 可从本地存储加载收藏数据
		},
		goHome() {
			uni.switchTab({
				url: '/pages/index/index'
			})
		},
		goToPetDetail(pet) {
			uni.showToast({
				title: '查看 ' + pet.name + ' 的详情',
				icon: 'none'
			})
		},
		removeFavorite(pet, index) {
			uni.showModal({
				title: '提示',
				content: '确定要取消收藏 ' + pet.name + ' 吗？',
				success: (res) => {
					if (res.confirm) {
						this.favoriteList.splice(index, 1)
						uni.showToast({
							title: '已取消收藏',
							icon: 'none'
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
}

.header {
	display: flex;
	align-items: baseline;
	justify-content: space-between;
	padding: 24rpx 32rpx 20rpx;
	background-color: #FFFFFF;
	border-bottom: 1rpx solid #EEEEEE;
}

.header-title {
	font-size: 36rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.header-count {
	font-size: 26rpx;
	color: #999999;
}

/* 空状态 */
.empty-state {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding-top: 240rpx;
}

.empty-icon {
	font-size: 120rpx;
	margin-bottom: 32rpx;
}

.empty-text {
	font-size: 32rpx;
	color: #333333;
	font-weight: 500;
	margin-bottom: 12rpx;
}

.empty-sub {
	font-size: 26rpx;
	color: #999999;
	margin-bottom: 48rpx;
}

.empty-btn {
	background-color: #00C853;
	padding: 20rpx 64rpx;
	border-radius: 50rpx;
}

.empty-btn-text {
	color: #FFFFFF;
	font-size: 28rpx;
	font-weight: 500;
}

/* 收藏列表 */
.favorite-list {
	padding: 20rpx 24rpx;
	height: calc(100vh - 120rpx);
}

.pet-card {
	display: flex;
	align-items: center;
	background-color: #FFFFFF;
	border-radius: 20rpx;
	padding: 20rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.04);
	position: relative;
}

.pet-image {
	width: 160rpx;
	height: 160rpx;
	border-radius: 16rpx;
	flex-shrink: 0;
}

.pet-info {
	flex: 1;
	margin-left: 24rpx;
	display: flex;
	flex-direction: column;
	gap: 10rpx;
}

.pet-name-row {
	display: flex;
	align-items: center;
	gap: 12rpx;
}

.pet-name {
	font-size: 32rpx;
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

.pet-meta {
	display: flex;
	align-items: center;
	font-size: 24rpx;
	color: #666666;
}

.meta-divider {
	margin: 0 10rpx;
	color: #DDDDDD;
}

.pet-distance-row {
	display: flex;
	align-items: center;
	gap: 6rpx;
}

.distance-icon {
	font-size: 22rpx;
}

.distance-text {
	font-size: 22rpx;
	color: #999999;
}

.like-btn {
	width: 56rpx;
	height: 56rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	border-radius: 50%;
	background-color: #F5F5F5;
	flex-shrink: 0;
	margin-left: 16rpx;
	
	&.active {
		background-color: #FFE8EC;
		
		.like-icon {
			color: #FF6B6B;
		}
	}
}

.like-icon {
	font-size: 30rpx;
	color: #CCCCCC;
}

.bottom-safe {
	height: 40rpx;
}
</style>
