# 微博 Duo

> [!IMPORTANT]
> 正式签名 APK 可从 [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.weiboduo/releases/latest) 下载并免费试用。正式激活赞助金额为 **29.9 元**。购买前请在「激活」页点击「测试服务器连接」，确认成功后扫码添加 **江南小虫虫**，备注 **「微博」** 联系作者购买激活。
>
> **同一设备可免费试用一次，连续 2 小时，仅包含首页主导航适配。** 图文详情、视频、自定义顶栏和状态区属于正式授权功能。
>
> **授权使用声明：** 经确认存在破解、恶意篡改或绕过授权的行为，将回收相关激活码并撤销授权，包含已付费的授权。法律另有规定的除外。
>
> <a href="previews/support-wechat.png"><img src="previews/support-wechat.png" alt="江南小虫虫的微信赞助二维码" width="190"></a>

面向小米 18 Fold 的微博界面适配模块。内外屏根据摄像头位置调整时间圆环、玻璃主导航、少量频道切换及页面控制栏，支持图文分栏、图片查看和视频评论区布局。

## 免费试用与正式激活

| 功能 | 免费试用 | 正式激活 |
| --- | --- | --- |
| 内外屏横竖屏首页主导航、玻璃滑选及原生标签切换 | 支持 | 支持 |
| 自定义顶栏、时间、电量与信号圆环、系统状态栏适配 | 保留微博和系统的原生样式 | 支持 |
| 图文详情分栏及互动栏、图片查看器、视频控制栏与评论区、其他页面适配 | 保留原生布局 | 支持 |
| 授权时长 | 同一设备免费领取一次，连续 2 小时 | 永久激活 |

**领取试用**

1. 安装模块并在 LSPosed 启用微博作用域，先打开微博完成设备登记。
2. 返回微博 Duo的「激活」页，点击「免费试用 2 小时」，完成联网验证后即可体验。
3. 从领取成功开始连续计时。可在激活页查看剩余时间，同一设备重新领取、重装或升级 Duo 均沿用首次截止时间，到期后自动恢复原生界面。

**正式激活**

1. 在微博 Duo的「激活」页点击「测试服务器连接」，确认连接成功后，再联系作者购买正式激活。
2. 打开微博完成设备登记，返回「激活」页点击「复制授权请求」，将完整请求发送给作者。
3. 粘贴作者提供的授权包，再次测试服务器连接，成功后点击激活。

## 版本发布说明

**最新更新 · 0.1.145 · 2027-01-01（北京时间）**

- 外屏竖屏可在右栏切换首页频道和消息分类，未读角标跟随对应按钮。
- 改善图集、视频、评论窗口进出及看图返回时的抖动，修复倒竖详情顶部留白。
- 调整横屏消息和设置列表的镜头避让，减少屏蔽设置和网页列表底部的空白。
- 外屏正竖和倒竖默认使用右侧导航。需要底栏时，可在「常规」关闭「外屏竖屏右侧栏」。
- 按住导航项即可预览，松手再切页。改善慢拖和跨多个标签点按时的停顿。
- 新增默认开启的「弱化背景对比」，并在关于页加入微信 Duo。

[下载 0.1.145 正式版 APK](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.weiboduo/releases/download/146-0.1.145/WeiboDuo-0.1.145.apk) · [SHA-256 校验文件](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.weiboduo/releases/download/146-0.1.145/SHA256SUMS)

[查看完整版本更新记录](CHANGELOG.md)

## 效果预览

以下实拍保留原有布局。新版外屏竖屏默认使用右侧栏，关闭后可使用图中的底栏。

以下为正式授权功能的效果预览，使用小米 18 Fold 上运行的微博 Duo 0.1.99 正式版及微博 16.12.2（8323）实拍。截图已添加对应姿态的设备外框，展示内外屏竖屏和常用横屏。点击截图可查看大图。

### 首页与玻璃导航

竖屏使用底部玻璃导航及左上频道滑选，横屏根据挖孔与空间把主导航放到右侧。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/home-cover-portrait-framed.webp"><img src="previews/home-cover-portrait-framed.webp" alt="外屏竖屏首页与玻璃导航" width="270"></a> | <a href="previews/home-inner-portrait-framed.webp"><img src="previews/home-inner-portrait-framed.webp" alt="内屏竖屏首页与玻璃导航" width="270"></a> |
| 横屏 | <a href="previews/home-cover-landscape-right-framed.webp"><img src="previews/home-cover-landscape-right-framed.webp" alt="外屏横屏首页与玻璃导航" width="390"></a> | <a href="previews/home-inner-landscape-right-framed.webp"><img src="previews/home-inner-landscape-right-framed.webp" alt="内屏横屏首页与玻璃导航" width="390"></a> |

### 图文详情

竖屏使用底部互动栏，横屏沿侧边显示操作。内屏横屏从首页进入正文时支持左图右文分栏。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/detail-cover-portrait-framed.webp"><img src="previews/detail-cover-portrait-framed.webp" alt="外屏竖屏图文详情" width="270"></a> | <a href="previews/detail-inner-portrait-framed.webp"><img src="previews/detail-inner-portrait-framed.webp" alt="内屏竖屏图文详情" width="270"></a> |
| 横屏 | <a href="previews/detail-cover-landscape-right-framed.webp"><img src="previews/detail-cover-landscape-right-framed.webp" alt="外屏横屏图文详情" width="390"></a> | <a href="previews/detail-inner-landscape-right-framed.webp"><img src="previews/detail-inner-landscape-right-framed.webp" alt="内屏横屏图文详情" width="390"></a> |

### 视频播放

保留视频原画幅，留边使用虚化画面填充。互动控制集中在右侧，外屏横屏支持紧凑菜单。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/video-cover-portrait-framed.webp"><img src="previews/video-cover-portrait-framed.webp" alt="外屏竖屏视频播放" width="270"></a> | <a href="previews/video-inner-portrait-framed.webp"><img src="previews/video-inner-portrait-framed.webp" alt="内屏竖屏视频播放" width="270"></a> |
| 横屏 | <a href="previews/video-cover-landscape-right-framed.webp"><img src="previews/video-cover-landscape-right-framed.webp" alt="外屏横屏视频播放" width="390"></a> | <a href="previews/video-inner-landscape-right-framed.webp"><img src="previews/video-inner-landscape-right-framed.webp" alt="内屏横屏视频播放" width="390"></a> |

### 视频评论区

竖屏将评论从底部展开，横屏改为侧边分栏，分隔线可调整视频与评论显示比例。

| 外屏竖屏 | 内屏横屏 |
| --- | --- |
| <a href="previews/video-comments-cover-portrait-framed.webp"><img src="previews/video-comments-cover-portrait-framed.webp" alt="外屏竖屏视频评论区" width="270"></a> | <a href="previews/video-comments-inner-landscape-right-framed.webp"><img src="previews/video-comments-inner-landscape-right-framed.webp" alt="内屏横屏视频评论区" width="400"></a> |

## 安装与使用

1. 仅适用于小米 18 Fold。已适配微博 16.12.3（8334）、16.12.2（8323）和 16.12.1（8311）。
2. 按上方公告获取签名 APK，安装后在 LSPosed 管理器启用模块。
3. 勾选「微博」（`com.sina.weibo`），打开模块并重新打开微博。
4. 正式激活用户建议勾选「系统界面」（`com.android.systemui`），重新加载对应系统进程后体验系统状态区适配。
5. 在模块「设置」页可查看宿主版本及适配状态，调整外观与校准项目。

模块包名为 `io.github.fengwenhua.weiboduo`。
