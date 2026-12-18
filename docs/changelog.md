---
title: 更新日志
readingTime: false
lastUpdated: false
contributors: false
changelog: false
editLink: false
aside: false
externalLinkIcon: false
---

## [v2.2.0](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v2.2.0) <Badge type="tip" text="2026-12-15" />

### ✨ 新增功能 (Features)

- 引入桌面端浏览器扩展详情弹窗与顶栏入口
- 引入课表顶栏快捷切周与日期跳转功能，优化浮动会话状态管理
- 引入日历自动同步机制与同步服务设置
- 引入 CalDAV 同步与独立日历服务页面，重构日历导出与系统日历写入架构
- 引入自动模式时间偏移与开机闹钟恢复，重构通知调度与设置组件
- 引入浏览器插件桥接机制与设置界面，支持 WebSocket 通信、握手鉴权与适配器代码推送
- 引入跨平台路由分发机制与各平台专属页面标记接口，实现 Android、iOS 及桌面端特有界面的扩展支持
- 引入开机自启动支持，托盘新增自启动菜单项并适配后台静默启动机制
- 引入桌面端课程通知与原生打包分发配置，完善多平台图标、安装程序与运行时日志支持
- 引入 FileKit 替代 AWT 文件选择器，新增文件拖拽导入支持
- 引入系统托盘支持，重构 Toast 浮窗机制与语言动态响应
- 引入矢量应用图标与单色图标支持，为桌面端配置独立菜单 Logo
- 新增桌面端 Toast 消息浮窗，支持动态图标背景与主题响应，重构版本信息注入
- 引入 Nucleus 框架重构桌面端窗口装饰与打包配置，完善跨平台深色模式与语言设置

### 🐛 Bug 修复 (Bug Fixes)

