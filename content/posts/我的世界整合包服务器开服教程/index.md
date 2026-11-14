---
title: "我的世界整合包服务器开服教程"
date: 2025-08-08T00:59:35+08:00
lastmod: 2025-08-08T00:59:35+08:00
url: "/2025/08/08/00"
draft: false
description: "本文介绍了如何使用免费的云服务器来搭建我的世界整合包服务器，并提供了详细的配置步骤和注意事项。"
comment: true
weight: 0
tags:
  - "服务器"
  - "白嫖"
categories:
  - "服务器"
  - "我的世界"
summary: "本文介绍了如何使用免费的云服务器来搭建我的世界整合包服务器，并提供了详细的配置步骤和注意事项。"
featured_image_preview: "https://img.san3.cn/img/MCV_SummerDrop_Hero_DotNet_Homepage_1920x1080.webp"
seo:
  images: ["https://img.san3.cn/img/MCV_SummerDrop_Hero_DotNet_Homepage_1920x1080.webp"]
images:
  - "https://img.san3.cn/img/MCV_SummerDrop_Hero_DotNet_Homepage_1920x1080.webp"
ai: true
hidden_from_home_page: false
---
## 需要准备的东西
- 一台免费的云服务器（可以参考我的<a href="https://www.san3.cn/2025/08/07/19/" title="点击查看">上一篇博客</a>来获取一个免费的云服务器）
- 一个我的世界整合包的服务端文件（可以在模组网站上找到）

> [!WARNING]
> 本篇使用落幕曲整合包为例，其他整合包的步骤类似。

## 🔧 服务端选择简介

在搭建整合包服务器之前，了解不同服务端的特点非常重要。以下是常见的几种Forge模组服务端：

### 📌 主流服务端对比

| 服务端类型 | 特点 | 优势 | 劣势 | 推荐场景 |
|-----------|------|------|------|----------|
| **Forge** | 官方模组加载器 | 兼容性最好，稳定 | 性能较差，无插件支持 | 纯模组服务器 |
| **Arclight** | Forge+Bukkit混合端 | 同时支持模组和插件 | 部分插件可能不兼容 | 需要插件管理的模组服 |
| **Mohist** | Forge+Paper混合端 | 性能优化好，支持插件 | 偶尔有模组兼容问题 | 追求性能的混合服 |
| **CatServer** | Forge+Spigot混合端 | 国产，中文支持好 | 更新较慢，社区较小 | 国内玩家为主的服务器 |

### 🎯 如何选择服务端？

**推荐优先级：**

1. **纯模组服务器** → 选择 **Forge**
   - 适合：只玩模组，不需要任何插件功能
   - 优点：兼容性最佳，稳定性最高

2. **模组+插件混合服** → 选择 **Arclight** 或 **Mohist**
   - **Arclight**：如果需要更好的插件兼容性（基于Bukkit）
   - **Mohist**：如果更注重服务器性能优化（基于Paper）

3. **国内玩家为主** → 可以尝试 **CatServer**
   - 优点：中文文档丰富，QQ群支持活跃
   - 缺点：版本更新较慢

### 💡 本教程选择说明

**本教程使用 Arclight 作为示例服务端**，原因如下：
- 同时支持Forge模组和Bukkit插件
- 可以安装管理类插件（如EssentialsX、LuckPerms等）
- 兼容性较好，适合大部分整合包
- 雨云平台直接支持一键安装

> [!NOTE]
> 如果你的整合包与Arclight不兼容，可以切换为Mohist或纯Forge端，配置步骤基本相同。

## 1️⃣ 重装服务器
1. 登录雨云的管理面板，进入服务器列表
2. 找到你申请的游戏云服务器，选择重装/切换游戏，如图进行选择
    - Minecraft Java版-ForgeMod服
    - 下面的服务端选择Arclight和Mohist都可以，我选择的是Arclight
3. 勾选确认操作并放弃服务器内数据
4. 点击执行操作，等待服务器重装完成，一般一分钟左右就好了
{{< image src="https://img.san3.cn/img/5ceda53391dcb9d3.webp" caption="重装服务器" >}}
5. 此时会弹出选择正版验证或者离线验证的提示，选择离线验证即可，如果你和你的小伙伴都有正版账号也可以选择正版验证

## 2️⃣ 下载整合包服务端
在模组网站找到你要玩的整合包，并下载对应的服务端文件。
例如，我使用的是 [MC落幕曲整合包](https://pan.quark.cn/s/4e69ec77f734)，整合包作者[B站视频链接](https://b23.tv/JAirp3c)记得给作者一键三连，
下载服务端压缩包后解压到服务器目录。
上传文件至服务器可以使用雨云的管理面板直接上传，不过大文件建议使用工具如 WinSCP 或 FileZilla 进行上传。
这里以winSCP为例：
1. 打开 WinSCP，输入服务器的 IP 地址、用户名和密码进行连接([参考雨云官网教程文档](https://www.rainyun.com/docs/rgs/practice/mcsmFileManage))
    - 协议选择SFTP
    - 主机名：填入获取到的服务器地址
    - 端口：22
    - 用户名：填入获取到的用户名
    - 密码：填入面板密码
2. 连接成功后，将下载的整合包服务端文件拖拽到服务根目录中
3. 确保文件上传成功后，进入[服务器管理面板](https://mcsm.rainyun.com/#/customer)进入控制台-->文件管理，找到压缩包将压缩包解压然后将文件都移动到根目录下
    - 可以在mods文件夹中加入chunks预加载模组，提升服务器性能    [下载链接](https://www.curseforge.com/minecraft/mc-mods/chunky-pregenerator-forge)
4. 删除压缩包文件，避免占用空间
5. 修改启动脚本
   - 在根目录下找到 `启动脚本(可修改).sh` 文件，使用文本编辑器打开
   - 将`start.sh`内的内容复制粘贴到 `启动脚本(可修改).sh` 中
   - 保存并关闭文件

## 3️⃣ 配置服务器
先启动一遍服务器，等待服务器生成配置文件。
然后停止服务器，进入服务器目录，找到 `server.properties` 文件。
1. 使用文本编辑器或者使用mcsm面板服务端配置文件进行以下配置：
    - `server-port=25565`（如果需要更改端口，可以修改此处）

    - `motd=欢迎来到落幕曲整合包服务器` （自定义显示的内容）
    - `max-players=4`（根据需要调整最大玩家数量）
    - `spawn-protection=0`（如果不需要出生点保护，可以设置为0）
    - `view-distance=10`（根据服务器性能调整视距）
修改完成后，保存并关闭文件。    
2. 如果加入了chunks预加载模组
    在控制台输入以下命令来预加载世界：
    `chunky radius 1000`回车`chunky start`回车（在主世界中以 0,0 为中心的正方形中生成块，半径为 1000 块）等待区块加载完成后，输入以下命令来预加载下界：
    `chunky world the_nether`回车`chunky shape circle`回车`chunky spawn`回车`chunky radius 1000`回车`chunky start`回车（在以下界生成点为中心的圆圈中生成块，半径为 1000 方块）等待区块加载完成
## 4️⃣ 进入游戏
1. 打开我的世界客户端，选择多人游戏
2. 点击添加服务器，输入服务器名称和IP地址（可以在雨云的管理面板中找到服务器的IP地址）
3. 点击完成，然后选择刚添加的服务器，点击加入游戏
4. 如果一切配置正确，你应该能够顺利进入服务器并开始游戏

#### 有问题可以私信我
我的邮箱：boke@shimoxi.dpdns.org
