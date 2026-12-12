<img src="docs/icon.png" width="88" alt="MouseTuner">

# MouseTuner

[English](README.md) · [简体中文](README.zh-CN.md)

一款原生 macOS 菜单栏 App，用来按自己的习惯设置鼠标和触控板。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/scroll-dark.webp">
  <img alt="滚动面板，可以看到 Scroll Curve、参数滑块与实时预览" src="docs/shots/scroll-light.webp">
</picture>

滚动面板：Scroll Curve、它的五个参数，以及拖动时实时跟着变的预览。

## 它做什么

- **平滑滚动。** 把滚轮的离散跳动换成像素级的惯性滚动。触控板与妙控鼠标原样通过，不受影响。
- **滚动方向反转。** 单独翻转滚轮方向，不受系统「自然滚动」牵连，鼠标和触控板不必再保持一致。
- **滚动曲线编辑器。** 调步长、加速、加速窗口、时长与衰减，拖动的同时就能感觉到变化。
- **按键映射。** 触发可以是单击、双击、长按、四方向拖拽、两键同按、按住某键再滚动，或者自己画的鼠标手势。动作可以是发送快捷键、执行系统动作、打开应用或网址，也可以运行脚本。
- **鼠标手势。** 按住一颗键画一个形状，松开就执行对应的动作。画一遍就录好了；起点和方向算数，大小和位置不算。一颗键可以录好几个手势。在 [mousetuner.com](https://mousetuner.com) 首页可以先画着试试。
- **修饰键按住。** 按住鼠标键就等于按住 Fn 这类修饰键，松开即松开。按住说话的语音输入，硬件这一半就是它。
- **按住拖动画布。** 按住某键期间把指针位移换算成滚动，像地图或画布里的抓手工具。
- **按应用覆盖。** 滚动曲线与按键映射可以随前台应用变化。
- **忽略触控板触碰。** 打字时搭在触控板上的手掌不再算数。两种方式任选其一：接了鼠标就停用内建触控板；或者沿四边划出边带，落在带里的触碰当成手掌，之后滑到哪里都一样。
- **输入法自动切换。** 按应用切换，或者按浏览器当前标签页的域名切换。
- **罗技鼠标设置。** 在已识别的罗技鼠标上调 DPI 与 SmartShift，查看电量与按键数。

平滑滚动与按键映射对任何鼠标都生效。DPI 与 SmartShift 设置只在 MouseTuner 已识别的罗技机型上提供。

## 界面

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/buttons-dark.webp">
  <img alt="按键映射面板，可以看到触发与它们对应的动作" src="docs/shots/buttons-light.webp">
</picture>

按键映射：一个按键挂一串触发，每个触发只指向一个动作。两者都可以按应用覆盖。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/trackpad-dark.webp">
  <img alt="触控板面板，可以看到沿触控板四边的忽略区与每条边的滑块" src="docs/shots/trackpad-light.webp">
</picture>

触控板：接了鼠标就忽略全部触碰，或者只忽略四边的边带，每条边的宽度单独调。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/device-dark.webp">
  <img alt="设备面板，可以看到已识别鼠标的 DPI、SmartShift、电量与按键数" src="docs/shots/device-light.webp">
</picture>

设备：在已识别的罗技鼠标上调 DPI 与 SmartShift，查看电量与按键数。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/shots/inputsource-dark.webp">
  <img alt="输入法面板，可以看到按应用与按域名的规则" src="docs/shots/inputsource-light.webp">
</picture>

输入法：按应用切换，或者按浏览器当前标签页的域名切换。

截图取自英文界面，应用本身有八种语言。

## 系统要求

macOS 15 及以上。通用二进制，Apple 芯片与 Intel 都支持。

## 安装

下载 [MouseTuner.dmg](https://github.com/mousetuner/mousetuner/releases/latest/download/MouseTuner.dmg)——Developer ID 签名并经过公证，不到 5 MB——或者用 Homebrew：

```
brew install --cask mousetuner/tap/mousetuner
```

首次启动会要辅助功能权限。平滑滚动、按键映射与触控板边缘都靠它在全系统范围接收滚动与按键事件。**不需要**输入监控权限。

## 价格

$9.9 买断，国内 ¥68。不是订阅。

一把 key 可以激活 3 台机器，终身免费更新。买之前有 30 天全功能试用，不需要账号，也不需要填付款方式。14 天无理由退款。

## 隐私

无账号，不做统计，不含崩溃上报组件。

MouseTuner 只在登记试用、激活与校验授权、检查更新时联网。授权相关的请求里只有 license key 的哈希与机器指纹哈希，没有任何关于你怎么用这个应用的信息。收集哪些个人数据、用途与保存期限见 [mousetuner.com/privacy](https://mousetuner.com/privacy)。

## 链接

- 官网：[mousetuner.com](https://mousetuner.com)
- 文档——每一种 Trigger 与 Action、各个设置面板、术语表：[mousetuner.com/docs](https://mousetuner.com/docs)
- 更新日志：[mousetuner.com/changelog](https://mousetuner.com/changelog)
- 报 bug：[Issues](https://github.com/mousetuner/mousetuner/issues)

应用界面有八种语言：英语、简体中文、繁体中文、日语、韩语、德语、法语、西班牙语。

Logitech、MX Master 等产品名称是其各自所有者的商标。MouseTuner 是独立开发的软件，与罗技没有关联，也未获其认可。
