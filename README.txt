四季花园 Evergarden（试玩原型）
文件：
- index.html：游戏主体
- manifest.webmanifest：Safari 添加到主屏幕所需配置
- sw.js：离线缓存

运行：
1. 将整个文件夹放到支持 HTTPS 的静态托管服务，或本机启动 HTTP 服务测试。
2. iPhone Safari 打开网址，点击分享 → 添加到主屏幕。
3. 首次在线打开并等待缓存完成，之后可离线游玩。
注意：直接用“文件”App打开 HTML 不会安装 Service Worker，因此不能保证离线 PWA 缓存。
进度保存在当前 Safari 网站的本地存储中；清除网站数据会清空存档。