- 补充 GraalVM 静态分析反射元数据，适配 DataStore 与 Kotlin 集合
- 适配桌面端窗口控件内边距，优化标题栏布局
- 为周课表界面添加默认背景 Surface 组件，确保主题背景正确渲染
- 修复周次选择器单双周标签误选中问题 (#173)
- 修复课程详情弹窗图标与首行文本纵向未对齐问题 (#172)

### 💡 功能与体验优化 (Improvements)

- 优化 WebDAV 与 CalDAV 配置管理、UI 表单校验及桌面端窗口状态持久化，补充 GraalVM 反射元数据
- 引入桌面端窗口状态持久化与显示逻辑优化

### 🚀 性能与代码改进 (Improvements)

- 引入 Protobuf 与 JSON-RPC 重构浏览器插件通信协议
- 引入显式 ScheduleUiState 重构周课表加载与初始化流程，集成 Android 12+ 原生启动屏并优化导航指示器渲染
- 基于 Koin 重构图片裁剪能力架构，并接入 kmp-zip 实现 iOS 端 Zip 压缩支持
- 升级 Material 3 Expressive 组件架构，重构设置项分组规范并引入下拉选择菜单
- 基于 FileKit 重构跨平台文件管理与分享架构，优化数据库路径依赖注入
- 引入 Koin 多平台能力桥接架构，重构动态取色与 WebView 组件，扩展桌面端系统强调色支持
- 更新桌面端托盘图标与应用图标资源
- 重构自适应导航架构，引入胶囊导航栏并支持手势拖动切换，全面优化各页面布局内边距与滚动适配
- 重构导航架构引入多栈导航支持，基于 Navigation 3 优化页面注册与路由分发
- 重构贡献者界面，采用 Settings 组件统一列表样式，并优化窗口内边距适配
- 使用通用设置组件重构备份、更多与快捷操作界面，统一卡片布局并更新仓库地址
- 全面更新应用 Logo 与图标资源，优化开发者模式徽标展示
- 重构学校选择列表 UI，抽离字母索引组件并优化 Edge-to-Edge 适配
- 引入统一的设置分组组件库并重构各端设置页面，优化 Scaffold 边距下发与 Android 导航栏适配
- 将 Android 专属应用设置独立拆分至专用模型与仓库并实现旧数据迁移，重构通知设置页面及权限动态交互逻辑
- 引入多平台 DataStore 集中管理应用配置，将 JVM 本地化设置从 properties 迁移至 DataStore，并优化桌面端标准输出日志重定向与 Koin 注解配置
- 引入 rememberUpdatedState 优化 ScheduleGrid 组件的 actions 回调引用，避免闭包陈旧与副作用重复触发
- 引入 AppStorage 统一管理 SecureCrypto 密钥存储路径，优化密钥缓存与 KeyStore 安全写入机制
- 升级 Compose Multiplatform 及核心依赖版本，优化 Web 桥接协议 prompt 校验器动态解析逻辑
- 引入 DesktopAppController 统一管理桌面端窗口生命周期与托盘通知交互，重构备份协议版本字段为 schemaVersion，优化桌面端打包配置
- 引入 Web 适配脚本包装函数，实现 IIFE 沙箱隔离与异常捕获机制，优化脚本执行稳定性
- 引入 GraalVM 原生镜像配置与反射元数据，调整桌面端版本号注入方式并精简 Android 构建配置
- 统一跨平台判断机制，引入 TargetPlatform 与 PlatformEnvironment 替代分散的平台属性，优化导航动画与桌面端构建配置
- 优化大屏导航过渡动画与 BottomSheet 状态管理，添加课表加载占位过渡

## [v2.1.0](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v2.1.0) <Badge type="tip" text="2026-10-06" />
### ✨ 新增功能 (Features)
- desktop平台初始支持 (#155)
- 优化 WebView SSL 证书错误处理，新增安全警告弹窗
- 支持部分应用设置备份与还原，统一重构备份版本号管理
- 支持深浅色模式独立壁纸设置，优化主题样式配置
- 引入假期与调休管理功能，重构底层节假日逻辑并优化调课体验
- 支持通过外部文件（Intent）导入课表，优化文件选择与页面自动导航
- 支持设置与展示课程学分
- 重构数据备份恢复架构，增加组合作息方案导入导出支持
- 支持桌面小组件独立外观样式定制并重构原生渲染层
- 重构导航框架，支持悬浮动态导航栏并优化页面布局
- 重构作息调度系统，支持公共作息与动态组合作息方案
- 课程详情支持分页查看重叠课程并优化 UI
- 引入 Material3 Adaptive 并实现自适应导航架构
### 🐛 Bug 修复 (Bug Fixes)
- 统一快捷操作中的周次计算逻辑
- 修复设置与今日日程页面的列表底部边距适配
- 修复 iOS 主题切换异常
### 💡 功能与体验优化 (Improvements)
- 教务导入页面添加更新适配仓库跳转按钮，多方案课程编辑支持快捷统一设置颜色
- 优化 Android 通知与小组件显示并清理冗余资源
- 优化弹窗按钮样式并完善周视图底部边距适配
- 更新默认配色风格为 TonalSpot
- 优化部分页面的显示行为
### 🚀 性能与代码改进 (Improvements)
- 优化桌面小组件刷新逻辑，新增同步流防抖机制
- 优化导航栏动画布局，实现固定总宽度与平滑展开效果
- 提取课表 UI 模型与工具函数，优化课表周计算与 WebView 桌面模式
- 优化 Ktor HTTP 引擎配置，针对不同平台切换至原生实现
- 统一默认主题色并重构主题设置页面逻辑

::: warning 实验性支持
桌面端仍在开发完善中，可能存在不稳定或功能缺失，暂不建议作为日常主力使用。如遇问题，欢迎反馈。
:::

## [v2.0.0](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v2.0.0) <Badge type="tip" text="2026-08-16" />
### ✨ 新增功能 (Features)
- 引入 MaterialKolor 动态配色并优化主题与 UI 细节
### 🐛 Bug 修复 (Bug Fixes)
- 优化 WebView 界面状态栏适配并实现软键盘自动避让
### 💡 功能与体验优化 (Improvements)
- 优化深浅模式切换的ui体验
- 优化“学期结束”状态显示，将超出周数改为更精确的已结束天数
### 🚀 性能与代码改进 (Improvements)
- 迁移 Material 图标至本地矢量资源并移除相关依赖
- 迁移离线资源初始化与分享缓存至 shared
- 将通知/设置同步移至 shared 并简化 SyncManager
- 优化同步管理与通知权限交互
- 将 UI 迁移至 shared 模块以支持 KMP
- 将 model 配置迁移到 shared
- 将 proto 配置迁移到 shared
- 迁移数据库层至 KMP 并升级 Room 3.0 Multiplatform
- 迁移项目架构至 Kotlin Multiplatform (KMP)
- 迁移 Git 实现至 KGIT 并优化仓库同步逻辑
- 迁移依赖注入框架从 Hilt 至 Koin
- 将数据层和工具类迁移至 shared 模块以支持 KMP

## [v1.2.5](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.2.5) <Badge type="tip" text="2026-07-13" />
### ✨ 新增功能 (Features)
- 课表选择对话框支持快速新建课表
- 点击课程块展示详情弹窗
### 🐛 Bug 修复 (Bug Fixes)
- 仅在有效教学周允许添加课程并传递当前周次信息
### 💡 功能与体验优化 (Improvements)
- 优化今日课表排序逻辑并实现自动滚动至当前课程
- 优化课程详情页周次显示及布局调整
- 星期栏年份位置新增简单周次显示
- 优化日程头部布局及文字显示，增加日期自适应隐藏逻辑
- 优化课程块时间显示逻辑，支持 24 小时模式显示起止时间
- 完善数据转换接口中时间段别名限制
### 🚀 性能与代码改进 (Improvements)
- 移除课程块中的多课程重叠堆叠图标及相关逻辑

## [v1.2.4](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.2.4) <Badge type="tip" text="2026-06-22" />
### ✨ 新增功能 (Features)
- 支持课表样式备份与恢复并优化备份模块容错性
- 实现数据备份与恢复功能，支持 WebDAV 云同步及本地文件导出
- 支持跨周挂起拖拽并新增悬浮挂起课程展示
 -引入24小时时间轴模式并支持交互式手势调课
- 扩展课程预设数据模型并支持更多字段的自动填充
### 💡 功能与体验优化 (Improvements)
- 增强课程导入校验逻辑并优化时间段管理
- 优化课表拖拽交互逻辑并完善 24 小时模式兼容性
- 优化底部导航栏的折叠动画表现并实现布局间距动态联动
- 提升 ScheduleGrid 滚动状态控制并优化底部导航栏显示逻辑
- 优化时间段管理逻辑并增加时间冲突校验

## [v1.2.3](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.2.3) <Badge type="tip" text="2026-05-20" />

### ✨ 新增功能 (Features)
- 支持将课表一键同步至系统日历
- 支持时间段自定义别名并优化相关 UI 显示
### 💡 功能与体验优化 (Improvements)
- 优化课表合并块视觉表现，支持局部非本周课程视觉降级效果
- 优化 RGB 输入框的文本输入逻辑与交互体验
- 去除 WebView 强制加入的 X-Requested-With 请求头 ([#83](https://github.com/ShiGuangSchedule/shiguangschedule/pull/83))
- 课表页面右上角添加快捷切换课表按钮 ([#79](https://github.com/ShiGuangSchedule/shiguangschedule/pull/79))

## [v1.2.2](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.2.2) <Badge type="tip" text="2026-04-19" />

### ✨ 新增功能 (Features)
- 支持在课程中添加备注信息
- 支持自定义课表页面及课程块的文字颜色
### 💡 功能与体验优化 (Improvements)
- 优化课表导入导出逻辑并支持备注字段迁移
- 优化滚动选择器的滚动选中逻辑
- 优化今日课表与周课表的状态显示与架构逻辑
- 优化深色模式状态管理逻辑
- 优化桌面小组件布局与课程显示逻辑
- 优化课程导入逻辑，实现同名课程自动分配相同颜色
- 新增主题设置功能并支持自定义主色调
- 新增启动页设置
- 优化课程冲突逻辑，更换非本周课程视觉提示 ([#71](https://github.com/ShiGuangSchedule/shiguangschedule/pull/71))
- 优化非本周课程显示
- 为滚动选择器添加动画效果
### 🚀 性能与代码改进 (Improvements)
- 迁移导航框架至 Navigation 3 并重构页面路由机制
- 将样式设置界面的 UI 组件提取到独立文件便于维护

## [v1.2.1](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.2.1) <Badge type="tip" text="2026-03-27" />

### ✨ 新增功能 (Features)
- 引入学校访问历史记录并优化列表索引交互
- 优化时间段管理逻辑、修复 ICS 导出日期对齐问题并改进 UI 体验
- 个性化支持文字居中对齐、边框样式自定义及样式设置交互优化
- 为课程编辑界面添加未保存更改的退出拦截提醒
- 优化仓库更新界面交互与 Git 同步日志显示
- 引入非本周课程显示功能并重构课程重叠处理逻辑
- 添加当前时间段高亮显示功能
- 优化课表界面显示并在网格左上角新增年份显示
- 引入垂直列表桌面小组件并优化现有组件渲染逻辑
- 新增穿戴设备同步兼容模式并重构通知设置界面
- 预见式返回动画
- 重构课程编辑功能，支持多课程方案管理
- 新增上课进度条提醒功能，在支持的设备引入实时课程进度通知
- 新增语言切换功能
### 🐛 Bug 修复 (Bug Fixes)
- 优化双日小组件无课状态的文本显示逻辑
- 修复英文状态下课表星期显示文本过长的问题
💡 功能与体验优化 (Improvements)
- 课程提醒增加live updatas属性，移除实时课程进度条
- 优化逻辑，周起始日设置与周末显示双向联动
- 优化 WebView 桌面模式兼容性并调整勿扰模式逻辑
- 课表页状态栏沉浸
### 🚀 性能与代码改进 (Improvements)
- 优化桌面小组件课程指示条样式
- 优化 UI 界面样式与交互体验
- 引入安全导航机制并优化界面切换动画
- 优化 Compose 导航动画逻辑并重构 AppNavigation
- 优化课程提醒与勿扰模式的闹钟管理机制
- 提取图片裁剪逻辑为通用组件
- 将应用设置从 Room 数据库迁移至 DataStore
- 引入 Hilt 依赖注入框架并优化 ViewModel 配置
- 重构 WebView 组件并优化显示
- 移除旧的语言切换逻辑，改用 Appcompat 库实现
### 🚧 其他提交 (Other Commits)
- 壁纸缩放裁剪功能

## [v1.1.13](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.1.13) <Badge type="tip" text="2026-02-03" />
### ✨ 新增功能 (Features)
- 新增快捷操作页面与基于日期快速删除课程功能
### 🐛 Bug 修复 (Bug Fixes)
- 修复冲突课程渲染异常问题
### 💡 功能与体验优化 (Improvements)
- 增强调课功能
- 样式页面添加网格线隐藏开关
- 优化课表页面加载逻辑，使切换课程更加平滑

## [v1.1.12](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.1.12) <Badge type="tip" text="2026-01-16" />
### ✨ 新增功能 (Features)
- 重构小组件底层支持课程颜色同步,今日课程支持课程颜色同步
- 个性化定制你的课表页面,新增个性化配置编辑页面
- 新增课程管理页面,支持全局管理,具有课程灵活的添加和删除模式
- 新增软件检查更新支持
- 增加课程自定义时间的选项
### 🐛 Bug 修复 (Bug Fixes)
- 修复部分小组件对于假期状态的不显示问题
### 💡 功能与体验优化 (Improvements)
- 重构小组件底层实现,进一步缩小软件包体积
- 优化自定义课程的显示逻辑以及编辑自定义课程时间的输入优化
### 🚀 性能与代码改进 (Improvements)
- 重构课表底层为"真日历"模式，实现无限滚动和数据加载优化

## [v1.1.11](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.1.11) <Badge type="tip" text="2025-11-10" />
### ✨ 新增功能 (Features)
- 添加英语和繁体中文的翻译
- 添加多语言支持依赖与模板
- 教务导入新增课表配置调用js函数
- 新增上课自动开启勿扰功能选项
- 新增每周起始日选项,更多设置项可以随课表切换
### 💡 功能与体验优化 (Improvements)
- 更改课程块颜色支持,更加适配深浅ui模式的颜色风格
- 小部件字符文本添加超出省略效果
- 小组件添加明日课程预告
- 文件导入导出优化,教务导入逻辑优化
- 为小部件添加自适应效果以适配更多屏幕

## [v1.1.10](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.1.10) <Badge type="tip" text="2025-10-20" />

::: warning 重要提示
教务适配数据结构重构，如果是旧版本通过安装包升级需要在`我的-更多-更新教务适配仓库`更新新的适配数据！旧版本已经不可以使用更新教务适配仓库选项了，因为更新的数据无法解析。
:::

### ✨ 新增功能 (Features)
- 添加新风格近日课程组件,新风格小组件深色适配
- 重构小组件样式
### 🐛 Bug 修复 (Bug Fixes)
- 修复导入完成后无法自动跳转到周课表页面的问题
### 💡 功能与体验优化 (Improvements)
- 更改底部导航栏视觉效果
- 优化小组件显示效果
- 调整微小部件样式
- 优化电脑模式显示效果
### 🚀 性能与代码改进 (Improvements)
- 调整导入按钮的位置
- ui改进
### 📚 文档更新 (Documentation)
- 在README.md中添加关于项目版本的说明
### 🚧 其他提交 (Other Commits)
- improve：新增ITDONG镜像库(三网优化)
- ci :修复问题

## [v1.0.8](https://github.com/ShiGuangSchedule/shiguangschedule/releases/tag/v1.0.8) <Badge type="tip" text="2025-10-11" />
### 🚧 其他提交 (Other Commits)
- 添加发布构建
- 关闭开发者版本仓库检查行为,添加开发者DevTools调试选项
- 更新自动构建配置
- 双版本开发,web可使用http协议
- 更新镜像仓库