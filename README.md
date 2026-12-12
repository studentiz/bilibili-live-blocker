# Bilibili Live Blocker

**一个轻量的 uBlock Origin 静态过滤列表，用于屏蔽 B 站网页版首页的直播推荐，并修复屏蔽后出现的卡片错位。**

A minimal uBlock Origin filter list for hiding live-stream recommendations on the Bilibili desktop homepage and keeping the remaining recommendation cards aligned.

## 功能 / Features

- 隐藏首页直播推荐卡片及其外层占位容器。
- 避免隐藏直播后留下灰线和空白区域，并修复卡片纵向错位。
- 保留普通视频、番剧和国创推荐；不拦截直播间网络请求。
- 仅使用五条静态过滤规则，无需油猴脚本或额外扩展。

## 安装 / Installation

推荐使用完整版 uBlock Origin（uBO）。

### 方法一：订阅过滤列表（推荐）

1. 打开本仓库的 [filters.txt](filters.txt)，点击 **Raw**，复制地址栏中的链接。
2. 打开 uBlock Origin 控制面板 → **规则列表 / Filter lists**。
3. 在底部的 **自定义 / Custom** 中选择 **导入 / Import**，粘贴链接。
4. 点击 **应用更改 / Apply changes**，刷新 B 站首页。

订阅方式可以随 uBO 的列表更新机制获取后续规则更新。

### 方法二：手动添加

复制 [filters.txt](filters.txt) 中的规则，粘贴到 uBO 控制面板的 **我的过滤规则 / My filters**（中文名称可能因版本不同而异），应用更改并刷新 B 站首页。

## 规则原理 / How it works

前三条规则通过直播专属图标、直播状态或直播间链接识别卡片，并隐藏只包含该卡片的外层 div。后两条统一推荐容器直接子元素的顶部外边距，并将网格行间距设为 32px，以减少自动补位后的错位。

规则匹配 `www.bilibili.com` 域名下的相应元素，并非严格限定 URL 路径为 `/`。不会阻断 `live.bilibili.com` 的网络请求。

## 兼容性 / Compatibility

初始版本已由项目发起者在其桌面 B 站首页与完整版 uBlock Origin 环境中实测通过。B 站可能随时调整页面结构，其他浏览器、账号界面或过滤扩展（包括 uBO Lite、AdGuard）尚未系统测试，不保证兼容。若其他首页美化规则改变相同布局，可能发生冲突。

如此前已经添加过针对同一直播卡片的自定义过滤规则，建议删除重复或冲突的规则后再使用本列表。

## 问题反馈 / Issues

如果出现直播未屏蔽、空白占位或卡片错位，欢迎提交 Issue。请提供浏览器及 uBO 版本、问题描述，以及相关卡片和父级容器的 HTML（请先移除个人信息）。

## License

[MIT](LICENSE)
