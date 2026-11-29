# oldsvr —— tools 脚本说明

本目录是 `pwn/堆/003.oldsvr` 的 `oldsvr/tools/`，共 19 个文件（18 个 `.py` + 1 个反汇编文本）。题目是 MIPS64 + uClibc 的 MQTT 服务（`oldsvr`），题解正文（`pwn/堆/003.oldsvr/题解.md`，内有 `uid=` 记录）已有完整的工具分工表，本说明与之保持一致。

## 最终解法

- `exploit_v2.py`（103 行）：主利用。用法：`python3 exploit_v2.py <host> <port> <D> '<命令>'`。流程：认证绕过 → 堆地址泄漏 → 溢出 → 任意写 → GOT[free] 劫持 → `system`（`SYS_OFF` 为 libuClibc-1.0.32 中 `system` 的偏移 `0x65370`）。`D` 为泄漏堆块与二进制基址的差值（`BIN2HEAP = 0x220f0`），需先用下面的暴力/探测脚本确定。

## 共享基础库（被其他脚本 import）

- `probe3.py`（79 行）：共享探针库：MQTT 认证包、泄漏包构造（`build_leak`）、GOT 探针（`build_probe`）。`brute_D.py`、`probe_blk.py`、`scan4.py`、`scan_abs.py` 均 `import probe3`。
- `leak3.py`（49 行）：堆地址泄漏：发认证 + 订阅包，从返回中解析 8 字节泄漏值。

## 探测与暴力脚本（为最终解法确定参数）

- `brute_D.py`（48 行）：在指定窗口内按步长暴力试 `D`（puts 探针，命中即停）。
- `brute_low24b.py`（78 行）：low24 全空间扫描（相对偏移模式）。
- `sweep_par.py`（26 行）：`brute_low24b.py` 的多线程并行版（命中 `uid=` / `flag` 即停）。
- `probe_blk.py`（30 行）：按 2 GB 对齐的 guest_base 假设批量试 libc 基址。
- `scan4.py`（32 行）/ `scan_abs.py`（30 行）：映射探针：判断某相对/绝对地址是否可写映射（`MAPPED` / `nomap`）。
- `verify_slot.py`（62 行）：远端验证 slot 注入 + 任意字节写是否生效。
- `exp_state.py`（93 行）：`.bss` state 指针改写 + 栈溢出/负长度 read 试验（`test` / `smash` 两种模式）。

## 最终解法的变体稿（与 exploit_v2.py 同一手法、不同参数化）

- `exp_hijack.py`（64 行）：直接指定 GOT[free] 要写入的完整 8 字节目标值。
- `exp_low24.py`（68 行）/ `exp_partial.py`（64 行）：3 字节部分覆盖 GOT[free]（本地已 root，不需 libc 基址）。
- `exp_sc2.py`（73 行）/ `exp_sc3.py`（75 行）：把命令换成 MIPS shellcode（`exp_sc2` 为 execve `/bin/sh`；`exp_sc3` 为 write + exit 的探针型 shellcode）。

## 其他

- `pscan.py`（18 行）/ `pscan2.py`（22 行）：通用 TCP 端口扫描器（与题目利用无关，找服务端口用）。
- `all.asm`（约 190 KB）：服务二进制的全量反汇编文本（`objdump` 输出），非脚本。
