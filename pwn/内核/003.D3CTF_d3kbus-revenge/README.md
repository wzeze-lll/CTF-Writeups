# D3CTF d3kbus-revenge —— 附件缺失说明

## 缺失内容

本目录没有 `.ko` 模块文件。`exploit.c` 开头注释写明，本题针对的是 **patched d3kheap2.ko + d3kbus.ko**，设备为 `/proc/d3kheap2`。没有这两个 patched 模块，无法静态分析模块本身，也无法确认设备行为，exploit 无法在本目录独立复现。

## 不能替代

`pwn/内核/002.D3CTF_d3kbus/` 里的 `d3kbus.ko` 与 `d3kheap2.ko` 是**原版**模块，不是 revenge 变体所需的 patched 版本，**不能**直接拿来替代。

## 共享文件说明

本目录的 `bzImage`、`flag`、`Makefile`、`kernel_config`、`run.sh` 与 `002`、`004`、`005` 四个内核目录内容完全相同（blob SHA 一致）。四个目录的 `rootfs.qcow2` 各不相同（本目录 15,400,960 字节），是否内含各自的 `.ko` 模块未经验证。`run.sh` 只负责用 `bzImage` + `rootfs.qcow2` 启动虚拟机（`flag` 以 `-hdb` 挂载），本身不加载 `.ko`。

## 待补

需补原始附件的 patched `d3kheap2.ko` 与 `d3kbus.ko`，放回本目录后方可复现。
