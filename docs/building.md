# 开发与构建

[返回项目首页](../README.md)

## 源码结构

```text
openwrt-iptv/   OpenWrt 服务、LuCI、配置、打包与测试
iptv-client/    平台认证、业务发现、频道和 EPG 解析组件及测试
```

两部分源码均在本仓库中，不需要原始研究工作区或机顶盒备份。

## 本地测试与构建

开发机安装 Python 3、Node.js，执行：

```sh
python -m pip install -r requirements-dev.txt
python -m unittest discover -s openwrt-iptv/tests
python -m unittest discover -s iptv-client/tests
node openwrt-iptv/tests/readiness-render-check.cjs
```

在 OpenWrt 25.12 SDK 根目录执行以下命令。软链接保留对相邻 iptv-client/ 的访问。
Makefile 自动调用 build.py 准备文件，包的版本、依赖、配置保护及生命周期入口都在 Makefile 中定义。

```sh
ln -s /path/to/openwrt-iptvhelper/openwrt-iptv package/luci-app-iptvhelper
make defconfig
make package/luci-app-iptvhelper/compile V=s
```

测试不能替代 OpenWrt 上的锁、服务生命周期、真实认证、播放和重启验收。Windows 测试对部分 Linux 能力使用模拟。

