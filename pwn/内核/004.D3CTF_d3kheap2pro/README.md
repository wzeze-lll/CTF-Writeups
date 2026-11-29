# D3CTF d3kheap2pro —— 脚本说明

本目录无题解；脚本共 2 个，是一对利用入口。

## 最终解法

- `exploit.c`（572 行）：C 利用本体。与 `d3kheap2` 同一漏洞（refcount 初值 2，可 double-free）；"pro" 版只是模块名不同且无 EDIT/SHOW 功能（均返回未实现提示），利用不依赖 EDIT/SHOW。手法与 `002` 相同：cross-cache（专用 cache → buddy → kmalloc-cg → pipe_buffer）拿任意读写后提权。文件头注释写明了这一点。
- `exploit.py`（283 行）：`exploit.c` 的编译 / 运行驱动：默认 `compile`，另有 `run`（编译 + QEMU 运行）、`initramfs`（仅生成 cpio）模式；内含一份 C 利用源码字符串 `C_EXPLOIT_CODE`。

两者配合使用，不存在其他解法脚本。是否实际跑通过未验证（本轮未在 VM/QEMU 中运行）。

## 其他文件

- `d3kheap2pro.ko`：原版挑战模块（设备 `/proc/d3kheap2pro`）。
- `bzImage`、`flag`、`Makefile`、`kernel_config`、`run.sh`：与 `002`、`003`、`005` 三个目录内容完全相同（见 `pwn/内核/README.md` 去重标注）。
