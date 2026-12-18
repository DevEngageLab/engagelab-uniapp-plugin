
<script>
	var mtpushModule = uni.requireNativePlugin("EL-MTPush")
	export default {
		onLaunch: function() {
			console.log('App Launch')
			// #ifdef APP-ANDROID
			mtpushModule.addCommandResultListener(result => {
				if (result.cmd === 2013) console.log('vivo 订阅最终结果', result)
			})
			// #endif
			if(uni.getSystemInfoSync().platform == "ios"){
				
				mtpushModule.requestNotificationAuthorization((result)=>{
					let status = result.status
					if (status < 2) {
						uni.showToast({
							icon: 'none',
							title: '您还没有打开通知权限',
							duration: 3000
						})
					}
				})
			}
			
			// mtpushModule.setCountryCode("US");
			// mtpushModule.setTcpSSL(true)
			mtpushModule.setLoggerEnable(true);
			// #ifdef APP-ANDROID
			// 按实际接入的厂商填写完整参数组；空对象继续使用清单配置。
			mtpushModule.setThirdConfig({
				// XIAOMI_APPID: "MI-your-xiaomi-app-id",
				// XIAOMI_APPKEY: "MI-your-xiaomi-app-key",
				// MEIZU_APPID: "MZ-your-meizu-app-id",
				// MEIZU_APPKEY: "MZ-your-meizu-app-key",
				// OPPO_APPID: "OP-your-oppo-app-id",
				// OPPO_APPKEY: "OP-your-oppo-app-key",
				// OPPO_APPSECRET: "OP-your-oppo-app-secret"
			});
			// #endif
			// 初始化方式一：AppKey 已在插件配置中填写时使用。
			// mtpushModule.initPushService();

			// 初始化方式二：需要在运行时动态传入初始化参数时使用。
			// 两种初始化方式二选一，请勿同时调用。
			const appKey = uni.getSystemInfoSync().platform == "ios"
				? "您的 iOS AppKey"
				: "您的 Android AppKey";
			mtpushModule.initPushServiceWithOptions({ appKey });
			mtpushModule.addConnectEventListener(result=>{
				let connectEnable = result.connectEnable
				uni.$emit('connectStatusChange',connectEnable)
			});
			
			mtpushModule.addNotificationListener(result=>{
				let notificationEventType = result.notificationEventType
				let messageID = result.messageID
				let title = result.title
				let content = result.content
				let extras = result.extras
				
				uni.showToast({
					icon: 'none',
					title: JSON.stringify(result),
					duration: 3000
				})
			});
			
			mtpushModule.addCustomMessageListener(result=>{
				let type = result.type
				let messageType = result.messageType
				let content = result.content
				uni.showToast({
					icon: 'none',
					title: JSON.stringify(result),
					duration: 3000
				})
			});
			
			mtpushModule.addTagAliasListener(result=>{
				uni.showToast({
					icon: 'none',
					title: JSON.stringify(result),
					duration: 3000
				})
			});
			
			mtpushModule.addInMessageListener(result=>{
				uni.showToast({
					icon: 'none',
					title: JSON.stringify(result),
					duration: 3000
				})
			});
			
			mtpushModule.addNotiInMessageListener(result=>{
				uni.showToast({
					icon: 'none',
					title: JSON.stringify(result),
					duration: 3000
				})
			});
			
			if(uni.getSystemInfoSync().platform == "ios"){
				mtpushModule.addLocalNotificationListener(result=>{
					let messageID = result.messageID
					let title = result.title
					let content = result.content
					let extras = result.extras
					uni.showToast({
						icon: 'none',
						title: JSON.stringify(result),
						duration: 3000
					})
				})
			}
			
			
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
	/*每个页面公共css */
</style>
