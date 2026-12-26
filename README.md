<p align="center"><img src="./public/asteria.png" width="68" alt=""></p>

<h1 align="center">Asteria</h1>

<p align="center">
  <strong>网易云音乐的 Windows 桌面伴侣</strong><br>
  在屏幕顶端切歌、调音量，不用切回播放器也能跟着逐字歌词唱。
</p>

<p align="center">
  <a href="#下载与运行">下载与运行</a> ·
  <a href="#桌面功能">桌面功能</a> ·
  <a href="#使用教程">使用教程</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#从源码构建">从源码构建</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/images/music-dark.png">
    <img src="./docs/images/music-light.png" width="680" alt="演示模式下的灵动岛：上方是播放控件，下方是同步高亮的桌面歌词">
  </picture>
</p>

<p align="center"><sub>v2.5.0 · Windows 10 / 11 x64 · Tealrine · GPL-3.0-only</sub></p>

## 下载与运行

Asteria 是独立开发的非官方项目，不提供曲库。音乐仍由网易云音乐 Windows 客户端播放，Asteria 负责桌面显示与控制。

1. 在本仓库的 **Releases → v2.5.0 → Assets** 中下载 **`Asteria-2.5.0-Windows-x64.zip`**。`Source code (zip)` 是源码，不能直接运行。
2. 将压缩包**完整解压**到一个文件夹，双击 `Asteria.exe`。请保留同目录下的文件，不要单独移走 EXE。
3. 在网易云音乐里播放一首歌。若灵动岛仍显示等待连接，打开 **Music → 播放连接 → 重启并连接**。这会重启网易云音乐，播放可能短暂中断。
4. 在 **Music → 桌面歌词** 打开 **Display Music Lyrics**（纯中文模式下为「显示音乐歌词」）。歌词默认关闭。

**还没打开播放器？** 点 **Music → 体验演示**，可先试用灵动岛和逐字歌词。演示不播放声音，切回真实歌曲前请先退出演示。

<details>
<summary>系统要求、更新方法与压缩包校验</summary>

- 支持 Windows 10 x64（版本 2004、内部版本 19041 起）和 Windows 11 x64。发行包无需另装 Node.js、.NET、Python 或 FFmpeg。
- 更新前先让下载任务完成，再右键单击托盘图标，选择「退出 Asteria」。将新版解压到新文件夹，避免混用不同版本的文件。
- 在压缩包所在目录打开 PowerShell，运行以下命令，核对 **v2.5.0 Windows x64** 压缩包的 SHA-256：

```powershell
Get-FileHash .\Asteria-2.5.0-Windows-x64.zip -Algorithm SHA256
```

```text
D2206BB3CA398CD98F556B81F060182D42BA5698FDCB044957633BAAF131CC76
```

</details>

## 桌面功能

把鼠标移到屏幕顶端的短横线上，即可展开灵动岛。滚动滚轮，在**音乐、电脑、时间天气**三个面板间切换。

| 入口 | 可以做什么 |
| --- | --- |
| 灵动岛 | 查看封面和进度，暂停、切歌或调整音量；切换面板查看 CPU、GPU、内存占用和所选城市的天气。 |
| 音乐 | 显示同步歌词，导入本地歌词，调整时间偏移、字体、位置、透明度和上一行的淡化效果。 |
| 文件转换 | 用 FFmpeg 在本地批量转换音视频，或从视频中提取音轨。保留源文件，输出重名时自动编号。 |
| 链接下载 | 粘贴受支持的分享页链接，解析后选择要保存的内容。可用选项取决于来源站点。 |
| 自定义文件下载 | 有 HTTP / HTTPS 文件直链时，直接指定文件名和目录，查看进度、重试或定位文件。 |
| 设置 | 切换深浅主题、界面语言和手写字体。界面字号可调至 75%–130%，桌面歌词字号独立设置。 |

请仅下载和处理你有权使用的内容，并遵守来源站点的使用条款。

## 使用教程

点击左下角「设置」上方的圆形感叹号，进入 **关于**，再点 **使用教程**。

v2.5.0 新增了一段 **80 秒的离线动画**。镜头从启动画面推近到侧栏，依次介绍七个入口，再演示如何开启桌面歌词、转换文件格式、添加下载任务和调整字号。教程使用示例数据，不会修改设置或实际下载文件。

<p align="center">
  <img src="./docs/images/about-light.png" width="49%" alt="关于页：教程入口、双面收藏卡和捏捏乐">
  <img src="./docs/images/tour.png" width="49%" alt="教程中的三维运镜和侧栏功能注释">
</p>

- **控制播放**：`空格` 暂停或继续，`←` / `→` 跳转 5 秒，`F` 切换全屏，`M` 开关音效，`R` 重播，`Esc` 退出全屏或返回。
- **查看源码**：点击教程下方的「动画源码」，即可查看、复制或保存。也可以下载仓库里的[独立 HTML 文件](./src/components/about/tutorial/asteria-tour.html)，直接用浏览器离线打开。动画由代码实时绘制，不是预录视频。

