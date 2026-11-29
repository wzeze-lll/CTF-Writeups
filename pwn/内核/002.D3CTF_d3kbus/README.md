# D3CTF d3kbus —— 脚本说明

本目录无题解；脚本共 2 个，是一对利用入口。

## 最终解法

- `exploit.c`（647 行）：C 利用本体。漏洞为 ALLOC 处理中 refcount 初值 2 而非 1，可对同一对象释放两次（double-free）；手法是 cross-cache：喷洒 `d3kheap2` 对象 → 释放使 SLUB 页回到 buddy 分配器 → 用 `msg_msg` 占位 → 破坏 SLUB freelist 造出 `msg_msg` 间 UAF → 再转到 `pipe_buffer` 拿任意读写 → 经 vmemmap 泄漏内核基址、改 `cred` 提权。文件头注释写明了保护（SMEP、SMAP、KASLR、KPTI）与 MEMCG / SLAB_BUCKETS 下需多阶段 cross-cache。
- `exploit.py`（534 行）：`exploit.c` 的编译 / 运行 / 远程发送驱动：默认本地 QEMU 编译运行，`compile` 只编译，`remote HOST PORT` 发往远端。

两者配合使用，不存在其他解法脚本。是否实际跑通过未验证（本轮未在 VM/QEMU 中运行）。

## 其他文件

- `d3kbus.ko`、`d3kheap2.ko`：原版挑战模块（设备 `/proc/d3kheap2`）。
- `d3kheap2_full.ko`：与 `d3kheap2.ko` 内容完全相同（同一 blob，12,672 字节），疑似重复收录；按仓库规则删文件前需用户确认，本轮只标注、不删除。
- `bzImage`、`flag`、`Makefile`、`kernel_config`、`run.sh`：与 `003`、`004`、`005` 三个目录内容完全相同（见 `pwn/内核/README.md` 去重标注）。
