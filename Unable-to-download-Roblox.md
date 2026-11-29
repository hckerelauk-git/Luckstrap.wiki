# Roblox download failures

When the client download fails at launch it is usually network related. Check these in order.

## 1. Run the network test first

Settings → Tools → Network, press start.

It tests each domain used along the launch path: client download, version info, avatars, the Roblox site. Red marks the failing segment.

## 2. Read the actual error

Logs are in `%LOCALAPPDATA%\Luckstrap\Logs`. Open the newest one and search for `ERROR`.

Common cases:

| Symptom | Cause |
|---|---|
| Stuck on "downloading" | Download domain blocked, or the proxy rule is wrong |
| `The operation has timed out` | Slow network, or DNS resolving to an overseas node |
| `403` / `404` | Version info arrived but the package URL did not, usually a proxy rule |
| `The SSL connection could not be established` | Something is intercepting TLS, often antivirus or a corporate network |

## 3. Proxy and hosts

If a proxy is running, send `*.roblox.com` and `*.rbxcdn.com` either all direct or all through the proxy, not half and half.

If the hosts file has entries for `roblox.com`, comment them out and try again.

## 4. Clear the download cache

Close Luckstrap and delete:

```
%LOCALAPPDATA%\Luckstrap\Downloads
```

The next launch downloads again.

## 5. Force a reinstall

Settings → Behaviour → Force reinstall Roblox, turn it on and launch once. This skips the existing local version and runs a full install.

Turn the switch back off after the install.

## None of it works

Open an [issue](https://github.com/hckerelauk-git/Luckstrap/issues) with the log file and a screenshot of the network test result.

---

# 下载 Roblox 失败

启动时下载客户端失败，一般是网络问题。按顺序排查。

## 1. 先跑一次网络诊断

设置 → 工具 → 网络，点开始。

它会逐个测启动链路上用到的域名：客户端下载、版本信息、头像、Roblox 主站。标红的一项即为不通的环节。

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

再次启动会重新下载。

## 5. 强制重装

设置 → 行为 → 强制重新安装 Roblox，勾上之后启动一次。该选项跳过本地已有的版本，执行完整安装。

安装完成后关闭该开关。

## 都不行

在 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) 提交，附日志文件和网络诊断截图。