**关于页还有两个小彩蛋。** 单击收藏卡可以翻面，按住拖动能看到卡面的反光。试着捏一捏右边的笑脸，留意第 3 次和第 7 次时它的表情。

## 常见问题

### 歌词总比人声早半秒，怎么调？

在 **Music → 桌面歌词** 把延迟设为 `+500 ms`。正值让歌词晚一点出现，负值让歌词提前，调整范围为 `−3000` 到 `+3000 ms`。

### 为什么有的歌不是逐字同步？

YRC 可以记录每个字的时间；普通 LRC 通常只有整行的时间，Asteria 会把整行的时长均分给每个字。播放目标歌曲时点「导入歌词」，选择 `.yrc`、`.lrc` 或带时间标签的 `.txt` 文件（UTF-8，最大 2 MB）。导入后，这首歌会优先使用本地歌词。

### 关了主窗口，灵动岛怎么还在？

关闭主窗口只会隐藏到系统托盘。单击托盘图标可恢复窗口，右键选择「退出 Asteria」才会完全退出。退出会取消尚未完成的直链下载任务。

### 怎样切换到全中文界面？

默认界面中英文混排。打开 **Settings → 界面语言 → 纯中文模式** 即可切换，歌名、歌词和文件名会保留原文。

## 数据与网络

- 设置、导入的歌词和下载器数据通常保存在 `%APPDATA%\Asteria\`。请勿公开上传整个目录。
- 本地文件转换和使用教程可离线运行。查询在线歌词时会向网易云音乐发送歌曲 ID 或歌名、歌手；搜索城市和查询天气会访问 Open-Meteo。
- 灵动岛在本机采样背后的桌面区域来生成玻璃模糊效果。将「桌面玻璃模糊」设为 `0` 可停止该采样。

## 从源码构建

界面使用 React、TypeScript、Vite 和 Motion，桌面端由 Electron 与 .NET 8 本机助手组成。以下命令均在**仓库根目录**的 PowerShell 中执行。首次安装依赖和下载引擎需要联网。

**只预览界面**：安装 Node.js 22.12 或更高版本，运行：

```powershell
npm ci
npm run dev
```

浏览器预览不连接真实播放器，也不提供系统监控或文件转换服务。要用这些功能，请构建完整桌面端。

<details>
<summary>构建并运行 Windows x64 桌面端</summary>

除 Node.js 外，还需要 .NET 8 SDK 和 Python 3.12 或更高版本。以下步骤会在仓库的上一级目录创建 Python 虚拟环境。如果已执行上面的预览步骤，请先停止开发服务器，并跳过第一行 `npm ci`。

```powershell
npm ci
npm run engines:install
npm run native:build

python -m venv ..\.asteria-venv
$env:ASTERIA_DOWNLOADER_PYTHON = (Resolve-Path ..\.asteria-venv\Scripts\python.exe).Path
& $env:ASTERIA_DOWNLOADER_PYTHON -m pip install -r downloader/requirements.txt
npm run downloader:build
npm run downloader:engine

npm run build
npm run desktop
```

退出桌面端后，运行 `npm run package` 生成可直接运行的目录 `../Asteria-2.5.0-release/win-unpacked/`。该命令不生成 ZIP 压缩包。

依赖说明：[FFmpeg 与 ffprobe](./tools/ffmpeg/ASTERIA-NOTICE.md) · [下载引擎](./downloader/ADAPTATION.md) · [项目脚本](./package.json)

</details>

<details>
<summary>运行测试与修改教程动画</summary>

```powershell
npm test
node --test tests/tutorial.browser.cjs
```

浏览器测试需要 Edge 或 Playwright Chromium，也可以用 `ASTERIA_BROWSER` 指定浏览器路径。测试范围见 [v2.5.0 验证记录](./VERIFICATION.md)。

[教程源码](./src/components/about/tutorial/asteria-tour.html)中的 `cameraKeys` 控制运镜，`guide` 和 `labels` 控制注释与字幕，`clicks` 记录操作位置。修改布局后，请检查镜头的焦点和点击位置是否仍与界面对齐。

</details>

## 反馈与许可

遇到问题时，欢迎在 **Issues** 中附上 Windows、Asteria 和网易云音乐的版本、复现步骤、预期结果与实际表现。截图和日志请先隐去账号、私人链接及本地路径。

Asteria 由 **Tealrine** 开发，采用 [GPL-3.0-only](./LICENSE) 许可。感谢 [Wisland](./native/WISLAND-GLASS-NOTICE.txt)、[Link Downloader](./downloader/ADAPTATION.md)、[Long Cang 字体](./public/fonts/OFL-LongCang.txt)和其他[第三方组件](./public/THIRD_PARTY_NOTICES.txt)的贡献者。各组件遵循各自的许可。

<p align="center"><sub>让每一段旋律，都有自己的星轨。</sub></p>
