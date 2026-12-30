<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img src="assets/banner-light.png" alt="o!ca" width="420">
  </picture>
</p>

<p align="center">
  <a href="README.md">日本語</a> · <a href="README.en-US.md">English</a> · <b>简体中文</b>
</p>

<p align="center">
  <b>将 osu!Collector 的收藏集，一键批量导入 osu!。</b><br>
  一款 Windows 非官方工具，可一次性获取缺失的谱面并完成收藏集的导入。
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/syuuga101/oca?style=flat-square&color=2dd4bf">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows11&logoColor=white">
  <img alt="Unofficial" src="https://img.shields.io/badge/osu!-非官方-ff66ab?style=flat-square">
</p>

> [!WARNING]
> 本工具仍处于开发初期，部分功能尚未在真实环境中验证。使用前请务必阅读下方的「未验证事项」。

## 功能

- **直接读取你自己保存的 collection.db** — 使用从 osu!Collector 导出的文件即可，无需登录或 API 连接。
- **只获取缺失的谱面** — 已拥有的谱面不会重复计算，下载前会先预览流量，再一次性批量下载。
- **同时支持 stable 与 lazer** — stable 直接写入 collection.db，lazer 则生成供安装向导使用的导入文件夹。
- **根据相近排名的玩家生成收藏集** — 收集自己前后名次玩家的最佳成绩谱面。
- **收藏集修复** — 查找并补全收藏集中存在、但本地缺失的谱面。
- **输入文件只读** — 不会对 collection.db 进行任何写入或修改。

## 下载

[**前往 Releases →**](../../releases)

| 类型 | 文件 | 说明 |
| --- | --- | --- |
| 安装版 | `o-ca-setup-<version>.exe` | 自动创建开始菜单/桌面快捷方式，可选择当前用户或所有用户安装 |
| 便携版 | `o-ca-portable-v<version>.zip` | 解压后直接运行 `o-ca.exe`，设置与缓存保存在同目录下的 `data` 文件夹中 |

> [!NOTE]
> 两者均未进行数字签名，首次运行时可能出现 Windows SmartScreen 警告。点击「更多信息」→「仍要运行」即可启动。

卸载后不会删除 `文档\o!ca` 及缓存。图片与谱面文件不会保留在磁盘上，仅保留计算结果缓存（可在齿轮菜单的「缓存」中清除）。

## 使用方法

通用流程：启动程序 →「打开数据库」选择 collection.db（也支持拖放）→ 选择要导入的收藏集与客户端 → 在预览界面确认数量与流量 →「一键安装」。

<details>
<summary><b>stable</b></summary>

1. 请先**退出** osu!（运行期间不会写入 collection.db）。
2. 在设置界面确认 osu! 所在文件夹与 Songs 文件夹。
3. 执行后，程序会将已验证的 .osz 放入 Songs，并仅向 collection.db 追加缺失的条目（保留原有顺序、名称与内容；写入前会创建 `collection.db.bak-日期时间` 备份）。
4. 下次启动 osu! 时谱面即被导入。如需撤销，可在结果界面使用「从备份恢复」。

</details>

<details>
<summary><b>lazer</b></summary>

不会直接写入 lazer 的内部数据。执行后会在 `文档\o!ca\import` 准备好所需素材（结构与 stable 相同：`Songs\<谱面集>\...` 下已解压好 .osz，空的 `Skins` 与 `Data\r`、`collection.db`，以及空的 `osu!.name.cfg`）。

1. 在 lazer 中依次打开 设置 → 安装向导 →「从旧版 osu! 导入」。
2. 将导入来源指定为 `文档\o!ca\import`（可使用结果界面的「复制路径」）。
3. 勾选「Beatmaps」与「Collections」进行导入（无需 Scores / Skins）。谱面与收藏集会同时导入。
4. 若存在未能解压的谱面集，会生成 `osz` 文件夹，将其中的 .osz 拖拽到 lazer 窗口中即可。

持有判定与修复功能中读取 lazer 收藏集时，会通过随附的 `o-ca-realm.exe` 以**只读**方式读取 lazer 的 `client.realm`（不会写入）。若无法读取（文件被占用、缺少 `o-ca-realm.exe`、格式过新等），会自动切换为对 `files` 文件夹的只读扫描（此时修复功能将无法读取 lazer 的收藏集）。

