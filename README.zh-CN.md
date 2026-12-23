# DFRobot Edge101 Arduino 板卡支持包

[English](README.md) | [简体中文](README.zh-CN.md)

这是 DFRobot Edge101 的 Arduino 板卡支持包镜像。板卡管理器索引和安装压缩包托管在本仓库，便于在原下载地址无法访问时安装。

## Arduino IDE 安装

1. 打开 Arduino IDE，进入 **文件 -> 首选项**。
2. 在 **附加开发板管理器网址** 中加入：

```text
https://raw.githubusercontent.com/cdjq/DFRobot_Edge101/main/package_Edge101_index.json
```

3. 打开 **工具 -> 开发板 -> 开发板管理器**，搜索 `Edge101` 并安装。
4. 选择开发板 **DFRobot_Edge101 -> Edge101 IOT Controller**。

## 版本

- 当前推荐版本：`1.0.1`
- 同时保留：`1.0.0`
- 核心包和工具链压缩包发布在 [Releases](https://github.com/cdjq/DFRobot_Edge101/releases/tag/v1.0.1)

安装包内容与原 `downloadcd.dfrobot.com.cn` 发布文件一致，SHA-256 校验值未改动。
