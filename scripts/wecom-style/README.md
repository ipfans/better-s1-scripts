# Stage1st 企业微信主题

用电脑或手机浏览器逛 Stage1st（S1）时，可以把论坛换成聊天式界面。电脑上左侧切换板块，中间选帖子，右侧看帖和回复。手机窄屏会自动切换为单栏。发帖、回复和收藏仍使用你的 S1 账号。

## 安装方法

### 先安装 Tampermonkey（篡改猴，也常叫油猴）

- **电脑**用 Chrome、Edge 或 Firefox 打开官网，选择自己的浏览器安装扩展。[Tampermonkey 官网](https://www.tampermonkey.net/index.php?locale=zh_CN)
- **Android** 用 Firefox 打开扩展页，点 **添加到 Firefox**。[Firefox 扩展页](https://addons.mozilla.org/zh-CN/android/addon/tampermonkey/)
- **iPhone 或 iPad** 从 App Store 安装 Tampermonkey（付费），然后在设备的 **设置 → App → Safari 浏览器 → 扩展** 里启用它。如果 Safari 询问能否在 S1 运行扩展，选择允许。[App Store](https://apps.apple.com/app/tampermonkey/id6738342400) · [Apple 扩展设置说明](https://support.apple.com/zh-cn/guide/iphone/-iphab0432bf6/ios)

### 安装主题

1. 在装有 Tampermonkey 的同一个浏览器里打开安装链接，点 **安装** 或 **更新**。手机和电脑使用同一个脚本。[安装企业微信主题](https://ghproxy.net/https://raw.githubusercontent.com/ipfans/better-s1-scripts/main/scripts/wecom-style/wecom-style.user.js)
2. 打开或刷新 S1。看到左侧的「消息」「板块」「收藏」，就装好了。[打开 S1 论坛](https://stage1st.com/2b/forum.php)

镜像打不开时，可以直接从 GitHub 安装。[GitHub 下载地址](https://raw.githubusercontent.com/ipfans/better-s1-scripts/main/scripts/wecom-style/wecom-style.user.js)

以前从 Greasy Fork 安装过的话，请用上面的链接重新安装一次。之后 Tampermonkey 会通过 `ghproxy.net` 检查和下载更新。[原脚本发布页](https://greasyfork.org/zh-CN/scripts/607161-stage1st-%E4%BC%81%E4%B8%9A%E5%BE%AE%E4%BF%A1%E4%B8%BB%E9%A2%98)

## 手机版怎么用

- **点帖子进入正文。** 正文会占满屏幕，点左上角 **返回列表** 可继续选帖。
- **边读边翻页。** 回复框默认收起，底部保留翻页按钮。要回复时，点 **输入回复…** 展开，读帖时可以再点 **收起**。
- **点正文气泡查看操作。** 可以打开引用、复制链接等楼层操作。点图片仍可放大。

## 优化列表

- **板块和帖子并排看。** 左侧集中放板块、收藏、提醒和浏览历史。中间可以搜索帖子、置顶常看的帖子，也可以拖动列表边缘调整宽度。
- **长帖可以接着读。** 自动记住上次读到的楼层，支持滚动加载、输入页码跳转，以及直达顶楼或末楼。
- **找回复更方便。** 可以只看楼主或某位坛友的发言。「查找聊天记录」可以在已加载的楼层里按关键词、作者或日期查找，也可以单独翻看图片和链接。
- **有新回复时会提示。** 可以设置板块和帖子检查更新的频率，也可以关闭自动检查或隐藏未读数字。
- **界面可以按喜好调整。** 支持浅色、深色和跟随系统。在左下角的设置里打开「字体与字号」就能调大文字。也可以开启无图模式、隐藏楼层头像或手机发帖时附带的客户端签名。
- **常用互动可以直接完成。** 登录后可以发帖、引用回复、收藏和给楼层评分（加减鹅）。回复框支持 S1 表情、上传附件和直接粘贴截图，也可以给坛友加本地标签和备注。

## 没生效，或者想切回原版

- **看到「论坛安全验证」？** 点 **打开 S1 验证**，在新标签页完成原站滑块，再回到主题页点 **验证后继续**，当前页面会接着加载。浏览途中再次遇到验证也是同样的步骤。如果发帖、回复或收藏被拦截，验证后请重新操作。
- **点安装链接后只看到了代码？** 全选并复制页面内容。点击 Tampermonkey 图标，选择 **添加新脚本**，把编辑区的默认内容全部替换成刚才复制的内容，然后点 **文件 → 保存**。[Tampermonkey 安装说明](https://www.tampermonkey.net/faq.php?locale=zh_CN&q=Q102)
- **刷新后还是原版页面？** 先在 Tampermonkey 的管理面板里确认「Stage1st 企业微信主题」已启用。Chrome 或 Edge 用户可以右键点击 Tampermonkey 图标，选择 **管理扩展程序**，打开 **允许用户脚本** 后再刷新论坛。如果找不到这个开关，请按官方说明操作。[Tampermonkey 权限说明](https://www.tampermonkey.net/faq.php?locale=zh_CN&q=Q209)
- **想临时切回原版？** 点左下角齿轮，选择 **切回原版页面**。要换回来，点原版页面右下角的 **企微视图**。
- **想停用主题？** 打开 Tampermonkey 的管理面板，关掉「Stage1st 企业微信主题」旁的开关，再刷新论坛。
