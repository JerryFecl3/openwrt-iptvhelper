# 整理验收（2026-10-28）

此次以 0.4.0-r6 已部署源码为基线，仅整理目录、文档、测试引用和示例数据，未修改生产路由器。

- 在独立 Python 虚拟环境安装 requirements-dev.txt 后，99 项助手测试、22 项客户端测试通过。
- LuCI 渲染检查通过：网络就绪、停用、网络未就绪，以及各媒体服务组合。
- build.py --archive 成功生成包含客户端模块的归档；没有使用研究目录中的源码或私有配置。
- 原有测试对废弃兼容模块 router_network 的引用改为实际使用的 network_dns。
- 测试中的现场 MAC 与管理 IP 改为合成示例值。
- 未重新构建 APK，未在本次整理中执行 SDK 编译、真实播放或重启测试。

Windows 上的单元测试不覆盖真实 Linux flock、procd、netifd、nftables 行为。新固件/架构需补充运行验收。
# 签名发行验收（2026-10-28）

- v0.4.1 / luci-app-iptvhelper 0.4.1-r1，包架构 noarch；已验证部署目标仍为 OpenWrt 25.12 / x86_64。
- 私有准备阶段先通过 Linux 99 项助手测试、22 项平台客户端测试、三种 LuCI 状态渲染、APK 与索引验签，随后才公开发布。
- 正式签名发布和 Pages 部署成功，公开软件源通过 APK 按包名 fetch 以及验签；无公钥时正确拒绝索引。
- [私有准备阶段构建记录](https://github.com/JerryFecl3/openwrt-iptvhelper/actions/runs/40653349812)
- [正式发布记录](https://github.com/JerryFecl3/openwrt-iptvhelper/actions/runs/40653728174)
- [公开软件源验收](https://github.com/JerryFecl3/openwrt-iptvhelper/actions/runs/40653837980)
- 未在路由器安装或重启任何服务；此次是构建、签名和分发验证，不代表新增实际线路/播放/升级验收。


## 0.5.0-r1 本地隔离验收

- 106 项助手测试和 22 项客户端测试通过。LuCI 模拟渲染覆盖就绪、停用、等待网络，以及自启动与实际运行状态不一致的情况。
- 使用 OpenWrt 25.12.7 x86_64 SDK 本地构建 noarch APK。测试在独立的用户、挂载、PID、网络命名空间和临时根文件系统中运行，使用 OpenWrt 的 apk、rc.common、procd、ubus、rpcd、netifd 和 ip-full。
- 分别验证全新安装、0.4.3-r2 已停用及已启用升级。模拟固件恢复 UCI 后执行首次引导脚本，核对 S19 / K80 链接，验证启动和停止不改变持久化开关。
- 使用虚拟 eth3 和文档网段地址，在 netifd 尚未启动时检查 101 保护规则。接口就绪后检查表 42420 和规则 100，断开和恢复接口后检查转发实例退出与重建。重复 stop 及停止后的 Hotplug 均未留下助手的规则。
- 验证手动 start、reload、restart、ubus 启停、自动采集开关保留、卸载和重装。未操作生产设备。
- 本次使用宿主 Python 3.13 和 OpenSSL，测试依赖包提供占位声明，转发使用长驻替身进程。未验证正式软件源依赖安装、完整固件重启、运营商认证和真实播放。
