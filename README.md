# NorthOnline联机Mod简介

> NorthOnline是由B站up主<strong>「白兔子天下第一」</strong>个人开发，面向Steam版《Bad North》的免费Mod。

最多支持8名玩家协同作战。每位玩家指挥自己的部队，并独立管理将领和升级。

[版本下载](https://github.com/arkplayer999/NorthOnline/releases) · [安装指南](安装指南.md)

以下图文适用于该Mod的<strong>「团结则存」</strong>版本（NorthOnline 0.3.1）。

## 创建与加入房间

### 多人游戏

进入游戏后，点击主菜单第二行的「多人游戏」。

![主菜单上的多人游戏入口](images/主菜单.png)

进入「多人游戏」后，想当房主就点「创建房间」，想加入好友房间就点「加入房间」。

![多人游戏页面上的创建房间和加入房间选项](images/多人游戏.png)

### 创建房间

点击「创建房间」后，首次游玩可创建新存档。如果之前玩过，也可以选择旧存档。

> 多人存档与单人存档互不影响。

![创建房间时选择多人存档](images/创建房间.png)

### 加入房间

点击「加入房间」后，若有steam好友已创建房间，则列表里能直接看到他的房间，如下图第一栏所示。

> 点击想进的房间即可加入。若加载超过10秒，请重新加入。

![加入房间页面上的好友房间](images/加入房间.png)

### 选择将领

进入房间后，点击「开始」前，可以在选角页自行调整初始旗帜与藏品。

> 每个人的手抄本解锁进度互不影响，可选范围与单人模式一致。

**房主视角**

![房主看到的选角页](images/选角页-房主.png)

**房客视角**

![房客看到的选角页](images/选角页-房客.png)

## 玩法介绍

### 岛屿内

#### 登岛

首个登岛玩家的部队会直接出现在岛上。之后登岛的玩家可自行选择登陆点，乘船登岛。

**玩家B视角**

![玩家B选择登陆点](images/登陆.png)

**玩家B部署后，玩家C视角**

![玩家C看到的登岛过程](images/看登陆.png)

#### 标记

按 **T** 进入标记模式，再按一次 **T** 即可退出。标记模式下，点击地面会放置一个持续5秒的标记，并自动退出标记模式。

![岛屿上的共享标记](images/标记.png)

### 岛屿外

#### 独立升级页

每位玩家拥有独立的升级页。点击玩家头像可查看其他玩家的升级页，并互相转让资源。

**玩家A查看自己的升级页**

![玩家A的升级页](images/升级页-A.png)

**玩家C查看自己的升级页**

![玩家C的升级页](images/升级页-C.png)

**玩家A查看玩家C的升级页**

![玩家A查看玩家C的升级页](images/升级页-A看C.png)

#### 新兵种

为适应大型地图，多人模式内置了两种独特的新兵种。

![多人模式新增的兵种](images/新兵种.png)

**支援兵搭建栅栏**

![支援兵搭建的栅栏](images/支援兵.png)

**医疗兵补员**

![医疗兵为友军补员](images/医疗兵.png)

## 问题反馈

可加群1017190122反馈，也可在GitHub直接反馈。反馈时请提供Mod版本、房间人数、当时是房主还是房客、触发问题的操作并附上日志。[提交反馈](https://github.com/arkplayer999/NorthOnline/issues)

> 附上的日志中，可遮盖Steam ID、房间ID和包含本机用户名的文件路径，以保护隐私。

## 致谢与第三方说明



### 创意鸣谢

感谢B站up主**林风柳**的联机演示。这段视频让我看到了《Bad North》实现联机的可能，也是我开始制作NorthOnline的契机。[【北方绝境MOD】联机模式](https://www.bilibili.com/video/BV1RNaG6gErg)

> NorthOnline与林风柳的个人Mod《旧灰复燃的战旗》各自独立开发。虽皆有联机功能，但二者并无依赖关系，切勿混淆。



### 测试鸣谢

感谢不愿意透露姓名的Andy先生、lk先生、Reira先生、艾露先生参与内部测试。同时感谢所有参与录制和问题反馈的玩家。



### 项目声明

NorthOnline是由B站up主<strong>「白兔子天下第一」</strong>个人开发，面向Steam版《Bad North》的免费Mod。游玩需要自行安装Steam版《Bad North: Jotunn Edition》以及BepInEx。

原游戏由Plausible Concept开发、Raw Fury发行。BepInEx由其项目团队维护，可按安装指南单独下载。[Steam 游戏页](https://store.steampowered.com/app/688420/Bad_North/) · [BepInEx 官方仓库](https://github.com/BepInEx/BepInEx)

联机组件NorthRelay使用Valve的Steamworks API、Steamworks.NET 2024.8.0和.NET 8.0.33。[Steamworks 文档](https://partner.steamgames.com/doc/sdk/api) · [Steamworks.NET 许可证](https://github.com/rlabrecque/Steamworks.NET/blob/2024.8.0/LICENSE.txt) · [.NET 第三方声明](https://github.com/dotnet/runtime/blob/v8.0.33/THIRD-PARTY-NOTICES.TXT)
