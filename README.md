# 近传 · Windows x64 成品

本仓库保存近传 v1 的发布说明、校验值、免费标准 CI 工作流与最终成品；应用源码与私有源码仓库保持私有。

便携 ZIP 发布在 Releases。完整解压后双击 nw.exe，不要只移动 EXE。接收文件保存在 data/收到的文件，状态保存在 data/.data；目录需要可写权限。

手机连接同一局域网，在电脑中选择“连接设备”，扫码或打开显示的地址。服务使用 TCP 8787，局域网发现使用 UDP 8788。退出电脑应用会同时停止服务。

Windows x64，NW.js 0.121.0 运行时（编译器不随包分发）。未进行代码签名，Windows 可能显示未知发布者。

## Windows 1.0.2

[下载便携 ZIP 与校验文件](https://github.com/gmono/html-world-lan-transfer-v1/releases/tag/v1.0.2-windows)。SHA-256：`c1d7aa99870ea81309e076469c5b68799c6c15b9b1301106ec9f691da34e73ef`。

免费标准 Windows CI [53205313149](https://github.com/gmono/html-world-lan-transfer-v1/actions/runs/53205313149) 以只读部署密钥拉取固定私有源码 `d5514178b8fca7f08b7120839afd5a9773ae7e3b`，26 项 Node 回归与最终成品 23 项原生验收全部通过（消息、连接确认后直接收发文件、文件流落盘、UDP 发现、二维码、窗口控制、关闭与重启恢复）。本版新增对话网关与多对话者、@ 提及、消息转发、桌面 splitter 与全局自绘右键菜单，并在非会话视图隐藏会话栏。

`windows.yml` 在 Windows runner 上检出固定源码并构建、实测后上传制品；`publish-windows.yml` 只校验已确认 SHA-256 与原生报告后创建 Release，不重新构建或检出应用源码。

## Windows 1.0.1

[历史版本](https://github.com/gmono/html-world-lan-transfer-v1/releases/tag/v1.0.1-windows)（源码 `7ad38c1e7ff090d86a918dcde4a3a22b386dddc7`，SHA-256 `f9fe660df609bc4aaf15c45469949c42bd9727c323c88edfedac754336b64d40`）。WorkData Windows 10 Docker 复测遇到会话注销与连接故障，未取得最终包完整运行报告，不能视为通过。真实手机、跨机器 Wi-Fi、防火墙与大文件性能仍待验证。
