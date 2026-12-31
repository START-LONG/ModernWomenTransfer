# ModernWomenTransfer · 现代妇女杂志社内部传输

现代妇女杂志社内部使用的局域网文件互传桌面端（Windows 11）：同网段两台电脑自动发现、点对点直传文件 / 文件夹 / 文字消息，不经过云端。浅色玻璃质感界面，内置 5 套主题。

## 主要功能

- 局域网自动发现 + 手动输入 `IP:47821` 连接；点对点直传，支持多文件并行、断点续传、暂停 / 继续 / 取消
- 文字消息聊天、信任设备自动接收、传输历史与流量统计、传输完成提醒（发送成功 / 接收成功）
- 自定义头像（上传、裁剪、放大后拖动定位），同步给局域网同事
- **PDF 字体一键转曲**：在「PDF 转曲」页批量添加 PDF，一键把文字转成矢量轮廓（内置 Ghostscript 10.01.2，中文 / 英文 / 特殊符号 / 嵌入字体按原字形轮廓化），带逐页进度、取消、未嵌入字体与加密 / 损坏文件提示，可单文件或整包 ZIP 下载
- 5 套界面主题：品牌红 / 松石绿 / 藏青蓝 / 烟紫 / 琥珀金

## 下载安装

1. 打开本仓库的 [Releases](../../releases/latest)，下载最新的 `ModernWomenTransfer-<版本>-win64.zip`（约 42 MB，已内置转曲引擎）。
2. 解压后把整个 `ModernWomenTransfer` 文件夹放到任意位置（不要只拷 exe，`_internal` 是运行必需），双击 `ModernWomenTransfer.exe`。
3. 首次启动按提示创建本机账户；两台电脑连同一个局域网即可互相发现，也可在「设备」页手动输入 `对方IP:47821` 连接。

账户、传输记录、设置保存在 `%LOCALAPPDATA%\NebulaDrop`，覆盖安装或自动更新都不会丢失。

## 自动更新

客户端内置了更新地址（`https://github.com/START-LONG/ModernWomenTransfer.git`），无需任何设置：

- 启动约 25 秒后以及之后每 6 小时检查一次本仓库的 `releases/latest`；
- 读取 Release 里的 `latest.json`（版本号、安装包地址、SHA-256、大小、更新说明），校验通过后一键下载安装并自动重启；
- 因此**本仓库需要保持公开**，客户端才能匿名读取 Release 信息。

发布新版本：修改版本号 → PyInstaller 打包 → `packaging/release.py` 生成 `ModernWomenTransfer-<版本>-win64.zip` 与 `latest.json` → 在本仓库新建 Release（tag 填 `v<版本>`）并把两个文件作为 Assets 上传。

## 数据与隐私

- 传输是两台电脑之间的直接 HTTP 连接，不经过云端或第三方服务器；PDF 转曲在本机完成，文件不上传；
- 密码只保存加盐哈希（PBKDF2-SHA256），账户与记录全部保存在本机。
