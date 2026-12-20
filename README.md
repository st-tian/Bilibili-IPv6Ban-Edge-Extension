# Bilibili-IPv4-IPv6-Microsoft-Edge---[Readme.md](https://github.com/user-attachments/files/36605078/Readme.md)
# Bilibili IPv4 — Microsoft Edge（Windows 托盘首次使用

1. 双击 Bilibili-IPv4.exe。
2. 在 Edge 地址栏输入 edge://extensions。
3. 打开开发人员模式，选择“加载解压缩的扩展”，选择本目录中的 extension 文件夹。
4. 点击 Edge 工具栏的扩展图标，选择 Bilibili IPv4（可以固定到工具栏）。
5. 确认“本地辅助程序”显示“运行中”，点击“启用 IPv4”，然后刷新 Bilibili 页面。

## 托盘和后台运行

* 点击“隐藏到系统托盘”、最小化按钮或窗口右上角的 ×，程序会隐藏到右下角通知区域，继续运行。
* 双击蓝色数字 4 的托盘图标，可以恢复主界面；若没有看到图标，请点击任务栏右下角的上箭头。
* 界面的连接记录实时显示成功连接的域名和 IPv4 地址。
* 真正退出时，先在 Edge 扩展中恢复默认网络，再右键托盘图标选择“退出辅助程序”。
* 电脑重启后需重新打开 EXE。扩展的代理设置可能保留，辅助程序未运行时 Bilibili 可能无法访问。
* EXE 使用 Windows 自带的 .NET Framework 4.5 及以上运行环境，本机已经安装 4.8.1。无需安装 Python 或管理员权限。

## 工作方式和适用范围

采用 Edge 的 PAC 分流，将指定 Bilibili 域名交给只绑定本机 127.0.0.1:18746 的辅助程序。辅助程序仅连接允许列表中的域名、80/443 端口以及公开 IPv4 地址。HTTPS 加密由 Edge 和目标网站保持，无需安装证书。代理停止或 IPv4 连接失败时，匹配的请求不会自动切换到 IPv6。

其他域名由 Edge 直接连接，正常使用系统的 IP 协议选择。本方案适用于原来直接上网的情况。如果启用了系统代理、VPN 代理分流或其他扩展代理，请先确认兼容性，因为 Edge 每个配置文件只有一套代理配置。关闭扩展分流时会撤销本扩展的代理配置。

覆盖 Bilibili 常见自有域名及视频 CDN（bilivideo.com、bilivideo.cn、hdslb.com 等）。未来新增或第三方 CDN 域名可能需要更新列表。

