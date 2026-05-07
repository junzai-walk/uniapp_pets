<template>
	<view class="container">
		<!-- 消息分类标签 -->
		<scroll-view scroll-x class="tab-scroll" :show-scrollbar="false">
			<view class="tab-list">
				<view 
					class="tab-item" 
					v-for="(tab, index) in tabs" 
					:key="index"
					:class="{ active: currentTab === index }"
					@click="switchTab(index)"
				>
					<text class="tab-text">{{ tab.name }}</text>
					<view class="tab-badge" v-if="tab.count > 0 && !tab.hideBadge">
						<text class="badge-num">{{ tab.count > 99 ? '99+' : tab.count }}</text>
					</view>
				</view>
			</view>
		</scroll-view>

		<!-- 消息列表 -->
		<scroll-view scroll-y class="message-list">
			<!-- 系统通知卡片 -->
			<view class="system-notice" v-if="currentTab === 0" @click="viewSystemNotice">
				<view class="notice-icon-wrap">
					<text class="notice-icon">📢</text>
				</view>
				<view class="notice-info">
					<text class="notice-title">系统通知</text>
					<text class="notice-desc">您发布的宠物信息已通过审核，快去看看吧~</text>
					<text class="notice-time">刚刚</text>
				</view>
				<view class="unread-dot"></view>
			</view>

			<!-- 聊天消息列表 -->
			<view 
				class="chat-item" 
				v-for="(item, index) in currentMessageList" 
				:key="index"
				@click="openChat(item)"
			>
				<view class="avatar-wrap">
					<image class="avatar" :src="item.avatar" mode="aspectFill"></image>
					<view class="online-dot" v-if="item.isOnline"></view>
				</view>
				<view class="chat-info">
					<view class="chat-top">
						<text class="chat-name">{{ item.name }}</text>
						<text class="chat-time">{{ item.time }}</text>
					</view>
					<view class="chat-bottom">
						<text class="chat-last-msg">{{ item.lastMessage }}</text>
						<view class="msg-badge" v-if="item.unread > 0">
							<text class="msg-badge-num">{{ item.unread > 99 ? '99+' : item.unread }}</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 空状态 -->
			<view class="empty-state" v-if="currentMessageList.length === 0 && currentTab !== 0">
				<text class="empty-icon">💬</text>
				<text class="empty-text">暂无{{ tabs[currentTab].name }}</text>
			</view>

			<view class="bottom-safe"></view>
		</scroll-view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			currentTab: 0,
			tabs: [
				{ name: '全部', count: 5 },
				{ name: '喜欢', count: 2 },
				{ name: '评论', count: 1 },
				{ name: '关注', count: 2 }
			],
			messageList: [
				{
					id: 1,
					name: '小明同学',
					avatar: 'https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=200&h=200&fit=crop',
					lastMessage: '你好，请问你的金毛还在找新家吗？',
					time: '10:30',
					unread: 2,
					isOnline: true
				},
				{
					id: 2,
					name: '爱宠小屋',
					avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=200&h=200&fit=crop',
					lastMessage: '感谢您的关注！我们最近有新的流浪猫需要领养哦~',
					time: '昨天',
					unread: 0,
					isOnline: false
				},
				{
					id: 3,
					name: '猫咪救助站',
					avatar: 'https://images.unsplash.com/photo-1599566150163-29194dcabd9c?w=200&h=200&fit=crop',
					lastMessage: '[图片] 这是我们刚救助的小猫',
					time: '昨天',
					unread: 1,
					isOnline: true
				},
				{
					id: 4,
					name: '宠物医生李',
					avatar: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=200&h=200&fit=crop',
					lastMessage: '关于疫苗的问题，建议您可以...',
					time: '周三',
					unread: 0,
					isOnline: false
				},
				{
					id: 5,
					name: '萌宠乐园',
					avatar: 'https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=200&h=200&fit=crop',
					lastMessage: '周末有宠物聚会活动，欢迎参加！',
					time: '上周',
					unread: 0,
					isOnline: false
				}
			]
		}
	},
	computed: {
		currentMessageList() {
			if (this.currentTab === 0) {
				return this.messageList
			}
			// 根据不同tab过滤（模拟数据）
			return this.messageList.filter((_, i) => (i + this.currentTab) % 2 === 0 || this.currentTab === 0)
		}
	},
	methods: {
		switchTab(index) {
			this.currentTab = index
		},
		viewSystemNotice() {
			uni.navigateTo({
				url: '/pages/notice/notice'
			})
		},
		openChat(item) {
			uni.showToast({
				title: '打开与 ' + item.name + ' 的聊天',
				icon: 'none'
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

/* 分类标签 */
.tab-scroll {
	background-color: #FFFFFF;
	white-space: nowrap;
	border-bottom: 1rpx solid #EEEEEE;
	flex-shrink: 0;
}

.tab-list {
	display: inline-flex;
	padding: 0 24rpx;
}

.tab-item {
	position: relative;
	display: inline-flex;
	align-items: center;
	padding: 24rpx 28rpx;
	
	&.active {
		.tab-text {
			color: #00C853;
			font-weight: bold;
		}
		
		&::after {
			content: '';
			position: absolute;
			bottom: 0;
			left: 50%;
			transform: translateX(-50%);
			width: 40rpx;
			height: 4rpx;
			background-color: #00C853;
			border-radius: 2rpx;
		}
	}
}

.tab-text {
	font-size: 28rpx;
	color: #666666;
	transition: all 0.2s;
}

.tab-badge {
	background-color: #FF4444;
	border-radius: 20rpx;
	padding: 2rpx 10rpx;
	margin-left: 8rpx;
	min-width: 28rpx;
	display: flex;
	align-items: center;
	justify-content: center;
}

.badge-num {
	font-size: 20rpx;
	color: #FFFFFF;
}

/* 消息列表 */
.message-list {
	flex: 1;
	padding-top: 16rpx;
}

/* 系统通知 */
.system-notice {
	display: flex;
	align-items: center;
	background-color: #FFFFFF;
	margin: 16rpx 24rpx 16rpx;
	padding: 24rpx;
	border-radius: 16rpx;
	position: relative;
}

.notice-icon-wrap {
	width: 80rpx;
	height: 80rpx;
	background-color: #E8F5E9;
	border-radius: 20rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
}

.notice-icon {
	font-size: 40rpx;
}

.notice-info {
	flex: 1;
	margin-left: 20rpx;
	display: flex;
	flex-direction: column;
	gap: 6rpx;
}

.notice-title {
	font-size: 30rpx;
	font-weight: bold;
	color: #1A1A1A;
}

.notice-desc {
	font-size: 24rpx;
	color: #666666;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
	max-width: 420rpx;
}

.notice-time {
	font-size: 22rpx;
	color: #BBBBBB;
}

.unread-dot {
	width: 16rpx;
	height: 16rpx;
	background-color: #FF4444;
	border-radius: 50%;
	flex-shrink: 0;
}

/* 聊天项 */
.chat-item {
	display: flex;
	align-items: center;
	background-color: #FFFFFF;
	padding: 24rpx;
	border-bottom: 1rpx solid #F5F5F5;
}

.avatar-wrap {
	position: relative;
	flex-shrink: 0;
}

.avatar {
	width: 96rpx;
	height: 96rpx;
	border-radius: 50%;
}

.online-dot {
	position: absolute;
	right: 4rpx;
	bottom: 4rpx;
	width: 20rpx;
	height: 20rpx;
	background-color: #00C853;
	border-radius: 50%;
	border: 3rpx solid #FFFFFF;
}

.chat-info {
	flex: 1;
	margin-left: 24rpx;
	overflow: hidden;
}

.chat-top {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 12rpx;
}

.chat-name {
	font-size: 30rpx;
	font-weight: 500;
	color: #1A1A1A;
}

.chat-time {
	font-size: 24rpx;
	color: #BBBBBB;
	flex-shrink: 0;
}

.chat-bottom {
	display: flex;
	justify-content: space-between;
	align-items: center;
}

.chat-last-msg {
	font-size: 26rpx;
	color: #999999;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
	max-width: 380rpx;
}

.msg-badge {
	background-color: #FF4444;
	border-radius: 20rpx;
	padding: 2rpx 12rpx;
	min-width: 32rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
}

.msg-badge-num {
	font-size: 20rpx;
	color: #FFFFFF;
}

/* 空状态 */
.empty-state {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding-top: 200rpx;
}

.empty-icon {
	font-size: 96rpx;
	margin-bottom: 24rpx;
}

.empty-text {
	font-size: 28rpx;
	color: #999999;
}

.bottom-safe {
	height: 40rpx;
}
</style>
