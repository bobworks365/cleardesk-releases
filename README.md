# 屏上无事 ClearDesk · 下载

一键退出或最小化不用的程序、整理下载文件夹、看看是谁在占内存。Mac 和 Windows 都有。

这个仓库只放**安装包和更新说明**。

## 下载

到 [Releases](https://github.com/bobworks365/cleardesk-releases/releases) 下载最新版：

- **Windows**（Windows 10/11）：`ClearDesk.exe`，双击就能用，不用安装，不需要管理员权限。第一次运行时 SmartScreen 拦住的话，点“更多信息 → 仍要运行”。
- **Mac**（macOS 13 及以上）：`ClearDesk-mac-版本号.dmg`，打开后把“屏上无事”拖进“应用程序”文件夹。第一次打开时右键点它 → 打开。

## 自助更新

软件每天会来这里看一次有没有新版本（设置里可以关掉），有的话提醒你，并列出这段时间更新了什么。
你点“立即更新”后，它会下载安装包，**先核对 `SHA256SUMS.txt` 里的校验值**，对得上才替换旧版本，然后自动重新打开。

## 自己核对文件

每个版本都附带 `SHA256SUMS.txt`。

```bash
# Mac
shasum -a 256 ClearDesk-mac-0.9.9.dmg
```

```bat
:: Windows
certutil -hashfile ClearDesk.exe SHA256
```

结果和 `SHA256SUMS.txt` 里的一样，就说明文件没有被改过。
