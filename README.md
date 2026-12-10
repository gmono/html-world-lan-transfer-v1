# 近传 · Windows x64 成品

本仓库仅保存近传 v1 的发布说明、校验值与最终成品，应用源码与构建工作流保持私有。

便携 ZIP 发布在 Releases。完整解压后双击 nw.exe，不要只移动 EXE。接收文件保存在 data/收到的文件，状态保存在 data/.data；目录需要可写权限。

手机连接同一局域网，在电脑中选择“连接设备”，扫码或打开显示的地址。服务使用 TCP 8787，局域网发现使用 UDP 8788。退出电脑应用会同时停止服务。

Windows x64，NW.js 0.121.0 SDK 运行时（编译器不随包分发）。未进行代码签名，Windows 可能显示未知发布者。

## Windows 1.0.1

[下载便携 ZIP 与校验文件](https://github.com/gmono/html-world-lan-transfer-v1/releases/tag/v1.0.1-windows)。

Windows Server 2025 CI 已实际打开最终成品，验证消息、文件流落盘、首次信任、设备发现、二维码、窗口控制、退出和重启恢复；源码 17 项回归通过。WorkData Windows 10 Docker 复测遇到会话注销与连接故障，未取得最终包完整运行报告，不能视为通过。真实手机、跨机器 Wi-Fi、防火墙与大文件性能仍待验证。
