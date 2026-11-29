# blind_pwn —— att 脚本说明

本目录无题解；`att/` 下共 9 个脚本。题目是 blind pwn（PIE + canary + NX，libc 2.27）：`blind()` 后关闭标准输出/错误输出并加 seccomp（只放行 read/exit），flag 只能逐字节外带。目录里并存三种外带思路，**未确认唯一的最终解法**；下面按思路分组。

## 三种完整解法（各有 main，均以打印 `FLAG = ...` 收尾）

- `exploit.py`（180 行）：退出码外带版。一次泄漏同时拿到 canary 与 PIE 基址（`%s` 越界打印），再用 `__libc_csu_init` 的 ROP 链把 flag 读到 `.bss`、逐字节比较后以退出码外带。
- `exp_cmp.py`（243 行）：远端比较原语版（`cmp_gt`）。把 `flag[i]` 读到栈帧比较位，用 `getnum()` 喂猜测值：`flag[i] > guess` 时走进读取循环破坏 canary → 进程卡住（活着）；否则正常退出（死掉）。以“活着/死掉”这一 1-bit 信道二分每字节；失败时有重试与限流等待。
- `exp_cons.py`（109 行）+ `exp_cons_search.py`（44 行）：消费侧信道版。`exp_cons.py` 提供单字节比较原语（`closed == False` 当且仅当 `flag[idx] > guess`）；`exp_cons_search.py` 是它的顶层驱动：每字节投票 5 次取多数、二分查找、可断点续跑（`RESUME` + `/tmp/flag_state.txt`）。本轮修过 `exp_cons_search.py` 第 30 行行尾多余的 `""`（真语法错误，修后 `py_compile` 通过）。

## 自检脚本

- `cons_oracle.py`（71 行）：消费侧信道的自检：固定内存字节为 `0x41`，验证猜测 `0x30` 为真、`0x50` 为假。
- `cons_selfcheck.py`（61 行）：同类自检（另一组 `CONS` 偏移与端口）。

## 本地泄漏与部署脚本

- `leak2.py`（40 行）/ `leak3.py`（28 行）：本地泄漏测试：用子进程跑 `ld-linux-x86-64.so.2 --library-path . ./pwn`，验证 canary / PIE 泄漏是否成立（工作目录写死为 `/run1`）。
- `serve.py`（93 行）：本地部署脚本：把题目按“能看见退出码”的方式模拟成远端服务（子进程退出后补一行 `EXIT=<退出码>`），供上述外带脚本对接。

三种解法针对同一题目、不同信道；哪一种最终跑通并拿到 flag，本轮未在本地/远端验证，需实跑后确认。
