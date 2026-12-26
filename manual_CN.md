# Magpie 用户手册

> **Magpie 1.20**　[在线阅读](https://rowenazireael.github.io/Magpie-privacy/) · [下载中文 PDF](https://rowenazireael.github.io/Magpie-privacy/Magpie_1.20_CN.pdf) · [English](https://rowenazireael.github.io/Magpie-privacy/en.html)

适用版本：1.13 · iPhone、iPad 与 Mac · iOS / iPadOS 26.0 及以上

更新日期：2026 年 10 月 18 日

[English](manual.md)

Magpie 是运行于 iPhone、iPad 和 Mac 的分子可视化与几何处理程序，可读取分子坐标和计算输出，编辑结构、进行本地力场优化，并生成量子化学程序包输入文件及坐标文件。支持的文本波函数可直接使用设备 GPU 计算分子轨道。通过 SSH 连接，可以访问远程计算目录并调用 Multiwfn 分析波函数。

## 目录

功能快捷入口：[本地 GPU 分子轨道](#111-分子轨道)、[轨道网格与计算方式设置](#113-本地-gpu-设置与远程计算方式)、[CUBE 分享](#114-分享轨道-cube)、[高清 PNG 导出](#46-导出-png-图片)、[3D 模型与动画导出](#45-导出-3d-模型与动画)和[设置](#13-设置)。

1. [基本使用与入门](#1-基本使用与入门)
2. [文件与文件夹](#2-文件与文件夹)
3. [连接服务器](#3-连接服务器)
4. [查看与测量结构](#4-查看与测量结构)
5. [搭建与编辑分子](#5-搭建与编辑分子)
6. [力场优化](#6-力场优化)
7. [生成输入文件与坐标文件](#7-生成输入文件与坐标文件)
8. [查看计算结果](#8-查看计算结果)
9. [播放轨迹](#9-播放轨迹)
10. [CUBE 表面可视化](#10-cube-表面可视化)
11. [分子轨道与快速 ESP](#11-分子轨道与快速-esp)
12. [终端与交互式 Multiwfn](#12-终端与交互式-multiwfn)
13. [设置](#13-设置)
14. [常见问题](#14-常见问题)

## 1. 基本使用与入门

### 1.1. 工作环境

Local 是 Magpie 的设备本地文件区。结构查看、编辑、力场优化、输入生成、CUBE 渲染、计算结果分析及支持的分子轨道计算均可在本地完成。连接 SSH 主机后可使用远程文件浏览器和 Terminal。Quick ESP 及交互式 Multiwfn 需要服务器上的 Multiwfn；分子轨道可使用 Local GPU 或 Remote Multiwfn，详见第 11 节。

工作区由文件浏览器、文档区域和 Results 组成。iPhone 的文件与结果共用可切换的左侧栏，iPad 的 Results 位于底部抽屉。分子轨道列表和终端面板在文档旁展开。本手册中的控件名称与 App 界面一致。

Magpie 显示的原子编号从 1 开始；几何控件中的距离使用 Å，角度使用度。Generate 按所选程序的输入语法转换编号和单位。

### 1.2. 打开一个结构

1. 在服务器选择页进入 **Local**。
2. 点击文件浏览器中的导入按钮，从“文件”App 选择 XYZ、MOL2、CIF 或 PDB 文件。
3. 点击导入的文件，打开分子结构。
4. 单指拖动旋转视角，双指捏合缩放，双指拖动平移视图。
5. 点击尺子按钮测量距离和角度，点击铅笔按钮编辑结构。

### 1.3. 新建一个分子

1. 进入 Local，选择 **New 3D Model**。
2. 使用 **Add atom** 或 **Add group** 放置原子和片段。
3. 连接原子，调整结构。
4. 点击编辑工具栏中的播放按钮，进行力场优化。
5. 打开 **Generate**，选择 **XYZ** 或 **MOL2**，填写文件名并点击 **Save**。

只需要坐标时选择 XYZ；需要保留化学键信息时选择 MOL2。

### 1.4. 查看一次计算

导入并打开支持的计算输出文件。在 **Results** 中切换结构轨迹、计算详情、收敛图、振动和分析面板。对于 ORCA 的 IRC 和扫描计算，将配套坐标及轨迹文件与主输出放在同一目录。

### 1.5. 示例：创建第一个坐标文件

选择 New Text File，输入以下 XYZ 记录：

```text
3
Water
O   0.000000   0.000000   0.000000
H   0.758602   0.000000   0.504284
H  -0.758602   0.000000   0.504284
```

另存为 `water.xyz`，从文件列表打开。第一行为原子数，第二行为注释，后续各行分别给出元素及以 Å 为单位的笛卡尔坐标。用这个文件即可熟悉测量、编辑和 Generate，无需连接服务器。

## 2. 文件与文件夹

### 2.1. 文件格式

| 类型 | 格式 | 用途 |
| --- | --- | --- |
| 分子坐标 | `.xyz`、`.mol2`、`.cif`、`.pdb` | 查看、测量、编辑结构并生成新文件 |
| 计算输入 | 支持的量子化学程序包输入文件格式，包括 `.inp`、`.gjf`、`.com` | 打开几何结构；使用 Open as Text 编辑输入文本 |
| 计算输出 | 支持的量子化学程序包文本输出，常见扩展名为 `.out`、`.log` | 查看结构、能量、优化、振动、IRC、扫描及电子激发结果 |
| 体积数据 | `.cub`、`.cube` | 分子轨道、WFN Analysis、Interaction 和 ESP 表面 |
| 轨迹 | 多帧 `.xyz`；配合参考 XYZ 使用的 `.dcd` | 播放连续结构 |
| 本地 GPU 波函数 | `.mwfn`、`.fchk`、`.fch`、`.molden`、`.wfn`、`.wfx` | 在设备上计算支持的实数分子轨道；也可打开远程支持的文本波函数 |
| 其他远程波函数 | `.gms`、`.chk`、`.gbw` | 需要服务器 Multiwfn；CHK、GBW 还需要相应转换程序 |
| 文本 | `.txt`、`.text`、`.md`、`.csv`、`.tsv` | 阅读与编辑文本 |
| 图片 | PNG、JPEG、HEIC / HEIF、GIF、BMP、TIFF | 预览、缩放和平移 |

XYZ（含多帧轨迹）的元素列支持元素符号、1–118 的原子序数及混合写法。支持的笛卡尔输入坐标块也可读取原子序数；生成坐标仍使用元素符号。读取 MOL2 时，会结合原子名称与类型区分常见小写 GAFF 类型和名称相近的元素。

### 2.2. 浏览与整理

点击文件夹进入，点击列表顶部的 **../** 返回上级目录。路径栏用于跳转目录，**Filter files** 只筛选文件，文件夹仍保留供导航；隐藏项目继续遵循 Show Hidden Files 设置。打开或关闭文件会自动刷新当前目录；也可随时点击 **Refresh** 查看新生成的远程计算输出。

长按文件，或使用鼠标右键，打开文件菜单：

- **Open as Text**：按原始文本打开输入、输出或其他文本文件。
- **Copy**：选定要复制的项目，再到目标目录选择 **Paste** 创建副本。
- **Rename**：重命名。
- **Delete**：确认后删除所选项目。
- **Export File**：通过系统文件界面导出副本。
- **Download to Local**：将远程文件复制到 Magpie 的本地工作区。

使用 **New Folder** 新建文件夹。将文件拖到文件夹上即可移入，拖到 **../** 上即可移到上级目录。在 **Settings → File Browser → Show Hidden Files** 中开启隐藏文件显示，可查看名称以点开头的文件和文件夹。

文件夹菜单也提供 **Rename**、**Export Folder**；远程文件夹还可使用 **Download to Local**。文件夹下载与导出会保留子目录、空目录、隐藏文件和二进制内容。Download to Local 遇到同名项目时为新副本另取名称，保留已有项目。

### 2.3. 从“文件”或其他 App 导入

导入按钮将文件复制到 Magpie 当前打开的目录。在 Local 中，文件保存在设备上；在 Remote 中，文件上传到当前服务器目录。遇到同名文件时保留原文件，并为导入副本使用新的名称。

也可以在其他 App 中分享兼容文件，选择 Magpie 打开。系统分享的文件进入 Local：如果原先连接着 SSH，Magpie 会断开连接，导入到 Local 根目录；如果已经处于 Local，则导入当前文件夹。DCD 文件导入后，再从参考 XYZ 附加。波函数文件使用 Magpie 内的导入按钮导入。

### 2.4. 编辑文本

选择 **New Text File** 新建文本，或对已有文件使用 **Open as Text**。编辑后点击文档顶部的勾选 **Save** 按钮保存；**Save As** 在当前目录另存一份。保存的文本使用 Unix 换行符，适合计算输入文件和 shell 脚本。

### 2.5. 在 App 之间拖放文件与文件夹

1. 打开 Local 或连接 SSH 服务器，进入目标目录。
2. 从“文件”或其他 App 将文件、文件夹拖入 Magpie 工作区。侧栏收起时仍可拖入。
3. Magpie 将内容复制到松手时打开的目录；在 SSH 工作区中会上传至服务器。已有项目保留原名，导入副本使用不重复的名称。
4. 要复制到其他 App，从 Magpie 拖出文件或文件夹，放到支持接收的 App 中。远程项目会下载后交付，源项目仍保留。

整文件夹传输保留目录结构，上传和下载均显示进度。取消向外拖动不会启动导出下载。在 Magpie 内将文件拖到文件夹上会移动该文件；放到不接受移动的工作区位置则取消拖动。

拖入后自动打开最后一个受支持的顶层文件；文件夹只导入、不自动打开。DCD 仍需从参考 XYZ 附加。开启 GPU-Accelerated Orbitals 后，支持的文本波函数可在 Local 或 Remote 中打开，无需 Multiwfn。其他远程波函数格式需要 Multiwfn；Local 中不能解析 CHK 和 GBW。

单个 `.cub` / `.cube` 文件支持最高 **2 GiB**；其他传输文件及整个文件夹仍以 **512 MiB** 为上限，文件夹内含有 CUBE 不会提高目录总额度。不跟随符号链接。对于 GOAT 等需要配套文件的结果，传输所在文件夹有助于保留相互匹配的文件名。

### 2.6. 复制粘贴

1. 长按或右键点击文件，选择 **Copy**。Local 中也可以复制文件夹。
2. 进入目标目录，在文件浏览器菜单中选择 **Paste**；也可以在目标文件夹的菜单中直接选择 Paste。
3. 再次粘贴可创建另一个副本。遇到重名时，Magpie 自动为新副本使用不重复的名称，保留已有内容。

复制粘贴在当前 Local 或 SSH 连接内进行，切换连接后清除已复制项目。SSH 与 Local 之间的传输使用前文介绍的 Download to Local 或导入操作。

## 3. 连接服务器

### 3.1. 添加 SSH 主机

1. 返回服务器选择页，添加主机。
2. 填写 **Name**、**Host**、**Port** 和 **Username**。SSH 默认端口为 22。
3. 选择认证方式，填写凭据或导入密钥。
4. 点击 **Save**，然后选择主机卡片连接。
5. 按提示确认主机密钥并完成认证。连接后进入账户的主目录。

| 认证方式 | 填写内容 |
| --- | --- |
| Password | 账户密码 |
| Password + Passcode | 密码，可选填当前验证码；其余认证提示会在连接时出现 |
| Private Key | 导入 OpenSSH 私钥文件 |

编辑已有主机时，密码留空会保留已保存的密码；未导入新私钥时沿用原私钥。长按主机卡片可编辑设置。

如果服务器要求先确认手机推送、再按 Enter，请先在手机上确认，然后将响应输入框留空，点击 **Continue**。

文件浏览器中的返回服务器列表按钮会断开当前连接。本地文件可继续从 Local 卡片进入。

### 3.2. 准备 Multiwfn

在服务器上安装 Multiwfn，并将它加入对应 shell 的运行环境。两种二进制波函数格式需要在 Multiwfn 设置中声明相关转换程序路径：

| 波函数文件 | 需声明路径的转换程序 |
| --- | --- |
| `.chk` | `formchk` |
| ORCA `.gbw` | `orca_2mkl` |

支持的文本波函数可使用本地 GPU，无需 Multiwfn；其他远程格式及 Quick ESP 使用 Multiwfn。远程分析源文件应放在可写的计算目录中。XYZ 提取及 MWFN 转换从源文件目录运行，并将导出文件写入独立临时目录。转换程序路径在 Multiwfn 设置中配置；分析在临时目录运行时，使用辅助程序的绝对路径有助于正确找到它们。

### 3.3. Multiwfn 预热命令

打开主机编辑页，展开 **Advanced**，在 **Multiwfn Prewarm Command** 中填写运行 Multiwfn 前所需的环境设置或前台资源申请命令。

使用单行 shell 命令加载环境，或进入计算资源分配后的 shell。队列和资源参数按所在集群填写。命令应自行完成设置，不再等待额外输入，并保持在前台会话中运行。

交互式 Multiwfn、Molecular Orbitals 和 Quick ESP 共用这套环境，普通 Terminal 使用独立会话。结束一次 Multiwfn 分析后，环境会保留供下次使用；断开服务器连接时结束。如果集群资源分配已到期，重新连接以准备新的环境。

例如，Multiwfn 可执行文件位于 `/opt/Multiwfn` 时，可使用以下预热命令将该目录加入分析环境：

```sh
export PATH=/opt/Multiwfn:$PATH
```

目录替换为服务器上的安装路径。需要在分配的计算节点运行 Multiwfn 时，在同一字段填写集群资源申请命令，队列、时限和资源参数沿用集群配置。

### 3.4. 切换 App、锁屏与重新连接

SSH 已连接时，切换 App 或锁屏会申请临时后台执行时间，以维持共享连接及其读取任务。可用时间由系统决定，不保证无限期保持连接。

实时活动已开启且可用时，锁屏卡片显示喜鹊图标与 **SSH connected**。返回 Magpie、主动断开、切换服务器或后台时间到期时，活动结束。锁屏卡片不会延长系统提供的后台时间。

返回前台后，Magpie 通过 SFTP 检查原连接。连接健康时继续使用原 shell；失效时更新连接状态，保留普通终端历史，并提供手动重连说明。文件传输期间会延后检查。

长时间计算请使用服务器常规作业调度或会话管理工具。实时活动表示连接状态，并不保证远程任务在 SSH 断开后仍会继续运行。

## 4. 查看与测量结构

### 4.1. 视图操作

| 操作 | 手势或按钮 |
| --- | --- |
| 旋转视角 | 单指拖动 |
| 缩放 | 双指捏合 |
| 平移视图 | 双指拖动；鼠标或触控板滚动也可平移 |
| 设置旋转中心 | 在非编辑、非测量模式下轻点原子 |
| 重新适配结构 | **Reset view**，圆形箭头按钮 |
| 连续旋转 | 自动旋转按钮 |
| 测量 | 尺子按钮 |
| 编辑结构 | 铅笔按钮 |
| 红蓝立体显示 | 眼镜按钮 |

在非编辑、非测量模式下，轻点一个原子，后续视角旋转便以该原子为中心，该原子会高亮显示。轻点其他原子可切换旋转中心；点击 **Reset view** 恢复以整体结构中心旋转，并重置视图。

眼镜按钮开启红蓝立体显示，配合红蓝 3D 眼镜使用。通过红、蓝强度滑块调整两幅图像的亮度。红蓝模式不显示表面叠加。

iPhone 使用左侧栏工具栏中的切换按钮在文件与 Results 之间切换，拖动分隔条可调整宽度。打开分子时自动选择 Results，打开文本或图片时选择文件。从侧栏工具栏收起后，可通过文档顶部的 **Show Sidebar** 恢复。iPad 使用文档顶部的 Results 按钮控制底部抽屉，并可拖动面板分隔条调整大小。iPhone 的分子工作区使用横屏，Terminal 和 Multiwfn 使用竖屏。

### 4.2. 测量

开启尺子工具后，按顺序点击原子：

- 两个原子：距离，单位 Å。
- 三个原子 A–B–C：以 B 为顶点的键角。
- 四个原子 A–B–C–D：绕 B–C 的二面角。

再次点击已选原子可将其移出测量选择；双击空白处清空选择。测量不会改变原子坐标。在原子数和元素顺序一致的轨迹中拖动帧滑块时，已选原子保持选中，测量值随当前帧更新。

### 4.3. 化学键显示

MOL2 文件保留原有的显式键信息。对于只有坐标的结构，Magpie 根据几何与局部化学环境识别连接和键级。芳香键、酰胺键与共振键采用相同的部分双键外观，但各自的化学含义会保留。

**Settings → Molecule Viewer → Show Hydrogen Bonds** 默认开启，以浅粉色虚线显示符合几何条件的氢键。结构中需要包含显式氢原子；氢键显示不改变结构的化学键信息。

**Dynamic Bonds** 默认关闭。开启后，轨迹和振动播放会根据当前几何更新连接及键级；关闭时使用参考结构的固定化学键。关闭 Dynamic Bonds 时，多帧 XYZ 和 DCD 均以最后一帧的连接和键级作为整段轨迹的固定成键依据。Geometry Editor 使用编辑后的化学键。

### 4.4. 元素外观与工作区行为

全部 118 个元素均有对应配色和显示半径。颜色用于辨认元素，不代表实测发光颜色；显示尺寸大体按参考共价半径缩放，氢采用较紧凑的显示尺寸。这些外观设置不改变坐标、成键判断或力场参数。大体系会自动使用渲染优化；深入放大查看时，靠近镜头的原子和键逐渐淡出，方便观察内部，文档中的原子并未删除。

界面保持深色外观，不随系统主题切换。在 iPad 上可拖动侧栏分隔条调节文件浏览器宽度，打开 GOAT 图表后也可调整。滚动文件列表或结果面板时，自动旋转、轨迹和振动继续播放；弹窗或离开 App 仍可能暂停场景。

### 4.5. 导出 3D 模型与动画

在分子画布上点击 **Export 3D model**（方框向上箭头按钮），选择导出格式。导出前可调整视角、表面透明度和化学键显示选项。

| 格式或菜单选项 | 导出内容 |
| --- | --- |
| **GLB (glTF 2.0)** | 当前分子结构及已显示表面的静态 3D 模型 |
| **USDZ** 或 **USDZ → Current Frame** | 当前结构及已显示表面的静态 3D 模型 |
| **USDZ → Animation** | 已加载轨迹的 3D 动画 |
| **USDZ Animation** | 正在播放的分子振动、模型旋转或两者组合 |

导出轨迹时，打开多帧文档，选择 **USDZ → Animation**。导出振动时，先在 Results 中选择模式并开启 **Play Vibration**；导出旋转模型时，先开启自动旋转。旋转或振动开启期间，USDZ 菜单提供动画导出；停止后可导出静态 USDZ。振动播放优先于已加载的轨迹。

准备完成后，在系统分享界面选择 **Save to Files（存储到文件）**、AirDrop 或兼容 App。iPad 使用定位在导出按钮旁的紧凑浮窗，iPhone 使用系统分享面板。模型保留分子与表面的颜色及透明度。轨迹和振动动画中的表面相对分子保持固定，模型旋转时表面随整体旋转。Dynamic Bonds 和 Show Hydrogen Bonds 设置也用于动画导出。导出模型的光照和材质观感取决于打开它的查看器。GLB 和 USDZ 不包含屏幕上的 Constant 描边；需要保留这种图片外观时使用 PNG。

### 4.6. 导出 PNG 图片

1. 调整视角、材质、表面透明度，并停在需要的帧。
2. 停止自动旋转、轨迹播放和振动播放；任一播放仍在运行时，**Export image** 不可用。
3. 点击 Export 3D model 旁边或下方的 **Export image**（图片向下箭头按钮）。
4. 准备完成后，在系统分享界面选择 **Save Image（存储图像）**、**Save to Files（存储到文件）**、AirDrop 或兼容 App。

PNG 保留画布比例，**长边为 6000 像素**，写入 **1000 dpi** 信息和 Display P3 色彩配置。导出按输出分辨率重新渲染当前场景，包含已显示的表面和 Constant 描边，不包含按钮、测量文字、选择标记及 Pencil 预览。

普通 PNG 使用透明背景；红蓝 PNG 使用不透明黑背景，并保留当前立体强度，红蓝模式不显示表面叠加。1.13 改进了表面遮挡、透明度、光照及描边与画布的一致性。将透明 PNG 叠放在与画布相同颜色的背景上，可获得最接近的观感；其他背景或颜色合成方式仍可能产生差异。

## 5. 搭建与编辑分子

点击铅笔进入 **Geometry Editor**，或从 **New 3D Model** 开始。编辑以当前显示的帧为起点，因此可以从轨迹中选取一帧，作为新计算的初始结构。

### 5.1. 选择与移动

选择 **Select atoms**。逐个点击原子形成有序选择，拖出矩形进行框选，双击可全选原子。

- **R**：旋转所选原子。
- **T**：平移所选原子。
- 选择 R 或 T 后，在画布中拖动进行变换。
- 再次点击当前变换按钮，或按 Esc，退出该变换模式。

这些操作会改变所选原子的坐标；普通视角旋转只改变观察方向。再次点击当前编辑工具可回到查看模式。

### 5.2. 添加或替换原子

1. 选择 **Add atom**。
2. 点击元素符号打开周期表，选择元素。
3. 在 **Bond Order** 中选择 Single、Partial Double、Double 或 Triple。
4. 点击空白处添加独立原子；从已有原子向外拖动，添加与其相连的新原子。

Add atom 模式下，点击已有原子会替换其元素。从一个已有原子拖到另一个已有原子可以建键；如果两者已有键，重复拖动会按 Single → Double → Triple → Single 循环切换，Partial Double 则变为 Double。

### 5.3. 添加官能团与环

选择 **Add group**，在 **Group / Structure** 中选择 **Functional Groups** 或 **Structures**。官能团可在空白处独立放置、从已有原子拖出连接，或替换氢等末端原子。Structures 中的结构模板只在空白处整块放置，不支持拖拽连接或末端原子替换。

以搭建苯酚为例：在新画布上放置 **Benzene**，将片段选项切换为 **Hydroxyl**，再点击苯环上的一个末端氢原子。羟基会替换该氢并与苯环连接。随后优化结构，通过 Generate 保存。

### 5.4. 修改或删除化学键

在 Select atoms 模式下选择两个原子，长按选择区域，使用菜单中的 **Add Bond**、**Delete Bond** 或键型选项。**Delete Atoms** 删除所选原子，也可用于较大的原子选择。

### 5.5. 调整键长、键角和二面角

逐个点击原子，保留选择顺序，不使用框选。对应的几何编辑按钮会出现在工具栏中。

| 选择顺序 | 控件 | 移动方式 |
| --- | --- | --- |
| A、B | Bond Length | A 一侧移动，B 保持固定 |
| A、B、C | Angle | A 绕 B 移动 |
| A、B、C、D | Dihedral | A 一侧绕 B–C 旋转 |

选择控件后拖动滑块。键长单位为 Å，角度单位为度。键角支持 0°–360° 连续调整，可跨越共线位置，也可松手后继续拖动。二面角范围为 −180° 至 +180°。结构扩展到视野外时，点击 **Reset view** 重新适配。

再次点击已激活的几何控件，会退回选择模式并保留原子及其选择顺序。没有选择原子或编辑被锁定时，R 和 T 不可用。

### 5.6. 键盘快捷键

| 按键 | 操作 |
| --- | --- |
| R | 旋转所选原子 |
| T | 平移所选原子 |
| Esc | 退出当前变换 |
| Delete | 删除所选原子 |
| Command–Z | 撤销 |
| Shift–Command–Z | 重做 |

### 5.7. 保存编辑后的结构

在 Geometry Editor 中打开 **Generate**，将结构保存为输入文件或坐标文件。离开编辑器前先保存：**Stop editing** 返回原文档，不会将编辑坐标直接写回源文件。

### 5.8. Apple Pencil

在兼容的 iPad 和 Apple Pencil 上，激活 Add atom 或官能团／结构工具：

- **悬停**：落笔前预览位置。元素显示替换落点，官能团显示连接原子，结构模板显示完整模型；预览不改变分子。
- **双击笔身**：在 Add atom 激活时，按 Single → Partial Double → Double → Triple → Single 切换键级。
- **轻捏**：元素模式打开周期表，片段模式打开 Group / Structure 菜单；再次轻捏可关闭。

悬停、双击和轻捏分别需要支持该功能的硬件。优化锁定编辑时不响应 Pencil 编辑动作；没有 Pencil 时仍可使用触摸与鼠标。原子和片段添加的响应优化适用于所有输入方式，包括向大型结构追加片段。

## 6. 力场优化

### 6.1. 优化整个结构

1. 打开 **Settings → Geometry Editor → Force Field**，选择 **UFF** 或 **MMFF94s**，默认为 UFF。
2. 返回 Geometry Editor，准备好原子和化学键。
3. 点击编辑工具栏中的播放按钮 **Optimize geometry**。
4. 观察结构变化。优化过程中仍可旋转、平移和缩放视角。
5. 等待收敛，或点击暂停接受当前显示的结构。
6. 使用 **Generate** 保存。

一次优化对应一条撤销记录。需要修改原子或键时，先暂停优化。优化仍在运行时退出编辑器，会取消本轮优化。

两套力场均使用当前结构和键级。同一画布中未相连的多个分子会作为整体优化，并计入分子间相互作用。含过渡金属配位键的结构选择 UFF。MMFF94s 支持已识别的稠合芳香体系，包括更大的合法结构，但仍要求化学上有效的拓扑。UFF 对缺少受支持参数的元素会报错，不会借用其他元素的参数。

### 6.2. 固定部分原子

开启 **Settings → Geometry Editor → Freeze Selected Atoms**。选中需要保持不动的原子，再开始优化。每次点击播放时确定本轮固定原子，其余原子自由移动。关闭该设置后恢复全结构优化。

### 6.3. 默认形式电荷

Magpie 根据当前显示的元素、化学键、显式氢以及识别到的芳香或共振基团，为力场原子类型分配形式电荷。未与其他原子成键的孤立原子采用以下默认离子电荷：

| 孤立原子 | 默认形式电荷 |
| --- | --- |
| 碱金属，如 Li、Na、K | +1 |
| 碱土金属，如 Be、Mg、Ca | +2 |
| 氧族元素，如 O、S、Se | −2 |
| 卤素，如 F、Cl、Br、I | −1 |

例如，未成键的 Na 按 Na⁺ 处理，未成键的 Cl 按 Cl⁻ 处理。这些元素族默认值用于孤立原子；已成键的主族原子则根据局部成键环境判断。例如，形成四条单键的氮取 +1，只有一条单键的氧取 −1。氢原子在结构中显式存在时，才计入这里的价态判断。

过渡金属中心采用预设氧化态进行力场原子类型匹配，配位结构中的金属也使用这些默认值。前三个 d 区系列的默认值如下：

| 元素 | 默认氧化态 |
| --- | --- |
| Cu、Ag | +1 |
| Mn、Fe、Ni、Zn、Ru、Pd、Cd、Pt、Hg | +2 |
| Sc、Y、Cr、Co、Rh、Ir、Au | +3 |
| Ti、Zr、Hf | +4 |
| V、Nb、Ta、Tc | +5 |
| Mo、W、Os | +6 |
| Re | +7 |

这些形式电荷用于传给力场的分子拓扑。Generate 中的 **Charge** 和 **Mult** 设置量子化学输入的总电荷与多重度，不改变上述力场电荷分配。每轮优化都使用当前结构；补充氢原子或修改键级后，下一轮会按更新后的结构重新分配电荷。

## 7. 生成输入文件与坐标文件

**Generate** 使用编辑器当前的几何结构生成文件。打开时默认选择 ORCA，可在 **Format** 中选择支持的量子化学程序包输入文件格式，或 XYZ、MOL2、CIF、PDB 坐标文件。

### 7.1. 支持的量子化学程序包输入文件格式

1. 选择程序包和 **Job**。
2. 设置 **Functional** 与 **Basis**。方法菜单也包含非 DFT 方法，相关控件随方法变化。
3. 填写 **Charge**、**Mult**、**Mem GB** 和 **Cores**。
4. 设置任务专属参数、色散和溶剂模型。
5. 查看生成文本，填写文件名并点击 **Save**。

Mem GB 表示总内存。生成 ORCA 输入时，Magpie 按核心数换算为 `%maxcore`。**Additional keywords** 用于补充关键词，ORCA 对适用方法提供独立的 **AuxJ** 和 **AuxC** 菜单，可同时使用两组选项；**AutoAux** 为全局选项，仅输出一次。生成预览中可检查对应关键词。

隐式溶剂列表提供更多常用溶剂，在支持的程序之间切换时保留所选溶剂。选择溶剂模型与溶剂后检查预览；**None** 表示不选择溶剂。

| Job | 用途 |
| --- | --- |
| SPE | 单点能计算 |
| OPT | 几何优化 |
| FREQ | 频率计算 |
| OPT+FREQ | 几何优化后计算频率 |
| TS | 过渡态优化 |
| IRC | 内禀反应坐标 |
| Scan | 一维或二维柔性扫描 |
| TDDFT | 电子激发态 |
| AIMD | ORCA 分子动力学 |
| GOAT | ORCA 构象采样 |

IRC 可选择 Both、Forward 或 Backward，并设置路径参数。TDDFT 中通过 **Excited states** 设置请求的激发态数目。

在 Local 中保存到当前本地文件夹；连接 SSH 时保存到当前远程目录。Generate 负责准备文件，实际计算使用 Terminal 中的程序命令或集群作业提交命令运行。

### 7.2. 柔性扫描

以下以 ORCA 为例。

1. 选择 **Job → Scan**，在 **Dimensions** 中选择 **1D** 或 **2D**。
2. 选择坐标类型 Bond、Angle 或 Dihedral。
3. 按顺序填写原子编号。Magpie 的原子编号从 1 开始。
4. 设置起点、终点和点数。
5. 二维扫描还需独立设置 Coordinate 2。

编辑器中按顺序选取的 2–4 个原子可预填一维扫描的 Coordinate 1；任务仍需手动选择 Scan。键长扫描使用 Å，键角与二面角使用度。

例如，在 ORCA 中扫描 1、2 号原子间的距离，从 0.9 Å 到 1.3 Å，可填写：

| 字段 | 数值 |
| --- | --- |
| Dimensions | 1D |
| Coordinate type | Bond |
| 原子编号 | 1、2 |
| Start | 0.9 |
| End | 1.3 |
| Points | 9 |

该设置包含两个端点，共九个位置，间隔 0.05 Å。生成的输入块使用 ORCA 从零开始的编号：

```text
%geom
  Scan
    B 0 1 = 0.9, 1.3, 9
  end
end
```

二维扫描由两组坐标组成网格，例如第一维 9 个点、第二维 7 个点，对应 63 组坐标组合。

### 7.3. 手动修改生成文本

控件下方的文本可直接编辑。手动修改后，文本会保留，不再随后续参数变化自动重生成。点击 **Reset** 仅清除手动文本修改，按当前控件重新生成，并保留全部参数选项与文件名。切换 Format 会开始新的模板。

### 7.4. 导出坐标

- **XYZ**：保存元素符号与笛卡尔坐标。
- **MOL2**：保存原子与化学键信息，包括芳香键和酰胺键。
- **CIF**、**PDB**：生成相应格式的坐标文件。

这里导出的是当前结构，而非完整轨迹或计算输出。要保留原有多帧文件，使用文件浏览器中的 **Export File**。

ORCA 输入文件及各输入块的语法参见 [ORCA 6 输入参考](https://www.faccts.de/docs/orca/6.0/manual/contents/structure.html)。

### 7.5. ORCA 分子动力学

在 Generate 中选择 **ORCA → Job → AIMD**，设置电子结构方法和动力学参数。

| 控件 | 含义 | 默认值 |
| --- | --- | --- |
| Time step (fs) | 积分时间步长 | 1 fs |
| Steps | MD 总步数 | 1000 |
| Initial temp. (K) | 初始化速度所用的温度 | 298.15 K |
| Thermostat | CSVR、NHC、Berendsen 或 None | CSVR |
| Bath temp. (K) | 热浴目标温度 | 298.15 K |
| Time constant (fs) | 温控耦合时间 | 100 fs |
| Trajectory Format | XYZ 或 DCD | XYZ |
| Stride | 每隔多少步输出一帧 | 1 |

**Keep center of mass** 控制模拟运行期间的质心固定。

#### 7.5.1. 约束壁

在 **Cell wall** 中选择 None、Cube、Rectangular、Sphere 或 Ellipsoid。长度单位为 Å，壁弹簧常数单位为 kJ/mol/Å²。这些选项是非周期谐振约束壁。

选择约束壁后，**Center geometry at origin** 将结构的算术几何中心移到生成输入的原点，编辑器中的坐标保持不变。这是生成输入时的处理，与运行期间的 Keep center of mass 分开设置。

#### 7.5.2. 输出文件

以 `sample.inp` 为例：

- XYZ 模式输出 `sample_traj.xyz`。
- DCD 模式输出 `sample_traj.dcd`，并生成参考结构 `sample.xyz`。

计算结束后刷新远程目录。XYZ 轨迹可直接打开；DCD 则先打开 `sample.xyz`，再附加 `sample_traj.dcd`。

#### 7.5.3. 示例：输出 DCD 轨迹

在 Geometry Editor 中打开结构，选择 ORCA 和 AIMD，填写以下参数：

| 控件 | 数值 |
| --- | --- |
| File name | `sample.inp` |
| Time step (fs) | 0.5 |
| Steps | 2000 |
| Initial temp. (K) | 298.15 |
| Thermostat | CSVR |
| Bath temp. (K) | 298.15 |
| Time constant (fs) | 100 |
| Trajectory Format | DCD |
| Stride | 10 |
| Cell wall | None |
| Keep center of mass | 关闭 |

模拟时长为 1 ps，坐标输出间隔为 5 fs。Generate 在所选电子结构设置和坐标之外写入以下 MD 块：

```text
%md
  Timestep 0.5_fs
  Initvel 298.15_K
  Thermostat CSVR 298.15_K Timecon 100_fs
  Dump Position Format XYZ Stride 0 Filename "sample.xyz"
  Dump Position Format DCD Stride 10 Filename "sample_traj.dcd"
  Run 2000
end
```

计算结束后打开 `sample.xyz`，从 Results 加载 `sample_traj.dcd`。MD 命令的详细定义参见 [ORCA 6 分子动力学参考](https://www.faccts.de/docs/orca/6.0/manual/contents/detailed/moldyn.html)。

### 7.6. ORCA GOAT 构象采样

1. 在 Geometry Editor 中打开结构，选择 **Generate → ORCA → Job → GOAT**。
2. 在 **Mode** 中选择标准 GOAT、ENTROPY、EXPLORE、REACT、DIVERSITY 或 COARSE。
3. 按需填写 **Workers**、**Max. global iterations**、**Temperature** 和 **Energy window**。
4. 检查预览并保存输入，在自己的 ORCA 环境中运行采样计算。Magpie 负责输入准备与结果分析，不在设备上运行 ORCA。
5. 保留最终输出及同名配套的 `.finalensemble.xyz`，用于查看结果。

Workers、Temperature 和 Energy window 可留空显示 **Default**，生成时省略对应关键词，沿用 ORCA 默认值。输入中的温度与结果面板中用于探索占比的温度滑条相互独立。COARSE 模式需要在可编辑预览中补充片段定义。

可从 GOAT 输入及输出回显恢复已支持的设置。导入的非默认高级参数即使没有独立表单控件，也会保留在预览中。切换到 Gaussian 时，GOAT 任务恢复为 OPT。

### 7.7. ORCA TDDFT 与自旋–轨道耦合

1. 在 Generate 中选择 **ORCA → Job → TDDFT**，设置 **Excited states**。
2. 对于闭壳层单重态计算，将 **Additional spin states** 设为 **Triplets** 可加入三重态，默认值为 **None**。
3. 开启 **SOC** 请求自旋–轨道耦合计算，同时自动包含 Triplets。SOC 默认关闭；这组单重态–三重态选项适用于闭壳层单重态参考。
4. 保存输入并使用 ORCA 运行计算，再在 Magpie 中打开输出，查看光谱、跃迁和 SOC 结果。

## 8. 查看计算结果

打开支持的计算输出文件，显示 **Results**。面板菜单按文件中记录的计算内容提供对应项目。

在 iPad 上，可向上拖动 Results 底边栏，为表格和图谱留出更多空间。

### 8.1. 详情与几何优化

**Details** 包含 **Info**、**Thermo** 和 **Convergence** 表格，可查看程序和任务信息、电荷与多重度、能量、热化学量以及收敛指标。

几何优化可通过轨迹控件逐步查看。收敛图显示各项指标随优化步数的变化，并标记当前步骤。

### 8.2. 振动

选择 **Vibrations**，从频率菜单选择模式，点击 **Play Vibration** 播放。左右箭头切换相邻模式，**Displacement Amplitude** 调整显示的振幅。频率单位为 cm⁻¹，输出中的虚频以负值显示。

ORCA QM/MM 输出的振动会映射到显示的真实 QM 原子，连接原子保持静止。真实 QM 原子几乎不动的模式在 **Unavailable Modes** 下灰显，不参与播放和前后切换；可播放模式列于 **Available Modes**。全部模式均不可用时显示 **No QM Motion**，并禁用播放。

### 8.3. IRC 与一维扫描

在 Results 中选择 **IRC** 或 **Scan**，查看能量曲线和关联轨迹。点击曲线上的点，画布切换到对应结构。相对能量单位为 kcal/mol。

ORCA 的配套文件应与主输出放在同一目录。Magpie 会读取可用的 IRC 路径、合并扫描坐标，以及编号 XYZ 或轨迹 XYZ 来组合结果。

### 8.4. 二维扫描

点击 Results 顶部的 **2D Scan**，打开势能面。

- **Surface**：完整网格的可旋转三维能量曲面。
- **Contour**：两个扫描坐标及能量等高线。
- **Top view** 和 **Reset view**：调整三维曲面的观察方向。
- 在等高线视图中选择计算点，可关联到对应分子结构。

坐标轴使用扫描坐标，相对能量单位为 kcal/mol。不完整网格使用等高线视图，缺失计算点的位置保留空缺。

密集网格中的普通采样点会缩小并降低不透明度，减少对曲面和等高线的遮挡。当前选中点保持醒目，所有采样数据点仍然保留。

### 8.5. UV–Vis 与轨道跃迁

对于 TDDFT 或其他可识别的激发态输出，**UV-Vis** 显示以波长为横轴的吸收光谱，波长单位为 nm。图中标出的 FWHM（半峰全宽）表示光谱展宽所用的峰宽。

**Transitions** 列出激发态、跃迁轨道对、自旋标记和贡献百分比。它用于阅读输出中的跃迁组成；从波函数生成空间轨道则使用 Molecular Orbitals 侧栏。

### 8.6. GOAT 构象集合

将 GOAT 的 `.out` 和配套 `.finalensemble.xyz` 放在同一个 Local 或 Remote 目录，再打开 `.out`。例如，`sample.out` 应与 `sample.finalensemble.xyz` 配套。输出提供最终构象表，ensemble 提供对应几何；初始优化轨迹或搜索过程中的中间集合不能代替最终构象集合。

在 **Conformation** 中使用构象菜单或滑条，也可点击任一图表中的柱子。三维结构与两张图的选中项同步变化。ORCA 构象编号从 **0** 开始，与 Magpie 的原子编号分开。

- **Population** 显示百分比，**Relative energy** 的单位为 kcal/mol。
- iPad 左侧为占比、右侧为能量；iPhone 上方为占比、下方为能量。
- 每次打开文档时，**Temperature** 默认为 298.15 K，范围为 0–500 K。调整时根据相对能量和输出简并度重新计算归一化玻尔兹曼占比，不改变当前构象。
- 0 K 时仅最低能量构象具有占比；多个最低能量构象同能时按简并度分配。
- 输出中的原始百分比保留在 Details 的 **ORCA population** 中。由于输出能量经过舍入，重新计算的占比可能略有差异。拖动温度滑条不会重新运行 GOAT，也不会修改保存的计算结果。

最终构象表或 ensemble 缺失、损坏或不匹配时，Magpie 显示 GOAT 专用错误。检查两份文件是否来自同一次已完成的计算，并保留相互匹配的名称。

### 8.7. 自旋–轨道耦合（SOC）

打开包含 SOC 结果的 ORCA 输出。在 **UV-Vis** 中，原始与 SOC 修正光谱在数据齐全时上下排列。横向拖动可平移波长范围，横向捏合或使用触控板可缩放，两张图始终对齐。点击 **Reset** 恢复初始范围；纵向滚动仍用于浏览 Results 内容。

选择 **SOC** 查看按耦合强度降序排列的表格，单位为 cm⁻¹。点击一行，下方联动的单重态–三重态能级图会高亮对应的两个态及其连线。能级图包含 S0，能量单位为 eV。**Transitions** 列出输出中激发态的轨道贡献。选项卡和图谱根据输出实际包含的数据显示。

## 9. 播放轨迹

### 9.1. 多帧 XYZ

打开 XYZ 文件，选择 **Trajectory**。点击 Play 播放，拖动 Frame 滑块选择结构，通过 **Speed** 调整每秒播放帧数。开启 **Settings → Molecule Viewer → Loop Trajectory Playback** 可循环播放。

加载期间会先准备整段轨迹的成键信息，大轨迹可能需要更长的打开时间。播放使用原始帧，不进行插帧。

加载后默认显示最后一帧，初始播放速度根据帧数设置，可通过 Speed 修改。固定或动态成键的选择见[化学键显示](#43-化学键显示)。

### 9.2. DCD 与参考 XYZ

1. 将 DCD 和参考 XYZ 放在同一个 Local 或 Remote 文件夹。
2. 打开单帧 XYZ。
3. 在 Results 中点击 Details 旁的 **Load trajectory (.dcd)**。
4. 选择配套 DCD。
5. 加载完成后停在 DCD 最后一帧，播放暂停，速度按新的帧数设置。使用 Trajectory 控件播放或逐帧查看。

XYZ 提供元素和原子顺序，DCD 提供各帧坐标。使用生成轨迹时配套写出的 XYZ，使两者的原子数和顺序一致。Magpie 读取标准 ORCA 风格的 DCD 坐标轨迹；固定原子压缩和四维变体需先转换。

需要复用某一帧时，暂停到该帧，进入 Geometry Editor，再使用 Generate。

## 10. CUBE 表面可视化

打开 `.cub` 或 `.cube` 文件，在 **CUBE Visualization** 中选择模式。

| 模式 | 第一份 CUBE | 第二份 CUBE | 显示内容 |
| --- | --- | --- | --- |
| Molecular Orbital | 轨道数值 | — | 正负轨道等值面 |
| WFN Analysis | 福井函数、自旋密度等带正负值的标量场 | — | 正值绿色、负值蓝色表面 |
| Interaction | 用于定义等值面的场 | 用于着色的场 | 蓝—绿—红着色表面 |
| ESP | 电子密度 | 静电势 | 将静电势映射到电子密度表面 |

### 10.1. 单场表面

打开 CUBE，选择 Molecular Orbital 或 WFN Analysis，再在 Results 中调整 Surface 控件。WFN Analysis 显示 CUBE 已包含的数据，所需物理量先由分析程序生成。

### 10.2. 着色表面

1. 打开用于定义表面形状的 CUBE。
2. 选择 Interaction 或 ESP。
3. Magpie 提示选择 coloring CUBE 时，在文件列表中点击第二份文件。
4. 配对完成后调整等值面和外观。

ESP 先选电子密度 CUBE，再选静电势 CUBE。Interaction 使用同一次分析生成的表面场和着色场。两份数据应处于同一分子坐标系。

### 10.3. 表面控件

- **Iso Value**：选择绘制等值面的数值。
- **Render Quality**：调整表面采样质量，默认为 **Ultra**。
- **Surface Opacity**：调整表面透明度。
- **Settings → Molecule Viewer → Surface Material**：选择 **Constant**、**Lambert**、**Satin**、**Glossy** 或 **Toon**，默认为 Lambert。

调整大型表面时可先降低 Render Quality，确定视角和等值面后再提高质量。

Molecular Orbital、WFN Analysis、Interaction 和 ESP 的 CUBE 表面均使用 GPU 生成，原 GPU Cube Acceleration 开关已移除。Analysis 中的 **GPU-Accelerated Orbitals (Beta)** 控制从波函数计算轨道，与从现有 CUBE 提取表面是不同的操作。

通过[Export 3D model](#45-导出-3d-模型与动画) 可将显示中的分子和表面保存为 GLB 或 USDZ。

### 10.4. ESP 色标

色标从最小值的蓝色，经中点的白色，过渡到最大值的红色，单位为原子单位。点击端点数值修改范围：iPad 在原位置输入，iPhone 使用独立输入框。

**Auto** 根据当前电子密度等值面上实际采样的静电势调整范围。修改 Iso Value 后，再次点击 Auto 可适配新表面。比较多个结构时，为它们填写相同的最小值和最大值。白色对应所选范围的中点；只有对称范围的中点才是零。

例如，最小值 −0.030、最大值 +0.030 a.u. 时，白色对应零；最小值 −0.020、最大值 +0.040 a.u. 时，白色对应 +0.010 a.u.。超出上下限的数值使用相应端点颜色。

### 10.5. 保存 CUBE 到 Local

远程单文件表面使用 **Save**，配对表面使用 **Save Both**。选择已有 Local 文件夹，或新建文件夹保存。重新打开 Interaction 或 ESP 配对表面需要两份 CUBE。

## 11. 分子轨道与快速 ESP

分子轨道可从支持的文本波函数直接使用设备 GPU 计算，也可调用远程 Multiwfn。Quick ESP 需要远程 Multiwfn。

### 11.1. 分子轨道

1. 在 **Settings → Analysis** 中保持 **GPU-Accelerated Orbitals (Beta)** 开启，以使用本地计算。
2. 进入 **Local**，打开内置示例 **methanol.mwfn**，或导入支持的波函数；也可以从 SSH 目录打开波函数。
3. 点击工作区顶部的 **Molecular Orbitals**。
4. 查看轨道能量、占据数和 HOMO / LUMO 标记；非限制性波函数分为 α、β 两列。
5. 选择轨道以显示等值面，选择状态中会标明 **Local GPU** 或 **Remote Multiwfn**。
6. 在 Results 中调整 **Iso Value**、**Render Quality** 和 **Surface Opacity**。

Local GPU 支持常见实数分子 Gaussian 基组的 `.mwfn`、`.fchk` / `.fch`、`.molden`、`.wfn` 和 `.wfx`，包括支持的笛卡尔及纯球谐 s–g 函数。复数/旋量、周期体系及更高角动量输入不支持本地计算。WFN/WFX 可能没有虚轨道，列表只显示文件中实际存在的轨道。

初始准备优先处理 HOMO−3 到 LUMO，再补齐 HOMO−5 到 LUMO+2，并按实际轨道范围截取。双击较远轨道，可补齐它与附近已缓存区域之间同一自旋的未缓存轨道。普通选择及范围补齐保留当前等值面数值和透明度。在 Settings 的 **Orbital Energy Unit** 中可选择 a.u. 或 eV。

### 11.2. 快速 ESP

1. 打开远程波函数，并确保 Multiwfn 可用。
2. 点击 Molecular Orbitals 旁的 **Quick ESP**。
3. Multiwfn 生成电子密度和静电势 CUBE，Magpie 显示着色表面并适配初始色标范围。
4. 调整等值面，或填写用于多结构比较的统一色标范围。
5. 选择 **Save Both** 将两份 CUBE 保存到 Local 文件夹，或选择 **Skip** 继续查看而不保存。

远程 Multiwfn 可用时，即使分子轨道使用 Local GPU，仍可使用 Quick ESP。Local 或没有 Multiwfn 的远程连接不提供 Quick ESP。保存后可通过 ESP 配对流程打开电子密度与静电势 CUBE，离线查看结果。

### 11.3. 本地 GPU 设置与远程计算方式

| 设置 | 含义 |
| --- | --- |
| **GPU-Accelerated Orbitals (Beta)** | 默认开启，允许本地轨道计算；关闭后可在 Multiwfn 可用的远程连接中使用原远程流程。Local 波函数需要开启此项。 |
| **WFN File Size threshold (MB)** | 默认 **10 MB**，使用十进制 MB。远程 Multiwfn 可用时，严格小于阈值的受支持文本输入可下载到设备计算；修改后影响后续打开。 |
| **Grid Points per Axis** | 默认 **120**，范围 **16–360**。该值的立方表示名义总点数预算；实际 X/Y/Z 点数按分子形状、相同间距分配，端点取整后总点数可能略高于预算。 |

Local 输入，以及没有 Multiwfn 时的受支持远程文本输入，不受上述大小阈值限制。远程 CHK/GBW 始终需要 Multiwfn 和配置好的转换程序。Multiwfn 可用时，较大或二进制输入先提取并显示结构，再尝试转换为 MWFN；转换结果小于阈值且兼容时采用本地计算，否则保留 Remote Multiwfn。已经较大的 MWFN 不会反复转换；仍有效的当前本地快照可复用。

提高网格设置可细化轨道采样，同时增加计算、内存、存储及 CUBE 导出开销。**Render Quality** 控制从采样网格提取表面的质量，是另一项设置。本地网格在分子与基函数中心包围盒每侧增加 6 Bohr；非常弥散或 Rydberg 轨道可能超出此范围。提高点数只细化间距，不扩大这段留边。

轨道侧栏已打开时修改网格，Magpie 会优先重算当前轨道，再准备前线轨道窗口。旧表面保留到新结果就绪；轨道选择、等值面数值、透明度及 Render Quality 均保留。本地 MO 实际计算期间，Iso Value 滑块暂不接受调整，完成后恢复。

已计算网格使用有容量上限的 RAM 缓存和临时磁盘存储。本地轨道缓存与远程分析缓存各有 3 GB 磁盘额度，旧条目可能被清理并在需要时重算。这些额度不是 App 总内存上限，也不是永久保存；需要保留的结果应主动分享保存。

### 11.4. 分享轨道 CUBE

选中轨道后，使用 **Molecular Orbitals 侧栏中的 CUBE 分享按钮**，在系统分享界面选择存储到文件、AirDrop 或兼容 App。文件名为 `<波函数名>_<原始轨道索引>.cub`，不同自旋通道保留不同的源轨道索引。

本地 GPU 结果写成标准 CUBE；远程结果复用生成的 CUBE。分子轨道不再提供独立的 Save to Local 按钮。要在 Magpie 中保留导出的轨道，可先通过系统界面保存，再将 CUBE 导入 Local。已保存的 CUBE 无需原波函数或服务器连接即可重新打开。

## 12. 终端与交互式 Multiwfn

### 12.1. Terminal

连接 SSH 后，从工作区顶部打开 **Terminal**。终端从当前远程目录启动，可运行命令、提交计算和查看服务器输出。使用完毕点击面板的 × 关闭，再刷新文件列表查看新文件。

可用鼠标或触控板拖选终端文本，再使用右键菜单或 **Command–C** 复制。**Ctrl–C** 用于中断前台命令，不是复制；**Esc** 可传给 vi 等终端程序。新输出到来时仍保留文本选择。

鼠标滚轮与触控板双指滚动可浏览普通 shell 历史。在 vi 等全屏终端程序中，滚动按该程序支持的鼠标或方向键方式传入。

锁屏后的连接行为与重连方式见[切换 App、锁屏与重新连接](#34-切换-app锁屏与重新连接)。

### 12.2. 交互式 Multiwfn

选择远程分析文件，从顶部打开 **Multiwfn**。面板显示程序的终端输出，并为识别到的菜单选项提供快捷按钮。

点击编号选项，或直接在终端输入响应，按 Multiwfn 菜单继续操作。重启按钮针对所选文件重新启动分析。使用程序的退出命令或关闭面板结束本次分析，已准备的环境保留到服务器断开。

Remote Multiwfn 轨道计算、Quick ESP 和交互式 Multiwfn 共用运行环境，结束或关闭当前分析后再启动另一项。普通 Terminal 使用独立会话。

## 13. 设置

| 分区 | 设置 | 用途 |
| --- | --- | --- |
| Molecule Viewer | Viewer Background | 画布背景颜色 |
| Molecule Viewer | Lighting Intensity | 主光强度 |
| Molecule Viewer | Fill Light | 阴影区域的补光 |
| Molecule Viewer | Show Hydrogen Bonds | 以虚线显示氢键，默认开启 |
| Molecule Viewer | Dynamic Bonds | 轨迹和振动播放时更新连接及键级，默认关闭 |
| Molecule Viewer | Atom & Bond Material | 为原子和键选择 Constant、Lambert、Satin、Glossy 或 Toon，默认 Lambert |
| Molecule Viewer | Surface Material | 从上述五种材质中独立选择表面材质，默认 Lambert |
| Molecule Viewer | Loop Trajectory Playback | 轨迹循环播放 |
| Geometry Editor | Force Field | 选择 UFF 或 MMFF94s |
| Geometry Editor | Freeze Selected Atoms | 在下一轮优化中固定所选原子 |
| File Browser | Show Hidden Files | 显示名称以点开头的文件和文件夹 |
| Analysis | GPU-Accelerated Orbitals (Beta) | 使用设备 GPU 计算支持的分子轨道，默认开启 |
| Analysis | WFN File Size threshold (MB) | 远程文件选择计算方式的阈值，默认 10 MB，详见第 11.3 节 |
| Analysis | Grid Points per Axis | 本地轨道网格设置，默认 120，范围 16–360；实际各轴点数按分子形状分配 |
| Analysis | Orbital Energy Unit | 选择 a.u. 或 eV |

Constant 为带可见轮廓描边的平坦着色，Lambert 为漫反射光照，Satin 提供柔和高光，Glossy 提供更明显的高光，Toon 使用分层明暗效果。原子与键、表面的材质分别保存；更新 App 后沿用已有设置。

About 显示 App 版本；Credits 和 Open Source Software 列出使用的科学软件、库及许可信息，其中 Jmol 是部分元素配色的参考来源。

## 14. 常见问题

### 14.1. 生成的文件保存在哪里？

Generate 保存到文件浏览器当前目录。本地操作到 Local 中查找，远程操作刷新服务器目录。CUBE 的 Save / Save Both 使用保存时选定的 Local 文件夹。轨道 CUBE 分享以及 PNG、3D 导出使用系统分享界面中选定的目标。

### 14.2. 怎样保留编辑后的结构？

停止编辑前使用 Generate。保留键级选择 MOL2，只保存坐标选择 XYZ。如果需要修改原始输入文本，而非生成新的几何文件，使用 Open as Text。

### 14.3. 为什么没有 DCD 按钮？

先打开单帧参考 XYZ，再显示 Results，DCD 附加按钮会出现在该结构的底栏。将 DCD 放在同一目录。

### 14.4. 为什么没有振动、光谱或完整扫描点？

打开包含这些结果的主计算输出。坐标文件只提供结构，不包含频率或激发态数据。ORCA IRC 和扫描还应将配套文件放在同一目录，刷新后重新打开输出。

### 14.5. 波函数为什么打不开？

在 Local 中，开启 **GPU-Accelerated Orbitals (Beta)**，并使用支持的 `.mwfn`、`.fchk` / `.fch`、`.molden`、`.wfn` 或 `.wfx`。本地 CHK、GBW 是不能直接解析的二进制格式。远程 CHK/GBW 及其他不支持的输入需要 Multiwfn；检查 `formchk` 或 `orca_2mkl` 路径、源目录写入权限及预热环境。集群分配到期后重新连接。不支持的本地基组或波函数语义需要先转换，或使用支持的远程流程。

### 14.6. 力场优化报错后应调整什么？

查看画布上的元素、键和氢原子，修正错误连接或键级后重试。过渡金属配位结构使用 UFF。MMFF94s 可处理已识别的芳香和共振结构；孤立的通用 Partial Double 键应先明确其化学键型。

### 14.7. 表面为空，或颜色不合预期？

表面为空时降低 Iso Value。配对表面检查两份 CUBE 的选择顺序。ESP 可点击 Auto 适配当前表面，或恢复比较时使用的统一数值范围。

### 14.8. 文件太大，无法导入？

单个 `.cub` / `.cube` 文件支持最高 **2 GiB**；其他导入文件和整棵文件夹仍为 **512 MiB**，文件夹传输不跟随符号链接。CUBE 每个文件支持一个标量数据集，最多 **64,000,000 个网格点**。大型表面仍受设备可用内存限制；必要时降低本地轨道网格设置、重新生成较粗的 CUBE，或导出较短轨迹。

### 14.9. 反馈问题

通过仓库的 [Issues 页面](https://github.com/RowenaZireael/Magpie-privacy/issues) 反馈，附上 Magpie 版本、设备与系统版本、文件类型、复现步骤和错误信息。提供小型示例文件或截图有助于复现。

### 14.10. 为什么锁屏后 SSH 断开了？

后台执行时间由系统临时提供。返回 Magpie 后等待连接检查，若提示连接失效，请手动重连。保留的终端历史不代表旧 shell 仍在运行。详见[第 3.4 节](#34-切换-app锁屏与重新连接)。

### 14.11. 为什么 GOAT 结果打不开？

打开最终 GOAT 输出，并将匹配的 `.finalensemble.xyz` 放在旁边。确认构象数量、元素顺序和能量来自同一次计算，不使用优化轨迹或中间构象集合代替。详见[第 8.6 节](#86-goat-构象集合)。

### 14.12. 为什么 Export image 不可用？

停止自动旋转、轨迹播放和振动播放，等待当前导出或分享界面结束，再使用 Export image。

### 14.13. 为什么没有 Quick ESP，或没有列出 LUMO？

即使分子轨道使用本地 GPU，Quick ESP 仍需要远程 Multiwfn。WFN/WFX 可能只包含占据轨道；Magpie 只列出文件中实际存在的轨道，不会补造缺失的虚轨道或 LUMO。


