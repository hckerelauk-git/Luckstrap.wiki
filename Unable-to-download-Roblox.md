# 下载 Roblox 失败

启动时下载客户端失败，一般是网络问题。按顺序排查。

## 1. 先跑一次网络诊断

设置 → 工具 → 网络，点开始。

它会逐个测启动链路上用到的域名：客户端下载、版本信息、头像、Roblox 主站。哪一项红的就是哪一段不通。

## 2. 看具体报错

日志在 `%LOCALAPPDATA%\Luckstrap\Logs`，按时间找最新那份，搜 `ERROR`。

常见的几种：

| 现象 | 原因 |
|---|---|
| 一直卡在「正在下载」 | 下载域名被拦，或者代理没走对 |
| `The operation has timed out` | 网络本身慢，或者 DNS 解析到境外节点 |
| `403` / `404` | 版本信息拿到了，但包地址取不到，通常是代理规则问题 |
| `The SSL connection could not be established` | 中间有东西在解 TLS，常见于杀毒软件和公司网络 |

## 3. 代理和 hosts

如果开着代理，把 `*.roblox.com`、`*.rbxcdn.com` 走直连，或者反过来全走代理，不要一半一半。

hosts 文件里如果有 `roblox.com` 相关的条目，先注释掉再试。

## 4. 清掉下载缓存

关掉 Luckstrap，删掉：

```
%LOCALAPPDATA%\Luckstrap\Downloads
```

再启动一次，会重新下。

## 5. 强制重装

设置 → 行为 → 强制重新安装 Roblox，勾上之后启动一次。这个会跳过本地已有的版本，重新走一遍完整安装。

装完记得把这个开关关掉，不然每次启动都重装。

## 都不行

到 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) 提，附上日志文件和网络诊断的结果截图。
