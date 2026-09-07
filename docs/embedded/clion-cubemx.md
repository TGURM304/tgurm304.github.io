---
title: CLion + STM32CubeMX 环境配置
description: 在 Windows 下搭建 STM32 开发环境，使用 CLion、STM32CubeMX、STM32CubeCLT 和 OpenOCD 完成工程创建、编译与烧录。
---

# CLion + STM32CubeMX 环境配置

本教程以 **Windows 和 STM32F103C8T6** 为例，介绍如何安装开发工具、生成 CMake 工程，并在 CLion 中编译和烧录程序。使用其他芯片时，需要相应调整芯片型号、固件包和 OpenOCD 目标配置。

本文默认使用 **OpenOCD**，适用于 DAPLink / CMSIS-DAP，也可搭配 ST-Link。

!!! note "阅读前的准备"

    请先熟悉解压文件、安装软件、查看文件路径和选择文件夹等基本操作。文中的安装路径都是示例，请替换为自己电脑上的实际路径。

    截图中的安装包版本为 CLion 2026.2.2、STM32CubeMX 6.18.1 和 STM32CubeCLT 1.22.0，仅供界面和路径对照，不是最低版本要求。不同版本的菜单名称和目录结构可能有所变化。

## 1. 准备软件与硬件

### 软件清单

本教程所需的安装包、OpenOCD 工具包和 `.cfg` 配置文件均可在**招新群的群文件**中找到，建议优先从群文件下载。下表同时提供软件官网入口。

