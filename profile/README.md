# Charlotte Linux

面向海思麒麟 9000C（SoC 代号 `charlotte` / Maleoon 910 GPU）PC 设备的非官方主线 Linux 社区移植项目。

主要目标是在不外接独立显卡的前提下，让各类麒麟 9000C 设备（台式机、笔记本等；当前实测机型：华为擎云 W515x-B016 / 主板 `SP1PANGUXM`）能够直接运行现代主线 LTS 内核与桌面 Linux 发行版。

## 仓库一览

| 仓库 | 说明 |
| :--- | :--- |
| [linux-kirin9000c-lts](https://github.com/charlotte-linux/linux-kirin9000c-lts) | Linux 6.18 LTS 主线内核补丁集、设备树、Kconfig 片段与构建脚本 |
| [kirin9000c-hvgr-dkms](https://github.com/charlotte-linux/kirin9000c-hvgr-dkms) | Maleoon 910（`hvgr_v200`）独立 GPU 内核模块，含 B250 Vulkan 队列 ABI 与 `devfreq` 调频 |
| [kirin9000c-boot-harness](https://github.com/charlotte-linux/kirin9000c-boot-harness) | 无串口单次安全 GRUB 试启动、自动诊断抓取与 IRQ / UFS 调优脚本 |
| [maleoon910-wayland-compat](https://github.com/charlotte-linux/maleoon910-wayland-compat) | Maleoon 910 原生 GLVND EGL、Mesa GBM 后端、零拷贝 Wayland 桥接与 Flatpak GL 扩展 |
| [kirin9000c-linux-audio](https://github.com/charlotte-linux/kirin9000c-linux-audio) | PipeWire / PulseAudio 全发行版音频路由与热插拔修复配置 |

## 声明

- 本组织及名下项目均为独立开源社区维护，与华为技术有限公司、海思及麒麟软件无官方关联。
- 所有仓库均不含任何专有闭源固件或用户态驱动二进制，请按文档从合法拥有的设备原厂分区本地提取。
