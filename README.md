# Surge

个人 Surge 模块与规则仓库。所有模块归入 **O96u** 分组。

## 模块

### Telegram 跳转 Nagram

将经过网络的 t.me 链接重写为 `nagram://` 深链，强制交给 Nagram 打开。

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Ftelegram-to-nagram.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/telegram-to-nagram.sgmodule

### 菜鸟裹裹去开屏广告

拦截菜鸟自营广告接口与穿山甲、优量汇、tanx 等广告联盟域名，联盟规则用 USER-AGENT 限定只对菜鸟生效。

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fcainiao-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/cainiao-adblock.sgmodule

### 美图秀秀去开屏广告

拦截美图自营开屏接口与穿山甲、优量汇、Vungle、Moloco 等广告联盟域名，联盟规则用 USER-AGENT 限定只对美图秀秀生效。

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fmeitu-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/meitu-adblock.sgmodule

### 有道翻译官去开屏广告

拦截有道自营广告系统 gorgon 的开屏下发、缓存校验与横幅推广接口。

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fyoudao-translate-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/youdao-translate-adblock.sgmodule

### 有看头去开屏广告

拦截有看头（Yoosee）自营广告域名与 Google AdMob、Vungle 等联盟通道，不影响摄像头云服务与 P2P 连接。联盟域名为纯广告域名，未做 UA 限定，全局拦截只影响广告与激励视频。

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fyoosee-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/yoosee-adblock.sgmodule

## 说明

- 本仓库为公开仓库，只存放规则与模块，不包含任何节点凭证或密钥。
- 每个模块带 `#!version=` 版本号，修改时递增；Surge 更新后可在模块页核对版本号确认已拉到新版。
- 开屏广告素材有本地缓存：先启用模块并确认生效，再清除 App 缓存，顽固时卸载重装 App。顺序反了素材会先下进缓存。
- 模块更新后 Surge 会按更新间隔自动拉取，也可在模块页手动更新。
