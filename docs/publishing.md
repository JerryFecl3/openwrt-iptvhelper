# 安装和发布

通过 [openwrt-feed](https://github.com/JerryFecl3/openwrt-feed) 的订阅说明核对公钥并添加对应架构的索引。
仅在聚合源可用后移除旧源，按仓库首页说明按包名安装。旧版本的发布附件保留。
[独立发布](https://github.com/JerryFecl3/openwrt-iptvhelper/releases) 中的 APK 带有项目签名。
信任项目公钥后，可在下载目录验证发布清单：

```sh
openssl dgst -sha256 -verify /path/to/iptvhelper-public.pem -signature manifest.sig manifest.json
```

还需核对清单中的仓库、标签、文件名及下载文件 SHA256。通过聚合源安装只需信任聚合源公钥。

## 维护

版本定义在 `openwrt-iptv/Makefile`。合并前运行测试，手动触发工作流只构建。
推送与元数据匹配的标签（例如 `v0.4.3-r1`）后，公共工作流会验证架构覆盖、逐包签名、
验签并创建 Release。更新公共工作流时同步修改两处提交号。签名私钥仅存于项目 Actions Secret。
