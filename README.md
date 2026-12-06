# PCL PE 修改版

第三方基于 Plain Craft Launcher 2（PCL2）开源代码的修改版，版本号沿用 2.99.1.0。

- 源码仓库：https://github.com/lin19890606/PCL-PE
- 程序文件名：`PCL-PE.exe`（运行后标题栏显示「PCL PE 修改版」）

## 免费与开源承诺

一、本修改版**永久免费**。不收取任何费用，不设付费墙，不做捐赠解锁，不售卖激活码、验证码或任何形式的授权。

二、本修改版**永久开源**。完整源代码随发布一并提供，任何人都有权获取、阅读、编译、修改与再分发。

三、上述两条不因版本更新、作者变更或项目停止维护而失效。

四、本修改版是**第三方基于 PCL 的独立二次创作**，与原作者龙腾猫跃及 PCL 官方无关；名称中的 PE 仅为本修改版的自定后缀。

## 改了什么

恢复了下载功能与联机功能，其余功能与上游开源版保持一致。

## 怎么用

解压后双击 `PCL-PE.exe` 即可。首次使用联机会自动下载约 32 MB 的联机模块。

## 怎么编译

需要 .NET Framework 4.8 目标包、.NET SDK 9、VS 2022 Build Tools（含 ManagedDesktop 工作负载）。

```powershell
dotnet build .\MeloongCore\Shared\MeloongCore.csproj -c Release
dotnet build .\MeloongCore\Wpf\MeloongCore.Wpf.csproj -c Release
dotnet build .\PCLCS\PCLCS.csproj -c Release

$msb = 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\amd64\MSBuild.exe'
$env:DOTNET_ROOT='C:\Program Files\dotnet'
$env:MSBuildSDKsPath='C:\Program Files\dotnet\sdk\9.0.321\Sdks'
& $msb '.\Plain Craft Launcher 2\Plain Craft Launcher 2.vbproj' /t:Build /p:Configuration=Release
```

产物位于 `Plain Craft Launcher 2\bin\Plain Craft Launcher 2.exe`。

## 需要知道的风险

- 联机依赖第三方社区公共节点，稳定性、速度与隐私均无保障。
- 联机使用免管理员权限模式，与官方带 TUN 的方案不完全等价。
- 房主需自行启动 Minecraft 服务端并监听对应端口。
- 上游开源版本身不含正版登录、CurseForge API、主题切换、百宝箱等功能，本修改版同样不含。
- 出问题请勿联系原作者。

## 许可

本修改版遵循仓库根目录 `LICENCE` 文件（《PCL 分发有限许可》及《PCL 存储库合理使用指南》）的全部要求：标明第三方二次创作身份、公开源代码、在关于页面保留原作者署名。

原项目：Plain Craft Launcher 2，作者龙腾猫跃（Meloong-Git）。