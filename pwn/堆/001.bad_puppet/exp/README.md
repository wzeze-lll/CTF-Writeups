# bad_puppet —— 脚本说明

本目录无题解；`exp/` 下共 12 个脚本。利用链（见 `exp.py` / `pwnexp.py` 文件头）：商店 u32 溢出刷钱 → 复制戒指 → tcache 泄漏 libc → tcache 投毒到 `_IO_2_1_stdout_` → 退出时 House of Apple 2 拿 `system`。

## 最终解法

- `pwnexp.py`（207 行）：最终解法。`exploit_once(host, port, cmdstr)` 跑完完整链并返回命令输出；`__main__` 可直接跑一次。基于 `game.py` 的 `Game` 驱动。
- `run_remote.py`（29 行）：远端驱动：循环 10 次调 `pwnexp.exploit_once`，命令为 `tee </flag /proc/self/fd/*`，命中 flag 格式即停。

## 其他脚本

- `exp.py`（133 行）：较早的分阶段版本：同样走完整五阶段，但 `run()` 只做到构造出两份 payload、打印 `ready` 后 `quit`，不直接取 flag；基于旧版 `lib.py`。不是最终解法。
- `x1.py` / `x2.py` / `x3.py` / `x4.py`（172 / 139 / 133 / 159 行）：同一利用链的四份变体稿，区别在目标端口与个别偏移（`x1` 端口 36890；`x2` / `x3` 端口 28756，`UNSORTED_OFF` 为 `0x204B20`；`x4` 端口 32821），均基于 `game.py`。
- `game.py`（201 行）/ `lib2.py`（150 行）/ `lib.py`（145 行）：三代游戏交互驱动库（`Game` 类：连接、收发、背包/世界状态解析、复制戒指等）。`lib.py` 最旧（只有 stdio 一种模式）；`game.py` 与 `lib2.py` 为较新的 socket/stdio 双模式版。`pwnexp.py` 与 `x1`–`x4` 用 `game.py`，`exp.py` 与 `t_leak.py` 用 `lib.py`。
- `t_leak.py`（32 行）：本地泄漏验证稿：复制 8 枚戒指后逐个装备出售，对照 `/proc/<pid>/maps` 检查泄漏值是否落在 libc 范围内。
- `t_remote_leak.py`（39 行）：`t_leak.py` 的远端版（连 `127.0.0.1:30809`）。

## 注意

- `game.py` / `lib.py` / `lib2.py` 硬编码了作者本机路径 `/home/ubuntu/pwn/bp/bad_puppet`（`cwd` 参数），本仓库内无此路径；克隆后本地运行需先改路径。是否实际跑通过未验证（本轮未运行）。
