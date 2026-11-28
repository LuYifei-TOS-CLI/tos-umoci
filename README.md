# umoci for TerraMaster TOS

运行 umoci，对 NAS 上保存的 OCI 容器镜像进行离线解包、检查和重新打包。上游开发者为 Aleksa Sarai and umoci contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-umoci/releases)

```sh
umoci unpack --rootless --image ./image-layout:latest ./bundle
```

先准备包含 latest 标签的 OCI 镜像目录，并确保输出目录尚未存在。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/opencontainers/umoci/releases/tag/v0.6.0) · [对应版本源码](https://github.com/opencontainers/umoci/tree/v0.6.0)
