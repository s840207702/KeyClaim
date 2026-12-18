<div align="center">

<img src="public/keyclaim-icon.png" width="112" alt="KeyClaim · 键来的图标">

# KeyClaim · 键来

**一把 MX Keys，跟着你正在用的电脑走。**

三台电脑各用各的鼠标，动了哪台的鼠标，键盘就自动切到哪台。<br>
只在你家的局域网里打招呼，不转发鼠标、按键和剪贴板。

<sub>Windows · macOS（M 系列芯片）　·　MIT 开源　·　不是罗技官方产品</sub>

[下载](https://github.com/s840207702/KeyClaim/releases/latest) · [第一次配对](#第一次配对) · [怎么做到的](#怎么做到的) · [遇到问题](#遇到问题) · [参与开发](CONTRIBUTING.md)

<br>

<img src="docs/assets/keyclaim-home-rounded.png" width="404" alt="键来的主界面：三个通道和自动跟随开关">

</div>

## 为什么做它

一张桌子三台电脑：Mac mini、Windows、MacBook Pro，键盘只想用一把。MX Keys 自带的 Easy-Switch 每次都得伸手按，键来把这一下省掉：

- **动哪台就切到哪台**：本机鼠标或触控板一动，键盘自动归位。
- **只传“该切了”**：不转发鼠标指针、按键内容和剪贴板，也不记录按键。
- **没有账号和云**：配置和配对码只存在你的电脑上，没有遥测，也没有公网中转。

## 下载

到[发布页](https://github.com/s840207702/KeyClaim/releases/latest)按电脑选一个，不需要装 Node.js 或 Rust：

| 你的电脑 | 下载哪个 | 怎么装 |
| :--- | :--- | :--- |
| Windows 10 / 11，64 位 | 名字带 `x64-setup.exe` 的 | 先退出旧版，再运行安装向导；需要 WebView2 Runtime |
| Mac，M 系列芯片 | 名字带 `aarch64.dmg` 的 | 打开 DMG，把 KeyClaim.app 拖进“应用程序” |

现在支持三台电脑联动。Mac 只有 M 系列芯片的安装包，最低能用到哪个系统版本还没逐一验证。

<details>
<summary><b>第一次打开，被系统拦住了</b></summary>
<br>

Windows 安装包没有签名，Mac 安装包没有经过苹果公证，系统可能会提示或阻止打开。请先核对发布页里的 `SHA256SUMS.txt`，并把许可证附件一起留着；不要为此关掉 SmartScreen、Gatekeeper 这些系统保护。

</details>

## 适合哪些设备

| | 实际用过的 |
| :--- | :--- |
| 键盘 | MX Keys，用支持切换主机的罗技接收器分别连三台电脑 |
| 电脑 | Windows x64、M 系列芯片的 Mac |
| 鼠标 | Windows 上 MX Master 3，Mac 上 MX Master 3S 或自带触控板 |
| 通道 | Mac mini 是 1，Windows 是 2，MacBook Pro 是 3 |
| 网络 | 同一个可信的局域网，三台都开着、能在后台运行 |

鼠标只用来判断你在用哪台，不需要 MX 系列的切换功能；别的鼠标也许能用，没有逐一试过。MX Keys S、Bolt 键盘、纯蓝牙连接、Intel Mac 和 Linux 还没有实机验证。

## 第一次配对

1. 先用键盘上的 Easy-Switch，把三台电脑分别配到通道 1、2、3，确认手动切换没问题。
2. 三台都装好键来并打开，点右上角的齿轮进入设置。
3. Mac mini 选通道 1，Windows 选 2，MacBook Pro 选 3；三台填**完全一样**的配对码，建议用 32 个以上的随机字符。
4. 按系统提示，给两台 Mac 开“输入监控”和“本地网络”权限，并确认三台之间能在局域网里互相访问。
5. 打开“自动跟随”，依次动一动每台的鼠标或触控板，看键盘有没有真的切过去。

配对码只用来校验局域网里的消息，**代替不了键盘和接收器之间的硬件配对**。已经支持的设备一般只要设置，不用改代码。

<details>
<summary><b>设置页的小细节</b></summary>
<br>

- `Ctrl+,` / `⌘,` 打开设置，`Esc` 返回，“取消”不保存。
- 每台电脑只设自己的通道，其他电脑靠同一个配对码在局域网里自动找到。
- Windows 关掉窗口后留在托盘；Mac 默认留在菜单栏，不占 Dock。要彻底退出，在设置页点“退出键来”。三台都能开开机自启。

</details>

## 怎么做到的

```text
你动了这台的鼠标 → 在局域网里喊一声 → 正拿着键盘的那台把键盘切过来 → 这台确认键盘到了
```

- 主要走 TCP，UDP 广播帮忙找到其他电脑，端口都是 `45823`。Windows 会在本地 `/24` 网段里找另外两台，并一直保持连接。
- 只有当前拿着键盘的那台会去切，第三台不会跟着重复响应。
- 消息用配对码签名，带时效、防重复，但**通信没有加密**，请只在可信的局域网里用。
- Mac 用系统自带的输入监听，Windows 用 Raw Input，都不记录按键内容。
- 拿着键盘的那台深度休眠时，还是得按 Easy-Switch 手动切。

更多细节见[技术架构](docs/ARCHITECTURE.md)、[设计规格](docs/design/SPEC.md)和[安全说明](SECURITY.md)。

<details>
<summary><b>最近几版改了什么</b></summary>
<br>

- **0.3.0**：记住三台电脑的状态，适配通道 1，Windows 同时连两台远端；只让当前拿着键盘的那台执行切换，第三台不会重复响应。
- **0.2.9**：修好 Mac 在后台探测键盘时临时对象越积越多的问题，长时间运行内存不再一直涨；两端的通信和切换方式不变。
- **0.2.8**：修好召回超时判断过早、重试被去重记录挡住、Mac 读接收器被无关消息干扰这三个问题；成功与否仍以目标接收器确认键盘上线为准。当时在两台电脑上验证了安装启动、单进程、端口、握手和双向切换，7 次切换全部到位，没再出现召回超时；长期稳定性和全部兼容性还没验收完。

</details>

## 遇到问题

先确认这几样：手动切换正常、三台的配对码一样、通道和电脑对得上、键盘是醒着的，接收器、网络和权限都可用。想停下来，关掉“自动跟随”就行。

Windows 上可以在源码目录跑一个只读的诊断：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\diagnose-windows.ps1
```

它检查进程、UDP、防火墙、网卡和设备，不改任何设置，也不输出配对码明文；它不查 TCP。公开贴出结果前，请删掉配对码指纹、主机名、IP、设备标识这些个人信息。

`scripts/repair-windows-network.ps1` 会请求管理员权限，为本地子网建一条 UDP 入站规则并重启应用。它不处理 TCP 和出站规则，确认需要时再用，别把整个防火墙关掉。

一般的问题请提 [Issue](https://github.com/s840207702/KeyClaim/issues)，安全问题按 [SECURITY.md](SECURITY.md) 私下报告。

## 开发和许可证

构建要装什么、目录怎么分、怎么检查、怎么在本地打包，都写在[开发与贡献说明](CONTRIBUTING.md)里。GitHub Actions 是关着的，提交代码不会自动构建。

<details>
<summary><b>Mac 上的内存检查</b></summary>
<br>

接收器和键盘在线、已经允许输入监控时，可以运行 `npm run test:memory`。它预热后读 500 次键盘状态，限制堆内存的增长，不会切换通道。缺权限或缺硬件时以退出码 77 表示“没跑”，不算通过。

</details>

自己写的代码用 [MIT 许可证](LICENSE)：可以改、可以分发、可以商用，保留版权和许可声明即可，不提供担保。HID++ 协议和部分 Mac 接收器逻辑参考了 [mxswitch](https://github.com/marcocosta97/mxswitch)，第三方声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，开源前做过的检查见[开源准备记录](docs/OPEN_SOURCE_READINESS.md)。
