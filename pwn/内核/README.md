# pwn/内核 —— 目录说明与共享文件去重标注

本目录下 5 个题目（`001.ironclad`、`002.D3CTF_d3kbus`、`003.D3CTF_d3kbus-revenge`、`004.D3CTF_d3kheap2pro`、`005.D3CTF_d3kheap2pro-revenge`）中，`002`–`005` 四个 D3CTF 内核题目共享同一份内核镜像与启动文件。

## 内容完全相同的 5 类文件（4 份拷贝）

以下 5 个文件在 `002`、`003`、`004`、`005` 四个目录里的内容完全相同（blob SHA 一致，2026-11-29 核对）：

| 文件 | 大小 | blob SHA |
| --- | --- | --- |
| `bzImage` | 23,941,120 字节 | `5f668833eb11ad2499bc9572dce8ebceb1ee0f6e` |
| `kernel_config` | 363,667 字节 | `3ba65dcabef907c61fcfe78b7ab69ec363377d30` |
| `flag` | 29 字节 | `20623af19810edad827f435231180e9cd0ab8ac5` |
| `Makefile` | 278 字节 | `5b17ea18ac36ba72a9754d9864bdeab8a23d4593` |
| `run.sh` | 1,403 字节 | `016fa1dda08d795a9877d5bef78d36e51422990e` |

合计每目录 24,306,497 字节，4 份共 97,225,988 字节；其中仅 `bzImage` 一项 4 份就占 95,764,480 字节（约 95.8 MB / 91.3 MiB）。3 份冗余拷贝共约 72,919,491 字节（约 69.5 MiB）。

## 不相同的文件

- 各目录的 `rootfs.qcow2` 均不相同（`003` 为 15,400,960 字节，`005` 为 14,090,240 字节）；是否内含各自的 `.ko` 模块未经验证。
- `.ko` 模块各不相同：`002` 有原版 `d3kbus.ko` + `d3kheap2.ko`（另有与 `d3kheap2.ko` 内容相同的 `d3kheap2_full.ko`，见下）；`004` 有原版 `d3kheap2pro.ko`；`003` 与 `005` 缺 revenge 变体所需的 patched `.ko`（见各自目录的 `README.md`）。

## 去重方案（待用户决定，本轮只标注、不删除、不动历史）

- 方案 A：启用 Git LFS 存放 `bzImage`（及 `rootfs.qcow2`），四个目录引用同一 LFS 对象。
- 方案 B：只保留一份共享 `bzImage` / `kernel_config` / `Makefile` / `run.sh`（如放在 `pwn/内核/shared/`），其余目录改为相对引用或说明。
- 方案 C：保持现状（4 份拷贝），接受约 69.5 MiB 的冗余。

三种方案都涉及历史改写或文件删除/移动，需用户决定后另行执行。本轮未删除、未移动任何文件。

## 各目录脚本说明

- `002`、`004` 各有一对 `exploit.c` + `exploit.py`（`exploit.py` 是编译 / 运行驱动），见各自目录的 `README.md`。
- `003`、`005` 同样各有一对 `exploit.c` + `exploit.py`，但缺 patched `.ko`，见各自目录的 `README.md`。
- `001.ironclad` 只有骨架 `exploit.c`（见文件头注释），无 `exploit.py`；题解在 `pwn/内核/001.ironclad/题解.md`。
