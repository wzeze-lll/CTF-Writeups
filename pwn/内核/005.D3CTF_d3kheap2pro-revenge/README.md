# D3CTF d3kheap2pro-revenge —— 附件缺失说明

## 缺失内容

本目录没有 `.ko` 模块文件。`exploit.c` 开头注释写明，本题针对的是 **patched d3kheap2pro.ko**，设备为 `/proc/d3kheap2pro`。没有这个 patched 模块，无法静态分析模块本身，也无法确认设备行为，exploit 无法在本目录独立复现。

## 不能替代

`pwn/内核/004.D3CTF_d3kheap2pro/` 里的 `d3kheap2pro.ko` 是**原版**模块，不是 revenge 变体所需的 patched 版本，**不能**直接拿来替代。

## 共享文件说明

本目录的 `bzImage`、`flag`、`Makefile`、`kernel_config`、`run.sh` 与 `002`、`003`、`004` 四个内核目录内容完全相同（blob SHA 一致）。四个目录的 `rootfs.qcow2` 各不相同（本目录 14,090,240 字节），是否内含各自的 `.ko` 模块未经验证。`run.sh` 只负责用 `bzImage` + `rootfs.qcow2` 启动虚拟机（`flag` 以 `-hdb` 挂载），本身不加载 `.ko`。

## 待补

需补原始附件的 patched `d3kheap2pro.ko`，放回本目录后方可复现。

## 脚本说明

- `exploit.c`（568 行）：revenge 版 C 利用：单次释放 cross-cache（双重释放已修复，且无 EDIT/SHOW 功能），分两阶段经 buddy 层转移（d3kheap2_cache → kmalloc-cg-2k → kmalloc-2k）再到 pipe_buffer。文件头注释写明了 MEMCG + SLAB_BUCKETS 下的适配。
- `exploit.py`（278 行）：`exploit.c` 的编译 / 运行 / 远程发送驱动（默认 `compile`，另有 `run`、`initramfs` 模式）；内含一份 C 利用源码字符串 `C_EXPLOIT_CODE`。
- 两者是一对：`exploit.py` 驱动 `exploit.c`，不存在其他解法脚本。复现还缺 patched `.ko`（见上文“缺失内容”），故未验证。
