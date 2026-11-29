# 考核_shellcode —— 脚本说明

本目录无题解；脚本共 3 个。题目是 seccomp 限制下的 shellcode 题：程序接收一段 shellcode 后执行，需先摸清哪些系统调用被放行。

## 最终解法

- `shellcode_exp.py`（18 行）：最终解法。shellcode 流程：`open("flag")` → `mmap` 映射文件 → `write(1, ...)` 输出文件内容；`process('./shellcode')`，等 `Send your shellcode:` 后发送，`Executing now!` 后打印回显。适用条件是 `open` + `mmap` + `write` 均被放行（即下面的探测结论）。

## 探测与模板

- `shellcode_debug.py`（59 行）：探测稿：逐个测试 `write(1)` / `open(2)` / `mmap_anon(9)` / `mmap_file(9)` 四种 shellcode 片段是否能跑通（以是否回显 `OK` 判定），用于确定 seccomp 实际放行的系统调用集合，再决定用哪个模板。
- `shellcode_templates.py`（112 行）：shellcode 模板库（非单次解法）：按放行的系统调用集合查表取模板，共 6 组：`(0,1,2)` open+read+write、`(1,2,9)` open+mmap+write、`(1,2,40)` open+sendfile+write、`(0,1,257)` openat+read+write、`(1,2,78)` open+getdents+write、`(59,)` execve，另附一段二次 stager（shellcode 超 256 字节时用 read 再跳过去）。直接运行本文件会把 6 组模板逐个汇编并打印长度，不攻击。

是否实际跑通过未验证（本轮未运行）。