| 软件或文件 | 用途 | 获取方式 |
| --- | --- | --- |
| CLion | 编辑代码、管理 CMake 工程、调用烧录与调试工具 | [JetBrains 官网](https://www.jetbrains.com/clion/download/) |
| STM32CubeMX | 配置芯片与外设，生成初始化代码和 CMake 工程 | [ST 官网](https://www.st.com/en/development-tools/stm32cubemx.html) |
| STM32CubeCLT | 提供 ARM GCC 编译器、Ninja 等命令行工具 | [ST 官网](https://www.st.com/en/development-tools/stm32cubeclt.html) |
| OpenOCD 的 Windows 可执行发行包 | 通过调试器连接芯片，烧录和调试程序 | 从招新群群文件下载 TI 编译、支持 MSPM0 的版本 |
| OpenOCD `.cfg` 配置文件 | 指定调试器类型、通信接口和目标芯片 | 招新群群文件 |

OpenOCD 需要单独准备，不要因为安装了 CubeCLT 就假定已经安装 OpenOCD。解压后应能找到 `bin/openocd.exe`，并保留发行包中的脚本目录。

开始配置烧录前，请从招新群群文件下载 OpenOCD 和与调试器匹配的 `.cfg` 文件；需要自行编写配置时，可参考第 6 节。

??? info "安装包截图"

    ![CLion、STM32CubeCLT 与 STM32CubeMX 安装包](assets/clion-cubemx/image1.webp)

### 硬件清单

- 搭载 STM32F103C8T6 的开发板。
- DAPLink（CMSIS-DAP）或 ST-Link 调试器，本文以 DAPLink 为例。
- 支持数据传输的 USB 线，以及连接 SWD 接口所需的导线。

没有开发板或调试器时，可以先完成安装、生成工程和编译；烧录需要连接硬件后验证。

## 2. 安装软件

### 2.1 安装 STM32CubeCLT

1. 解压 CubeCLT 安装包，运行其中的安装程序。
2. 按安装向导完成安装。如果出现 ST 设备驱动安装提示，确认发布者和来源后安装。
3. 记录实际安装目录，后续需要将其中的编译器 `bin` 目录加入环境变量。

本文使用以下目录作为示例：

```text
C:\ST\STM32CubeCLT_1.22.0
```

??? info "CubeCLT 安装与目录截图"

    ![STM32CubeCLT 安装向导](assets/clion-cubemx/image2.webp)

    ![在资源管理器中查看 CubeCLT 安装位置](assets/clion-cubemx/image3.webp)

### 2.2 安装 STM32CubeMX

1. 解压 CubeMX 安装包，运行安装程序。
2. 建议直接选择 **Install for all users**，按提示授予管理员权限后安装。
3. 按向导完成安装，并确认可以启动 CubeMX。

![CubeMX 安装范围选择](assets/clion-cubemx/image4.webp)

### 2.3 安装 CLion

运行 CLion 安装程序，按向导完成安装。桌面快捷方式、添加 `bin` 到 `PATH`、添加“将文件夹打开为项目”右键菜单均可按需勾选；它们用于方便启动，不决定 ARM 编译器是否配置成功。

首次启动时，选择界面语言，并按当前版本要求完成账户和许可证设置。

??? info "CLion 安装与首次启动截图"

    ![CLion 安装向导](assets/clion-cubemx/image5.webp)

    ![CLion 快捷方式、PATH 与右键菜单安装选项](assets/clion-cubemx/image6.webp)

    ![CLion 首次启动时选择语言和区域](assets/clion-cubemx/image9.webp)

### 2.4 整理 OpenOCD 和配置文件

从招新群群文件下载 **TI 编译、支持 MSPM0 的 OpenOCD Windows 版本**，解压到固定位置。可以放在 CubeCLT 目录下，也可以使用独立目录，只要后续填写的路径一致即可。开发 STM32 时，仍需选择与 STM32 芯片匹配的 `.cfg` 文件。

关键文件路径示例：

```text
C:\ST\STM32CubeCLT_1.22.0\
    Ninja\bin\ninja.exe
    GNU-tools-for-STM32\bin\arm-none-eabi-gcc.exe
    GNU-tools-for-STM32\bin\arm-none-eabi-g++.exe
    openocd\bin\openocd.exe
```

将从招新群群文件下载的 `.cfg` 文件放在固定位置并记下路径。不要只复制 `openocd.exe`，否则可能因缺少配套脚本而无法启动。

??? info "OpenOCD 与配置文件存放位置"

    ![将解压后的 OpenOCD 目录放在 CubeCLT 目录下](assets/clion-cubemx/image7.webp)

    ![在同一目录中放置 OpenOCD 配置文件](assets/clion-cubemx/image8.webp)

## 3. 设置环境变量与 OpenOCD 路径

### 3.1 将编译器 bin 加入 PATH

打开 Windows 的 **编辑账户的环境变量**，在用户变量 `Path` 中新增 CubeCLT 的编译器 `bin` 目录，例如：

```text
C:\ST\STM32CubeCLT_1.22.0\GNU-tools-for-STM32\bin
```

保留 `Path` 中已有的其他条目。保存后重新启动 CLion，并打开新的 PowerShell 窗口执行：

```powershell
where.exe arm-none-eabi-gcc
arm-none-eabi-gcc --version
```

确认输出指向所选 CubeCLT 中的编译器，并能显示版本号。如果存在多个 ARM 工具链，检查路径顺序，避免命令行与 CLion 使用不同版本。这个设置也能让 CubeMX 生成的 CMake 工具链文件按名称找到编译器。

### 3.2 指定 OpenOCD

打开 **设置 → 构建、执行、部署 → 嵌入式开发**（Embedded Development），将 **OpenOCD 位置**设置为实际的可执行文件，例如：

```text
C:\ST\STM32CubeCLT_1.22.0\openocd\bin\openocd.exe
```

![CLion 嵌入式开发设置中的 OpenOCD 路径](assets/clion-cubemx/image14.webp)

如果找不到 STM32CubeMX 项目类型、嵌入式开发设置或 OpenOCD 运行配置，请在 **设置 → 插件**中检查当前 CLion 版本所需的 STM32CubeMX / OpenOCD 支持是否已启用；不同版本可能将相关功能合并或拆分提供。

## 4. 使用 CubeMX 创建工程

### 4.1 启动 CubeMX 并选择芯片

1. 回到 CLion 欢迎页，点击 **新建项目**。
2. 选择 **STM32CubeMX** 项目类型，确认 STM32CubeMX 的安装位置。
3. 点击 **启动 STM32CubeMX**。如果 CLion 无法启动它，也可以直接打开已安装的 CubeMX，生成工程后再用 CLion 打开。
4. 在 CubeMX 首页点击 **ACCESS TO MCU SELECTOR**。
5. 搜索 `STM32F103C8T6`，确认封装和型号后创建工程。

??? info "从 CLion 启动 CubeMX"

    ![CLion 欢迎页的新建项目入口](assets/clion-cubemx/image15.webp)

    ![新建 STM32CubeMX 项目并选择 CubeMX 路径](assets/clion-cubemx/image16.webp)

![CubeMX 首页的 MCU Selector 入口](assets/clion-cubemx/image17.webp)

![在 MCU Selector 中搜索并选择 STM32F103C8T6](assets/clion-cubemx/image18.webp)

!!! warning "遇到弹窗时先看错误内容"

    若出现错误弹窗，先阅读提示。若关闭提示后仍能正常搜索并创建工程，可以继续；若列表无法加载或工程无法创建，应根据提示检查网络、软件安装或数据包状态。

### 4.2 启用 SWD 调试接口

在 **Pinout & Configuration → System Core → SYS** 中，将 **Debug** 设置为 **Serial Wire**，为后续通过 SWD 连接芯片保留接口。

![在 SYS 设置中将 Debug 配置为 Serial Wire](assets/clion-cubemx/image19.webp)

本教程先验证最小工程的编译与烧录，不展开外设和时钟树配置。后续使用串口、定时器等外设前，需要按实际板卡的时钟源和频率配置 **Clock Configuration**，不要直接套用其他板卡的参数。

### 4.3 设置工程名称和生成方式

切换到 **Project Manager → Project**，设置以下字段：

| 字段 | 设置说明 |
| --- | --- |
| Project Name | 工程名称，例如 `project1`；使用英文字母、数字和下划线，避免生成的 `.ioc` 文件名包含空格、中文或特殊字符 |
| Project Location | 工程存放位置，建议选择简短、无中文和空格的路径，例如 `D:\STM32Projects` |
| Toolchain / IDE | 选择 **CMake** |
| Default Compiler/Linker | 若当前版本显示此项，选择 **GCC** |

![CubeMX 中设置工程名称、保存位置和 CMake 生成方式](assets/clion-cubemx/image20.webp)

确认后点击 **GENERATE CODE**。生成完成后，从 **Toolchain Folder Location（工具链文件夹位置）**复制实际工程路径，下一步将它填入 CLion。这个字段指向生成的工程，不是 CubeCLT 的安装目录；CubeMX 可能在 Project Location 内再创建同名子目录，最终应以**包含 `CMakeLists.txt` 的目录**为准。

### 4.4 安装固件包并生成代码

首次为 STM32F1 系列生成代码时，CubeMX 可能提示缺少对应的 **STM32Cube MCU 固件包**。

1. 按提示下载所需的 STM32F1 固件包。
2. 若提示登录 ST 账户，完成注册或登录。
3. 阅读并接受许可协议后安装。
4. 等待代码生成；如果安装后没有自动继续，再次点击 **GENERATE CODE**。
5. 出现生成成功提示后，点击 **Open Folder** 查看工程目录。

??? info "固件包下载与许可协议"

    ![CubeMX 提示下载缺失的 STM32F1 固件包](assets/clion-cubemx/image21.webp)

    ![STM32CubeF1 固件包许可协议](assets/clion-cubemx/image22.webp)

![CubeMX 代码生成成功提示](assets/clion-cubemx/image23.webp)

## 5. 在 CLion 中打开并编译

### 5.1 打开生成的工程

1. 复制 CubeMX 的 **Toolchain Folder Location** 路径。
2. 回到 CLion 的 STM32CubeMX 新建项目窗口，将路径粘贴到顶部的 **位置（Location）**字段，点击 **继续（Proceed）**。如果已经关闭向导，也可以通过 **文件 → 打开**选择该工程目录。
3. 对自己刚生成的工程选择 **信任项目**。

也可以选择 `.ioc` 文件并点击 **作为项目打开（Open as Project）**。本文使用生成后的工程目录，便于检查 CMake 文件是否齐全。

![CubeMX 生成的工程目录](assets/clion-cubemx/image24.webp)

??? info "在 CLion 中选择并信任工程"

    ![在 CLion 的 STM32CubeMX 向导中填写生成后的工程位置](assets/clion-cubemx/image25.webp)

    ![选择实际生成的工程文件夹](assets/clion-cubemx/image26.webp)

    ![CLion 打开工程前的信任提示](assets/clion-cubemx/image27.webp)

### 5.2 启用 CubeMX 生成的 CMake 预设

在 **打开项目向导（Open Project Wizard）**中：

1. 从列表中移除 CLion 默认创建的 **Debug** 配置。
2. 选择由工程预设生成的 **Debug - Debug** 配置。
3. 点击 **Enable（启用）**，再点击 **确定**。

如果没有出现向导，在 **设置 → 构建、执行、部署 → CMake** 中完成相同配置。

!!! warning "默认 Debug 与工程预设不是同一项"

    `Debug - Debug` 的实际显示名称可能随版本或工程变化。确认它来自工程的 `CMakePresets.json`，并使用 CubeMX 生成的交叉编译工具链设置；不要仅凭名称中有 `Debug` 就选中 CLion 的默认配置。

    如果找不到预设，先确认打开的是正确目录，并检查 CubeMX 是否按 **CMake** 方式成功生成了工程。

### 5.3 构建并检查结果

等待 CMake 加载完成，执行 **构建项目**（Build Project）。确认输出显示 `Build finished` 或相应成功提示，且没有编译、链接错误。

**本步完成标准：** CMake 配置成功，构建没有报错，并生成对应的 ELF 固件文件。能打开源码或出现语法高亮，并不代表已经编译成功。

!!! note "生成代码后的修改位置"

    修改 CubeMX 生成的 C 文件时，将自己的代码放在 `USER CODE BEGIN` 与 `USER CODE END` 标记之间，以便再次生成代码时保留。独立功能可放在工程的源文件和头文件目录中，例如 `Core/Src` 与 `Core/Inc`；新增文件后，还需确认源文件和头文件搜索路径已加入 CMake 构建目标。

## 6. 配置 OpenOCD 烧录

!!! tip "使用 ST-Link 时的可选方式"

    新版 CLion 创建 STM32CubeMX 项目时，可自动配置运行/调试配置与 ST-LINK 调试服务器。使用 ST-Link 时，可直接使用这些默认配置；服务器工具由 STM32CubeCLT 提供。从 CLion 2026.2 起，相关设置位于 **设置 → 构建、执行、部署 → 调试器 → 调试配置文件**。本文继续以 **OpenOCD 下载并运行**为默认流程，DAPLink 不能使用 ST-LINK 服务器。

### 6.1 准备与硬件匹配的配置文件

OpenOCD 的配置需要同时匹配**调试器**和**目标芯片**。使用招新群群文件中的配置时，检查其中的接口和目标设置，按实际使用的 DAPLink 或 ST-Link 选择，不能只看扩展名。

如果没有现成文件，可以在工程根目录新建 `openocd.cfg`，根据调试器选择下面的一份内容。这是针对 STM32F103C8T6 的补充示例，要求 OpenOCD 发行包中含有引用的脚本。

=== "DAPLink / CMSIS-DAP"

    ```tcl
    source [find interface/cmsis-dap.cfg]
    transport select swd
    source [find target/stm32f1x.cfg]
    adapter speed 1000
    ```

=== "ST-Link"

    ```tcl
    source [find interface/stlink.cfg]
    transport select hla_swd
    source [find target/stm32f1x.cfg]
    adapter speed 1000
    ```

!!! note "OpenOCD 版本差异"

    上述 ST-Link 示例使用 `interface/stlink.cfg` 的 HLA 接口。若发行包使用其他 ST-Link 驱动脚本，应按该脚本支持的 transport 配置，不能混用 `hla_swd`、`swd` 或 `dapdirect_swd`。如果提示找不到脚本，请先检查发行包是否完整，以及 OpenOCD 的脚本搜索路径。

### 6.2 配置 OpenOCD 下载并运行

1. 点击 CLion 右上角运行配置旁的菜单，选择 **编辑配置**（Edit Configurations）。
2. 如果列表中已有 **OpenOCD 下载并运行**（OpenOCD Download & Run），直接编辑；否则点击 **+**添加此类型。确认选中的是 OpenOCD 配置，而不是自动生成的 ST-LINK 或普通 CMake 运行配置。
3. 按下表填写配置，保存后在右上角选中它。

| 字段 | 设置说明 |
| --- | --- |
| 名称 | 自定义，例如 `project1 OpenOCD` |
| 目标（Target） | 当前工程的 CMake 构建目标，例如 `project1` |
| 可执行的二进制文件（Executable） | 选择该目标对应的固件；若手动选文件，应选择本次构建生成的 ELF 文件 |
| 面板配置文件（Board config file） | 选择与硬件匹配的 `.cfg` 文件，例如工程中的 `openocd.cfg` |
| GDB / Telnet 端口 | 通常保留默认的 `3333` / `4444`，确保未被其他进程占用 |
| 下载（Download） | 首次验证可选 **始终（Always）**；日常使用可选 **如果已更新（If updated）**，需要烧录时不要选 **从不（Never）** |
| 重置（Reset） | 希望烧录后直接运行时选择 **运行（Run）**；其他选项按调试需要设置，不必照抄截图中的 **初始化（Init）** |
| 执行前（Before launch） | 保留 **构建**，让烧录使用最新编译结果 |

对于 OpenOCD 已支持的标准开发板，也可以点击板配置字段右侧的 **辅助（Assist）**选择配置。需要修改时，点击 **复制到项目并使用（Copy to Project & Use）**，再编辑工程内的副本。标准配置仍须与实际开发板和调试器匹配。

![打开 CLion 运行配置菜单](assets/clion-cubemx/image28.webp)

![OpenOCD 下载并运行配置中的目标与固件选项](assets/clion-cubemx/image30.webp)

??? info "运行配置与配置文件选择截图"

    ![CLion 运行与调试配置窗口](assets/clion-cubemx/image29.webp)

    ![选择与调试器匹配的 OpenOCD cfg 文件](assets/clion-cubemx/image31.webp)

若还需要断点调试，在 OpenOCD 运行配置的 **调试器（Debugger）**字段中选择支持 ARM 的 GDB，例如 CubeCLT 中的 `GNU-tools-for-STM32/bin/arm-none-eabi-gdb.exe`。若当前界面要求选择调试配置文件，则在 **设置 → 构建、执行、部署 → 调试器 → 调试配置文件**中检查所用调试器。工具链页面显示了 GDB，并不代表 OpenOCD 配置已经使用正确的 ARM 调试器。

### 6.3 连接开发板并烧录

1. 按开发板和调试器的引脚说明，连接 **SWDIO、SWCLK 和 GND**。正常烧录一般不需要连接 **NRST**；只有需要硬件复位或在复位状态下连接芯片等特殊情况时，才按板卡说明连接并配置 NRST。
2. 按板卡说明为开发板供电。需要目标电压参考的调试器，还应连接对应参考引脚；不要把电压参考引脚默认当作电源输出。
3. 将调试器通过 USB 连接电脑，确认系统能够识别设备。
4. 在 CLion 中选择刚创建的 OpenOCD 配置，点击 **运行**，观察构建与 OpenOCD 日志。

**本步完成标准：** 构建成功，OpenOCD 能识别调试器与目标芯片，日志显示固件写入完成；如果启用了校验，还应确认校验通过。是否复位后立即运行取决于运行配置中的复位选项，可按需设置为运行或手动复位开发板。

!!! warning "未找到调试器时，烧录尚未成功"

    下图展示了未连接调试器时的 `unable to find a matching…` 错误。这表示 OpenOCD 没有找到匹配设备。连接硬件后，需要重新运行并检查日志。

![未连接调试器时 OpenOCD 报错示例](assets/clion-cubemx/image32.webp)

### 6.4 验证断点调试

烧录成功后，在 `main` 函数中会执行到的代码行设置断点，保持选中同一个 OpenOCD 配置，点击 **调试（Debug）**。CLion 会按配置下载固件、复位芯片并连接远程调试器；确认程序能停在断点处，再尝试单步执行和查看变量。

**运行（Run）**用于下载并按配置复位，**调试（Debug）**还会连接调试器。使用 OpenOCD 时，应检查 OpenOCD / GDB 日志和断点状态。

## 7. 常见问题

| 现象 | 优先检查 |
| --- | --- |
| CMake 提示找不到 `arm-none-eabi-gcc` | CubeCLT 的 `GNU-tools-for-STM32/bin` 是否已加入 `Path`；修改后是否重启 CLion；新终端能否执行版本检查命令 |
| CubeMX 没有 CMake 选项 | 当前版本或工程是否支持 CMake 生成；必要时升级到支持该选项的 CubeMX 版本 |
| CubeMX 无法下载固件包 | 网络连接、ST 账户登录状态、下载提示以及本地固件包安装状态 |
| CLion 打开后没有构建目标 | 是否打开了包含 `CMakeLists.txt` 的目录；CMake 加载是否报错 |
| 使用默认 Debug 后配置或链接失败 | 是否移除了 CLion 默认 Debug，并启用 CubeMX 预设生成的 `Debug - Debug` 配置 |
| OpenOCD 提示找不到 `.cfg` 或引用的脚本 | 文件路径、发行包完整性及脚本搜索路径；必要时通过 OpenOCD 的 `-s` 参数指定实际脚本目录 |
| `unable to find a matching…` 或找不到 CMSIS-DAP / ST-Link | 调试器是否接入、USB 线是否支持数据、驱动是否正常、配置文件是否选对接口 |
| 找到了调试器，但连接目标失败 | 开发板供电、共地、SWDIO / SWCLK 接线、目标芯片配置与 SWD 通信速率 |
| 烧录后看不到现象 | 当前最小工程可能没有 LED 等可见输出；先检查烧录日志，再确认复位方式和应用代码 |

排查时先看日志中的第一条实际错误，修正后重新构建或运行，避免同时修改多个不相关设置。

## 8. 完成检查

- CLion、CubeMX、CubeCLT 均已安装，OpenOCD 可执行文件位置已确认。
- 新终端能执行 `arm-none-eabi-gcc --version`，且路径与所选 CubeCLT 一致。
- CubeMX 已选择正确芯片，启用 Serial Wire，并生成 CMake 工程。
- 已启用 CubeMX 生成的 CMake 预设，而不是 CLion 默认 Debug。
- CLion 能完成构建并生成 ELF 固件。
- OpenOCD 配置匹配调试器和芯片，连接硬件后烧录成功。

若仍无法解决问题，请向群内电控组管理员提供**软件版本、芯片型号、调试器型号、操作步骤以及完整错误日志或截图**。需要现场协助时，可携带笔记本、开发板和调试器前往控制科学与工程学院 **4D521 实验室**；建议先在群内确认是否有人。

## 参考文档

- [JetBrains：STM32CubeMX 项目](https://www.jetbrains.com.cn/help/clion/embedded-stm32.html)：创建与打开工程、CMake 预设、构建和 ST-LINK 默认调试流程。
- [JetBrains：OpenOCD 支持](https://www.jetbrains.com.cn/help/clion/openocd-support.html)：Windows 工具链要求、OpenOCD 配置、板配置助手及运行/调试行为。
- [JetBrains：调试服务器](https://www.jetbrains.com.cn/help/clion/debug-servers.html)：CLion 2026.2 调试配置文件入口与服务器设置。

开发板接线及 OpenOCD `.cfg` 示例需结合实际硬件验证。
