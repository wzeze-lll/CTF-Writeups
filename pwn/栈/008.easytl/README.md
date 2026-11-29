# easytl —— 脚本说明

本目录无题解；共 25 个 `.py` 脚本（另有 7 个 `.gdb` 调试脚本）。题目是 TLS 服务 `easytl`：SNI 超长导致栈溢出，canary 需逐字节泄漏后才能发 ROP 链；另有应用层加密存储命令（ADD/ENC/DEC/GET/UPD/DEL）。

## 最终解法

- `pwn.py`（308 行）：最终解法，也是本目录的共享库。它既是可直接跑的利用入口，也是 `t_canary.py` / `t_err.py` / `t_oracle.py` / `t_time.py` 四个探测稿 `import` 的库。入口模式（`python3 pwn.py <host> <port> <模式> <canary>`）：
  - `brute`：多线程暴力泄漏 canary；
  - `mkdir` / `write`：发 ROP 链建标记文件 / 写指定内容；
  - `flag`：发读 `/flag` 的 ROP 链并打印回显；
  - `stage`：两阶段读文件；
  - `shell`：发 `build_shell_chain` 拿 shell。
  链构造（`build_shell_chain` / `build_flag_chain` / `build_stage1` / `build_stage2` 等）与 ClientHello 构造（`build_ch`）、HRR cookie 处理（`hrr_cookie`）都在本文件内。

## 较早的利用稿

- `exploit.py`（137 行）：较早的单次尝试稿：给定 canary 十六进制串，构造一份带 PSK identity 的 ClientHello blob 发一次并打印响应；只有 canary 泄漏 + 单次发送，没有 `pwn.py` 的暴力泄漏与多模式链。

## 探测过程稿（均只测某一步，不取 flag）

- `hrr_psk.py`（122 行）：HelloRetryRequest + PSK 流程探测。
- `client.py`（67 行）/ `probe.py`（27 行）：TLS 应用层命令测试（ADD 后 GET 验证跨连接持久性）。
- `raw2.py`（11 行）/ `rawch.py`（34 行）/ `rawtest.py`（21 行）：裸 socket 测试：直接发 ADD/GET 命令、手工构造 ClientHello 测不同 SNI 的响应、测服务是否回 banner。
- `remote_probe.py`（51 行）：多端口探测（默认 1443 / 2443 / 3443 / 4443 / 5443）。
- `sni_test.py`（24 行）/ `stat.py`（13 行）/ `stat2.py`（13 行）/ `stat3.py`（14 行）/ `stat4.py`（19 行）：SNI 长度与握手成功率统计（逐个 SNI 试 8 次，统计 OK/FAIL）。
- `leak_test.py`（22 行）：发 close_notify 后看服务端是否还有数据回显（泄漏探测）。
- `t1.py`–`t5.py`（10–20 行）：ADD/GET/UPD 命令序列的逐步测试（`t5` 测 UPD 后触发 free 相关行为）。
- `t_canary.py`（14 行）/ `t_err.py`（15 行）/ `t_oracle.py`（31 行）/ `t_time.py`（27 行）：canary 逐字节泄漏的 oracle 探测稿（对/错 canary 字节的响应、错误与时序差异），均 `import pwn` 复用 `pwn.py` 的构造与发送函数。

## 辅助工具与调试文件

- `mkport.py`（7 行）：二进制补丁工具：改 `easytl` 内监听端口立即数，生成 `easytl_2443` / `easytl_3443` / `easytl_4443` / `easytl_5443`（目录内这 4 个文件即其产物）。
- `canary.gdb` / `dump.gdb` / `dump2.gdb` / `dump3.gdb` / `dump6.gdb` / `mc.gdb` / `ropdbg.gdb`：GDB 调试脚本，非 Python。

是否实际跑通过未验证（本轮未运行任何脚本；`pwn.py` 为最终解法的判断依据是代码完整度：它是唯一同时包含 canary 暴力泄漏、多模式 ROP 链与命令行入口的脚本）。
