<div align="center">

# RedisPanel

**原生 macOS Redis 桌面客户端**

免费 · 无广告 · 无内购 · 无遥测

[官网](https://mate.gtools.cn/rp/) · [Mac App Store](https://apps.apple.com/app/id6844956497)

简体中文 / [English](README.en.md)

</div>

---

### 简介

RedisPanel 是一款**免费**的原生 macOS Redis 桌面客户端(SwiftUI + AppKit),把日常用 Redis 要开的一堆工具收进一个应用:连接管理、键空间浏览与在线编辑、内置控制台、服务器诊断、ACL 管理、Markdown 笔记。

- 纯原生 Swift 实现,仅依赖一个第三方包(swift-cmark,用于笔记的 Markdown 解析)
- 简体中文 / 繁體中文 / English 三语界面
- 所有数据(连接档案、笔记)只保存在本机,不上传任何东西;密码可选存入 macOS 钥匙串
- 无更新检查、无内嵌统计,装完就是离线的

### 应用截图

**连接管理**

![连接管理](https://image.gtools.cn/rp/chs-light-001.png)

**键值管理**

![键值管理](https://image.gtools.cn/rp/chs-light-002.png)

**控制台**

![控制台](https://image.gtools.cn/rp/chs-light-003.png)

**服务器信息**

![服务器信息](https://image.gtools.cn/rp/chs-light-004.png)

**笔记**

![笔记](https://image.gtools.cn/rp/chs-light-005.png)

**操作记录**

![操作记录](https://image.gtools.cn/rp/chs-light-006.png)

### 功能一览

#### 连接管理

- **连接方式**:直连(TCP + ACL 用户名密码)、TLS(自签放行 / 自定义 CA / 双向 mTLS)、SSH 隧道(私钥 / ssh-agent / 密码)、Sentinel(多哨兵、主从自动切换)、Cluster(自动识别、槽路由、MOVED/ASK 重定向、Docker/NAT 端口映射)、Unix 套接字
- **档案管理**:分组 + 环境标签(本地 / 测试 / 生产)、备注、连接串复制;密码存 macOS 钥匙串(可选仅本次运行)
- **只读模式**:界面上的写操作一律拦截,连生产库更安心

#### 数据

- SCAN 游标分页浏览(TablePlus 同款),键名过滤支持 包含 / 前缀 / 后缀 / 精确匹配
- **七类在线编辑**:String / Hash / List / Set / ZSet / Stream / RedisJSON,行级增删改;二进制值自动按十六进制打开
- JSON 语法高亮(深浅色自适应);键头直显 有效期 / 内存占用 / 底层编码
- 键操作:重命名、克隆(保留 TTL)、多选删除、批量 TTL、新建键
- **批量导入导出**:JSON(结构化值)或 Redis 命令脚本(字节安全转义、含 TTL、可整段回放)

#### 控制台

- 多行编辑器:每行一条命令,⌘↩ 运行,命令写完留在编辑器里可改可重跑
- 命令词按 ACL 类别着色(写 = 红、读 = 橙);命令名 / 键名自动补全
- **命令文档面板**:内置 592 条命令的语法 / 时间复杂度 / ACL 类别 / 示例(数据来自 redis/docs,离线可用)
- 多页签互不干扰;危险命令二次确认;阻塞命令(BLPOP 等)自动走临时连接,不占共用连接

#### 信息

- **概览仪表盘**:版本 / 运行时长 / QPS / 内存 / 命中率统计卡 + 内存 / QPS 双曲线(实时采样)
- INFO 分区浏览、慢日志查看与清空、客户端列表与 KILL
- **大 Key 扫描**:逐节点 SCAN + MEMORY USAGE,按占用排序 Top50
- 集群节点表(角色 / 槽位 / 连接状态);**ACL 用户管理**(Redis 6+):新建 / 追加规则 / 删除

#### 笔记

- 全局 Markdown 笔记(⇧⌘N 随时呼出):分组 / 收藏 / 废纸篓 / 全文搜索
- 源码着色 + 渲染预览一键切换;列表项 / 引用自动续写;自动保存

### 系统要求

macOS 12+,提供 Apple Silicon 与 Intel 两种构建。

### 下载

- **DMG 安装包**(Apple Silicon 与 Intel):[Releases](../../releases)
- **Mac App Store**:见[官网](https://mate.gtools.cn/rp/)(沙盒运行,数据与 DMG 版相互独立)

### 提交 Issue

提 issue 前请先搜索是否已有同类问题。为方便定位,请尽量附上:

1. 应用版本(「关于」面板可查)与 macOS 版本
2. Redis 版本与连接方式(直连 / TLS / SSH 隧道 / 哨兵 / 集群 / 套接字)
3. 复现步骤、期望结果与实际结果
4. 界面问题请附截图;功能建议请说明使用场景

> ⚠️ 请勿在 issue 中张贴密码、密钥、连接串或生产数据等敏感信息。
