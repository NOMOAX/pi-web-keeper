> [!WARNING]
> **Pi Web Keeper 仅支持 Windows。**

![Pi Web Keeper 主窗口：服务控制、更新和运行日志](docs/launcher-window.png)

# Pi Web Keeper

Pi Web Keeper 是 [Pi Web](https://github.com/agegr/pi-web) 的 Windows 托盘启动器。双击 `PiWebKeeper.exe`，它会在后台启动本地服务，等端口就绪后打开已安装的 Pi Web 应用。整个过程不需要让终端窗口一直开着。

关闭 Pi Web 应用或启动器窗口，服务都会继续运行。要结束服务并关闭启动器，请右键单击托盘图标，选择**退出**。

[下载 Windows x64 最新版](https://github.com/NOMOAX/pi-web-keeper/releases/latest)

## 首次使用

### 1. 安装 Pi Web

准备好 Node.js 22.19.0 或更高版本及 npm。在 PowerShell 中全局安装 Pi Web，确保启动器能直接调用 `pi-web`。如果已经安装，可以跳过这一步。

```powershell
npm install -g @agegr/pi-web@latest
```

### 2. 选择如何打开 Pi Web

下载并解压发布页中的 ZIP 包。打开 `PiWebKeeper.exe` 旁的 `settings.json`，按下面两种方式之一设置 `AppUserModelId`。**压缩包里的应用 ID 只是示例。**

#### 使用独立窗口

先在 PowerShell 中临时启动服务：

```powershell
pi-web --no-open
```

1. 保持终端运行，用 Microsoft Edge 打开 <http://127.0.0.1:30141>。如果终端显示的地址不同，以终端为准。
2. 点击地址栏右侧的安装图标，将 Pi Web 安装为应用（PWA）。如果已经从同一地址安装过，直接使用现有应用即可。
3. 关闭刚打开的应用窗口，回到终端按 `Ctrl+C` 停止临时服务，然后查询应用 ID：

   ```powershell
   Get-StartApps | Where-Object Name -like '*Pi Web*' | Format-List Name, AppID
   ```

4. 找到 **Pi Web** 对应的 `AppID`，将完整值填入 `settings.json` 的 `AppUserModelId`，保留末尾的 `!App`。如果安装时改过应用名称，请按实际名称查询。

#### 使用普通浏览器标签页

无需安装 PWA。将 `settings.json` 中的 `AppUserModelId` 设为空字符串，保留其他字段：

```text
"AppUserModelId": "",
```

示例启动命令带有 `--no-open`，因此服务就绪后需要自行访问 <http://127.0.0.1:30141>。启动器不会关闭浏览器标签页。

### 3. 启动

> [!WARNING]
> 请为 Pi Web 预留专用端口（默认 `30141`）。启动器每次启动服务前都会先执行停止操作。如果端口迟迟不释放，它会尝试强制终止占用该端口的进程及其子进程，**即使这些进程并非由启动器启动**。

保存配置，双击 `PiWebKeeper.exe`。启动期间，主窗口显示服务输出；启动成功后，主窗口自动收进托盘。若启动失败，窗口会保留在屏幕上，方便查看日志。

## 日常使用

左键单击托盘图标可显示或隐藏主窗口，右键单击可直接操作服务。最小化或关闭主窗口只会将它收进托盘。再次运行同一目录下的 `PiWebKeeper.exe` 会显示已有窗口，不会重复启动服务。

| 操作 | 效果 |
| --- | --- |
| **停止** | 关闭与应用 ID 匹配的 Pi Web 窗口，停止服务，保留启动器。 |
| **启动** | 启动服务，端口就绪后按配置打开应用窗口。 |
| **更新** | 更新 Pi Web 和已安装的 Pi CLI，完成后需手动启动服务。 |
| **重启程序** | 停止服务并重新启动 Pi Web Keeper。新实例会重新读取配置并自动启动服务。 |
| **退出** | 停止服务并退出 Pi Web Keeper。 |

如果只想查看启动器或执行更新，可以在 Windows 跳转列表中选择**任务 → 以普通方式启动**，也可以从安装目录运行：

```powershell
.\PiWebKeeper.exe --no-autostart
```

### 更新 Pi 和 Pi Web

Pi Web 已内置 Pi SDK，无需单独安装 [Pi CLI](https://github.com/earendil-works/pi)。先点**停止**，等端口释放后再点**更新**。

- 找不到 `pi` 命令时，启动器会在日志中说明已跳过 Pi 更新，直接执行 `pi-web update`。
- 找到 `pi` 命令时，先执行 `pi update --all`，成功后再执行 `pi-web update`。

更新期间不能通过启动器退出或重启。

**更新**不包含 Pi Web Keeper 本身。升级启动器时，请先从托盘菜单退出，再用新版压缩包中的文件替换旧版，保留自己的 `settings.json`。

## 配置参考

启动器只在程序启动时读取与 `PiWebKeeper.exe` 同目录的 [settings.json](settings.json)。修改后选择**重启程序**使其生效。下面是只管理服务、不打开应用窗口的最小配置：

```json
{
  "Port": 30141,
  "StartCommand": "pi-web --no-open"
}
```

| 字段 | 默认值 | 用途 |
| --- | --- | --- |
| `StartCommand` | 必填 | 由 `cmd.exe /c` 执行的服务启动命令，工作目录默认为当前用户的主目录。 |
| `Port` | 必填 | 检查本机 TCP 监听状态和清理占用进程所用的端口，范围为 1–65535。 |
| `Host` | `127.0.0.1` | 用于超时提示。启动器按本机端口号判断就绪，不按地址筛选。 |
| `AppUserModelId` | `""` | 已安装的 Pi Web 应用 ID。为空时不打开或关闭应用窗口。 |
| `WaitSeconds` | `10` | 等待端口开始监听的最长秒数。若进程提前退出，立即报告退出码。 |
| `ReadyDelaySeconds` | `0` | 端口开始监听后，再等多少秒才打开应用。适用于端口已开放、页面却还没准备好的情况。 |

**只改 `Port` 不会改变 Pi Web 的监听端口。** 例如，要改用 `30142`，还需要给启动命令传入相同的端口：

```json
{
  "Port": 30142,
  "StartCommand": "pi-web --no-open --port 30142"
}
```

如果使用独立窗口，请确认安装的应用也指向新地址，并填写对应的 `AppUserModelId`。要同时管理多个服务，请为每个服务准备独立的安装目录和端口。

## 从源码构建

在 Windows 上安装 Rust 的 `x86_64-pc-windows-msvc` 工具链、MSVC 构建工具和 Windows SDK。在仓库根目录运行：

```powershell
cargo build --release --locked
```

生成的 `target\release\PiWebKeeper.exe` 已静态链接 CRT 并内嵌字体。首次运行前，将配置文件放到 `target\release\`，并按上文检查端口和应用 ID。

## 感谢

感谢以下开源项目的开发者和贡献者：

- [Pi Web](https://github.com/agegr/pi-web)
- [Pi](https://github.com/earendil-works/pi)

## 许可证

项目代码采用 [MIT 许可证](LICENSE)。可执行文件内嵌的 Noto Sans SC 字体采用 SIL Open Font License 1.1。重新分发时，请一并附上[第三方声明](THIRD-PARTY-NOTICES.md)和[字体许可证](assets/fonts/LICENSE.txt)。
