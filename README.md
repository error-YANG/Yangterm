YangTerm 便携版 0.5.2【YangYuXuan】（Windows x64）

运行
1. 双击随包主程序即可启动，无需安装、无需管理员权限。
2. 需要 Microsoft Edge WebView2 Runtime（Windows 11 与多数 Windows 10 已预装）。
3. 请将本文件夹放在可写位置（U 盘、任意数据盘目录均可）；不要放在
   C:\Program Files 等需要管理员权限才能写入的目录，否则程序可能
   无法在旁边创建 data 目录。

数据目录（全部相对随包主程序所在目录）
- data\note\notes.json   笔记
- data\log\              终端会话日志（默认开启自动记录）
- data\                  其余配置、连接、凭据等持久化文件
以上目录与文件均由程序在首次启动时自动创建，已存在时不会重复创建。
data\bootstrap.json 是便携模式指针（内容仅 {"type":"portable"}，不含路径），
使首次启动直接以本文件夹作为数据目录，不弹出目录选择窗口；删除它可在
下次启动时重新选择数据目录。

可移植性
- 程序、插件与数据都使用相对路径解析，不依赖固定安装目录或本机环境变量。
- 整个 YangTerm-Portable 文件夹可直接复制到其他目录、U 盘或另一台电脑，
  配置与数据会随文件夹一起移动，无需重新配置路径。
- 旧版便携包中的 data\notes.json 会在启动时自动迁移到 data\note\notes.json；
  旧日志目录不搬迁、不删除。

X11 转发
- plugins\vcxsrv 是随包携带的 VcXsrv 绿色副本，请勿删除。
  程序会优先从该目录启动 X server；也可使用系统已安装的 VcXsrv。

界面与配置
- 主菜单中「笔记」已提升为顶级入口，与「连接」「网络」「AI」同级。
- 设置 → 日志保存目录默认填写相对路径 data/log/，相对本程序目录解析；
  移动到其他目录或设备后仍指向随包的 data\log，不含本机绝对路径。
- Telnet/SSH 新建连接的退格键默认为 Backspace（Ctrl+H，值 bs），按退格键
  删除前一个字符，不输出异常字符；其他终端类型保持原有的 ASCII DEL 默认值。
- 新增内置主题 Colorful Network（由 colorful-network.ini 的 00BBGGRR 配色
  转换为 RGB），并设为默认终端主题。原 INI 的 SecureCRT 正则高亮规则不导入，
  关键字高亮继续使用 YangTerm 内置 HIGHLIGHT_RULES，颜色随该主题色板显示。

版本
- 0.5.2【YangYuXuan】（本次主题精简）：
  1. 内置终端主题只保留 MobaXterm Default 与 Colorful Network 两项；
     其余功能保持不变。
- 0.5.2【YangYuXuan】（此前改动，沿用）：
  1. 新建 Telnet/SSH 连接的退格键默认 Backspace（Ctrl+H，值 bs）；
  2. 新建连接的自动日志记录默认开启，全局 sessionLogAutoStart 保持开启；
  3. 启动时强制迁移所有已有 Telnet/SSH 连接：退格键写为 bs、自动日志写为
     开启，并立即持久化到 data\connections.json；迁移幂等，重复启动不会重复
     写入，其他类型连接不受影响；
  4. 新增内置 colorful-network 主题并设为默认终端主题。
  关于页与更新弹窗的当前版本显示为 0.5.2【YangYuXuan】，版本未加载时仍显示 "..."。
- 基于工作区当前源码构建（包含 data/note、data/log、笔记顶级菜单与
  日志目录相对路径默认值改动）。
- 应用图标为红色 Y（黑底红 Y），Windows 文件图标与托盘图标均已替换。