</details>

<details>
<summary><b>根据相近排名生成</b></summary>

收集自己前后名次玩家的最佳成绩谱面，生成收藏集（需要在浏览器中进行一次 osu! 登录/授权）。由于 osu! API 的全球榜与国家榜均只能获取前 1 万名，若你的全球排名低于第 1 万名，会自动改为在所在国家的排行榜中查找前后名次（可在「排名」中选择自动 / 全球 / 国家）。

</details>

<details>
<summary><b>修复</b></summary>

「修复收藏集」会查找当前收藏集中存在、但本地缺失的谱面并补全，不会更改收藏集的名称、顺序或内容。

</details>

## 数据来源与致谢

| 用途 | 来源 |
| --- | --- |
| MD5 → 谱面集 ID 查询 | Hinamizawa 镜像、Mino（catboy.best）、Datenshi（osu.datenshi.pw） |
| 谱面（.osz）下载 | Hinamizawa 镜像、Mino。仅当用户提供个人 API 密钥时使用 BeatConnect（密钥保存在系统凭据存储中） |

当某个来源不可用时，会自动切换到下一个来源。对 429/503 响应会遵循 `Retry-After`。

osu! 是 ppy Pty Ltd 的商标。本应用为非官方工具，与 ppy、各镜像站点及 osu!Collector 均无关联。谱面版权归各自的制作者与权利人所有。

## 注意事项（使用 osu!Collector 导出的数据库时）

请仅打开你本人从 osu!Collector 导出的文件，不要使用他人的文件，或条款不允许再分发的文件。非 collection.db 格式的文件（如 .osdb）无法读取，修改扩展名也无法代替转换。

<details>
<summary>未验证事项（点击展开）</summary>

以下项目尚未在真实环境中确认。

1. **新建 collection.db 时的 version 值**（当前为 `20250107`）。若已存在数据库，则会保留其原值。
2. **各镜像站点的响应格式**：Hinamizawa / Mino / Datenshi 的 MD5 查询 URL 与 JSON 结构，以及 BeatConnect 的 URL 与认证请求头。解析逻辑已尽量做了容错处理，但尚未针对真实响应进行验证。
3. **lazer 的持有判定**（对 `files` 文件夹的只读扫描）尚未在真实环境中验证。读取 lazer 的 Realm 数据库（`o-ca-realm.exe`）同样尚未在真实环境中验证。
4. **lazer 安装向导导入所需的最小文件结构**：仅有 collection.db 与空的 `osu!.name.cfg`，在未安装 stable 的电脑上是否也能被正确识别。
5. **stable 的 .osz 导入**：放入 Songs 的 .osz 在下次启动时被导入的实际行为尚未在真实环境中验证。
6. **windows-sys 相关 API 调用**（如设置 AppUserModelID）尚未在真实 Windows 环境中编译与验证。
7. 安装版中**对旧版本（如 `Program Files\osu!ca` 等）的自动删除**是否已包含在当前安装程序配置中，尚未确认。
8. **便携版 zip 与安装版各自在真实环境中的运行验证**（实际安装/解压并运行）尚未完成。
9. 整体 GUI 的外观与操作、以及依赖系统字体的日文显示，尚未在真实环境中确认。

</details>

## 今后计划

- [ ] 提升喜好判定的精度（借助共享数据库优化推荐）
- [ ] 提供「相似谱面」候选，包含尚未拥有的谱面
- [ ] 谱面标签投票与统计展示
- [ ] 跨设备同步设置与喜好判定数据
- [ ] 完善浅色主题
- [ ] 付费方案（包含上述部分功能的扩展功能）

## 许可声明

- 随附图标字体 `MSym.ttf`（Material Symbols 的子集，相当于 Apache License 2.0）。
- 使用 [Realm .NET](https://github.com/realm/realm-dotnet)（Apache License 2.0）读取 lazer 的 `client.realm`，随附于 `o-ca-realm.exe` 中。
- 使用 [rosu-pp](https://github.com/MaxOhn/rosu-pp)（MIT）计算 pp 与星级。

## 问题反馈

请附上应用内设置界面可导出的日志（`o-ca.log`），并在本仓库的 [Issues](../../issues) 中反馈。

---

<p align="center">
  <a href="../../releases">Releases</a> · <a href="../../issues">Issues</a>
</p>
