# ciscn_2019_c_1 —— 脚本说明

本目录无题解；脚本只有 1 个。

## 最终解法

- `final_exp.py`（71 行）：两阶段 ROP / libc 利用。
  - 阶段 1：偏移 `0x58`，ROP 链 `puts(puts_got)` → 回 `main`，泄漏 `puts` 地址算 libc 基址。
  - 阶段 2：`build_stage2(libc_base)` 构造 `system("/bin/sh")` 的 ROP 链。

## 注意

- 脚本现状是**半成品**：阶段 1 的泄漏代码真实存在并会执行，但阶段 2 的发送行被注释掉了（`# p.sendline(build_stage2(libc_base))`），随后直接 `p.interactive()`。要完整利用需先算出 libc 基址再取消那行注释。
- 其余文件：`Dockerfile` 为题目部署文件；`ciscn_2019_c_1` 为题目二进制；`pwn_recompiled` 为重新编译的二进制。是否实际跑通过未验证（本轮未运行）。
