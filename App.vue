<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/* 全局样式 */
	page {
		background-color: #F5F5F5;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
		-webkit-font-smoothing: antialiased;
	}

	/* 全局重置 */
	view, text, image, input, scroll-view {
		box-sizing: border-box;
	}

	/* 安全区域适配 */
	.safe-area-bottom {
		padding-bottom: env(safe-area-inset-bottom);
	}

	/* 通用按钮样式 */
	.btn-primary {
		background-color: #00C853;
		color: #FFFFFF;
		border-radius: 50rpx;
		padding: 20rpx 48rpx;
		font-size: 30rpx;
		text-align: center;
	}

	/* 通用卡片阴影 */
	.card-shadow {
		box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.06);
	}
</style>