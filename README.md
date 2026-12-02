# <p align="center">Tieba Lite</p>
<div align="center">
    <a href="LICENSE">
        <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL_3.0-blue.svg">
    </a>
    <img alt="Platform" src="https://img.shields.io/badge/platform-Android-green">
    <img alt="API" src="https://img.shields.io/badge/API-24%2B-orange">
    <br/>
    <br/>
    <p>极简的贴吧<strong>第三方</strong>客户端 · HyperOS 风格重构版</p>
</div>

## 关于本分支

基于 [0ranko0P/TiebaLite](https://github.com/0ranko0P/TiebaLite) 的延续开发，将全部界面迁移到
**Miuix（HyperOS 设计语言）** 组件体系：

- **Miuix 0.9.5-rc03**（`miuix-ui / preference / icons-symbol / blur / material / glass / squircle / nav`）承载界面组件与主题，
  `ThemeController` 统一管理亮暗与动态取色；图标采用内置可变字重符号库 `MiuixIcons.Symbol`
- **顶部渐进模糊**：全部页面统一为 miuix-blur 的 `progressiveTextureBlur`（AGSL），
  通过离屏 GPU 探针探测设备 AGSL 真实可渲染性，不可用时自动降级为平面顶栏；
  模糊带与 miuix 规范对齐（状态栏 + 单行栏高，渐变在栏下缘收干净），
  下拉越界滚动同样触发渐进模糊（首页/消息页等越界偏移已贯通）
- **液态玻璃底栏**：miuix-glass 官方 `GlassNavigationBar` 悬浮底部导航，
  标签图标为实心符号（如 `NotificationReminders` 实心铃铛）
- **设置页搜索**：官方玻璃搜索胶囊（滚动/越界时显现材质，不支持设备回退实底）；
  全量设置索引 + 模糊搜索（标题/别名子串与跳字子序列四级排序），结果直达对应子页
- **HyperOS 彩色底片图标**：设置/我的页菜单为彩色圆角底片 + miuix Symbol 实心剪影（Max 字重），
  构造对齐 HyperOS 原生设置（实心剪影 + 镂空细节）
- **页面细节**：我的页账号卡片（圆头像 + 昵称/UID + 箭头，整卡可点）；
  个人主页关注/取消关注为纯 icon 玻璃胶囊（加号=关注、对勾=已关注），与 ⋮ 胶囊同源同动效
- **Squircle 连续曲率**：卡片、按钮、图片容器全面使用 squircle 形状（API 33+ 原生，以下自动回退）
- 帖子卡片、设置页、引导页、对话框、拾色器等均已按 Miuix 规范重写；
  消息聊天（chat）、热榜（hottopic）、图片浏览（photoview + Telephoto）、头像裁剪（uCrop）、
  视频播放（videoview）等模块同样完成迁移

> 包名已更换为 `com.Jeaceny.tieba.post`，可与原版并存安装。

## 分支说明

| 分支 | 用途 |
|---|---|
| `miuix` | **默认分支**兼日常开发分支，HyperOS 重构在此进行 |
| `main` | 里程碑合入（跟随上游） |

## 构建

1. 克隆仓库（默认分支即 `miuix`）
```shell
git clone https://github.com/chenbiwei520-alt/TiebaLite.git
cd TiebaLite
```

2. 配置应用签名（非必须）

编辑 `signing.properties.example` 填写密钥库路径、密钥别名与密码，保存为 `signing.properties`。

3. 开始构建
```shell
./gradlew :app:assembleRelease
```

成功后，构建产物在 `app/build/outputs/apk/release/` 下。

环境要求：JDK 17+，AGP 9.2.1 / Kotlin 2.3.21 / compileSdk 37（minSdk 24、targetSdk 35）。

## 致谢

- [Huanchengfly/TiebaLite](https://github.com/Huanchengfly/TiebaLite) — 原始项目
- [0ranko0P/TiebaLite](https://github.com/0ranko0P/TiebaLite) — 本仓库的直接上游
- [makise2060/FluxTie](https://github.com/makise2060/FluxTie) — 贴吧三方客户端 with Material Design
- [HuanCheng65/Oolong](https://github.com/HuanCheng65/Oolong) — 清爽逛吧
- [miuix](https://github.com/miuix-kotlin-multiplatform/miuix) — HyperOS 设计语言 Compose 多平台组件库
- [Starry-OvO/aiotieba](https://github.com/Starry-OvO/aiotieba) — Asynchronous I/O Client for Baidu Tieba
- [n0099/tbclient.protobuf](https://github.com/n0099/tbclient.protobuf) — 百度贴吧客户端 Protocol Buffers 定义文件合集

## 说明

**本软件及源码仅供学习交流使用，严禁用于商业用途。**

本项目为 GPL-3.0 协议的开源软件，使用前请阅读 [LICENSE](LICENSE)。