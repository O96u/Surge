# Surge

个人 Surge 模块与规则仓库。

## 模块

### Telegram 跳转 Nagram

将经过网络的 t.me 链接重写为 `nagram://` 深链，强制交给 Nagram 打开

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Ftelegram-to-nagram.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/telegram-to-nagram.sgmodule

### 菜鸟裹裹去开屏广告

拦截菜鸟自营广告接口与穿山甲、优量汇、tanx 等广告联盟域名

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fcainiao-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/cainiao-adblock.sgmodule

### 美图秀秀去开屏广告

拦截美图自营开屏接口与穿山甲、优量汇、Vungle、Moloco 等广告联盟域名

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fmeitu-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/meitu-adblock.sgmodule

模块会归入 **O96u** 分组。

## 说明

- 本仓库为公开仓库，只存放规则与模块，不包含任何节点凭证或密钥。
- 去广告模块的通用广告联盟域名规则均用 USER-AGENT 限定，只对目标 App 生效，不误杀其他 App。
- 开屏广告素材有本地缓存，启用模块后需清除 App 缓存；顽固时卸载重装 App。
- 模块更新后 Surge 会按更新间隔自动拉取，也可在模块页手动更新。

### 有道翻译官去开屏广告

拦截有道自营广告系统 gorgon 的开屏与横幅推广接口

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fyoudao-translate-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/youdao-translate-adblock.sgmodule

### 有看头去开屏广告

拦截有看头（Yoosee）自营广告域名与穿山甲、Google AdMob 开屏通道

一键导入（复制到浏览器打开）：

```
surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FO96u%2FSurge%2Fmain%2Fmodules%2Fyoosee-adblock.sgmodule
```

模块直链：https://raw.githubusercontent.com/O96u/Surge/main/modules/yoosee-adblock.sgmodule
