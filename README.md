# CTF-Writeups

记录逆向工程与 PWN 的学习过程，按题目整理原始附件、分析笔记、求解脚本和调试截图。内容涵盖 Windows / Linux 程序、Android APK，以及用户态和内核题目。

## 分类导航

| 方向 | 题目目录 | 已有题解 | 内容 |
| --- | ---: | ---: | --- |
| [逆向 RE](re) | 27 | 24 | 程序逆向、字符变换、Android、迷宫与调试 |
| [PWN · 栈](pwn/%E6%A0%88) | 31 | 20 | 栈溢出、ROP、格式化字符串、SROP 与 shellcode |
| [PWN · 堆](pwn/%E5%A0%86) | 13 | 9 | 对象生命周期、UAF、堆分配与 glibc 利用 |
| [PWN · 内核](pwn/%E5%86%85%E6%A0%B8) | 5 | 1 | 驱动分析、内核模块与题目运行环境 |

共 **76 个题目目录**，其中 **54 个包含 `题解.md`**。目录数量包含重复来源的附件；题解存在表示已整理分析内容，具体静态核对、脚本回验和动态复现情况以各篇说明为准。

## 阅读入口

| 学习主题 | 题目 | 可以查看的内容 |
| --- | --- | --- |
| Android 逆向 | [findit](re/004.findit/%E9%A2%98%E8%A7%A3.md) | Activity 回调、输入校验与字符变换 |
| Python 字节码 | [GWCTF 2019 pyre](re/002.GWCTF2019_pyre/%E9%A2%98%E8%A7%A3.md) | 相邻 XOR、逆运算顺序与两种脚本写法 |
| Windows 调试 | [诸神的三试炼](re/027.%E8%AF%B8%E7%A5%9E%E7%9A%84%E4%B8%89%E8%AF%95%E7%82%BC/%E9%A2%98%E8%A7%A3.md) | 分段字符串、修改跳转、原版与修改版对照 |
| 栈溢出入门 | [get_started_3dsctf_2016](pwn/%E6%A0%88/002.get_started_3dsctf_2016/%E9%A2%98%E8%A7%A3.md) | 返回地址、参数布局与 ret2text |
| 堆与 UAF | [hacknote](pwn/%E5%A0%86/005.hacknote/%E9%A2%98%E8%A7%A3.md) | 对象释放、内存复用与函数指针 |
| 内核驱动分析 | [Ironclad](pwn/%E5%86%85%E6%A0%B8/001.ironclad/%E9%A2%98%E8%A7%A3.md) | IOCTL、数据结构与待验证的利用条件 |

## 文件怎么读

```text
CTF-Writeups/
├── re/
│   └── 编号.题目名/
└── pwn/
    ├── 栈/
    ├── 堆/
    └── 内核/
```

每道题的目录保存对应附件；已整理的题解命名为 `题解.md`。多种解法使用 `solve1.py`、`solve2.py` 或对应的 C 文件；排序、路径摘要等中间步骤按用途命名。题解中的“脚本说明”解释不同版本的区别。部分较早的 PWN 资料保留 `exp.py`、`exploit.py` 或题名脚本。

通常先看题解中的程序逻辑和环境说明，再对照原附件与求解脚本。地址、偏移、libc 和交互提示依赖具体样本；运行前按当前环境核对。

## 题目索引

下表按现有目录顺序列出；“待补”表示当前没有单独的 `题解.md`，附件和已有脚本可从题目目录进入。

<details>
<summary>逆向 RE · 27 个目录 / 24 篇题解</summary>

| 编号 | 题目目录 | 题解 |
| --- | --- | --- |
| 001 | [BJDCTF2020_JustRE](re/001.BJDCTF2020_JustRE) | [查看题解](re/001.BJDCTF2020_JustRE/%E9%A2%98%E8%A7%A3.md) |
| 002 | [GWCTF2019_pyre](re/002.GWCTF2019_pyre) | [查看题解](re/002.GWCTF2019_pyre/%E9%A2%98%E8%A7%A3.md) |
| 003 | [FLAREON2017_login_html](re/003.FLAREON2017_login_html) | [查看题解](re/003.FLAREON2017_login_html/%E9%A2%98%E8%A7%A3.md) |
| 004 | [findit](re/004.findit) | [查看题解](re/004.findit/%E9%A2%98%E8%A7%A3.md) |
| 005 | [helloworld](re/005.helloworld) | [查看题解](re/005.helloworld/%E9%A2%98%E8%A7%A3.md) |
| 006 | [SimpleRev](re/006.SimpleRev) | [查看题解](re/006.SimpleRev/%E9%A2%98%E8%A7%A3.md) |
| 007 | [Java逆向解密](re/007.Java%E9%80%86%E5%90%91%E8%A7%A3%E5%AF%86) | [查看题解](re/007.Java%E9%80%86%E5%90%91%E8%A7%A3%E5%AF%86/%E9%A2%98%E8%A7%A3.md) |
| 008 | [You_are_good_at_ida.exe](re/008.You_are_good_at_ida.exe) | [查看题解](re/008.You_are_good_at_ida.exe/%E9%A2%98%E8%A7%A3.md) |
| 009 | [Youngter-drive.exe](re/009.Youngter-drive.exe) | [查看题解](re/009.Youngter-drive.exe/%E9%A2%98%E8%A7%A3.md) |
| 010 | [basex0r_1](re/010.basex0r_1) | 待补 |
| 011 | [ACTF新生赛2020_usualCrypt](re/011.ACTF%E6%96%B0%E7%94%9F%E8%B5%9B2020_usualCrypt) | 待补 |
| 012 | [刮开有奖](re/012.%E5%88%AE%E5%BC%80%E6%9C%89%E5%A5%96) | [查看题解](re/012.%E5%88%AE%E5%BC%80%E6%9C%89%E5%A5%96/%E9%A2%98%E8%A7%A3.md) |
| 013 | [easyre.exe](re/013.easyre.exe) | [查看题解](re/013.easyre.exe/%E9%A2%98%E8%A7%A3.md) |
| 014 | [ez_maze.exe](re/014.ez_maze.exe) | [查看题解](re/014.ez_maze.exe/%E9%A2%98%E8%A7%A3.md) |
| 015 | [luck_guy](re/015.luck_guy) | [查看题解](re/015.luck_guy/%E9%A2%98%E8%A7%A3.md) |
| 016 | [py2cc.cpython-38-x86_64-linux-gnu_1_.so](re/016.py2cc.cpython-38-x86_64-linux-gnu_1_.so) | 待补 |
| 017 | [reverse_1.exe](re/017.reverse_1.exe) | [查看题解](re/017.reverse_1.exe/%E9%A2%98%E8%A7%A3.md) |
| 018 | [reverse_2](re/018.reverse_2) | [查看题解](re/018.reverse_2/%E9%A2%98%E8%A7%A3.md) |
| 019 | [reverse_3.exe](re/019.reverse_3.exe) | [查看题解](re/019.reverse_3.exe/%E9%A2%98%E8%A7%A3.md) |
| 020 | [rome.exe](re/020.rome.exe) | [查看题解](re/020.rome.exe/%E9%A2%98%E8%A7%A3.md) |
| 021 | [tuling_complete_1](re/021.tuling_complete_1) | [查看题解](re/021.tuling_complete_1/%E9%A2%98%E8%A7%A3.md) |
| 022 | [xor](re/022.xor) | [查看题解](re/022.xor/%E9%A2%98%E8%A7%A3.md) |
| 023 | [不一样的flag.exe](re/023.%E4%B8%8D%E4%B8%80%E6%A0%B7%E7%9A%84flag.exe) | [查看题解](re/023.%E4%B8%8D%E4%B8%80%E6%A0%B7%E7%9A%84flag.exe/%E9%A2%98%E8%A7%A3.md) |
| 024 | [内涵的软件](re/024.%E5%86%85%E6%B6%B5%E7%9A%84%E8%BD%AF%E4%BB%B6) | [查看题解](re/024.%E5%86%85%E6%B6%B5%E7%9A%84%E8%BD%AF%E4%BB%B6/%E9%A2%98%E8%A7%A3.md) |
| 025 | [新年快乐.exe](re/025.%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90.exe) | [查看题解](re/025.%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90.exe/%E9%A2%98%E8%A7%A3.md) |
| 026 | [简单注册器.apk](re/026.%E7%AE%80%E5%8D%95%E6%B3%A8%E5%86%8C%E5%99%A8.apk) | [查看题解](re/026.%E7%AE%80%E5%8D%95%E6%B3%A8%E5%86%8C%E5%99%A8.apk/%E9%A2%98%E8%A7%A3.md) |
| 027 | [诸神的三试炼](re/027.%E8%AF%B8%E7%A5%9E%E7%9A%84%E4%B8%89%E8%AF%95%E7%82%BC) | [查看题解](re/027.%E8%AF%B8%E7%A5%9E%E7%9A%84%E4%B8%89%E8%AF%95%E7%82%BC/%E9%A2%98%E8%A7%A3.md) |

</details>

<details>
<summary>PWN · 栈 · 31 个目录 / 20 篇题解</summary>

| 编号 | 题目目录 | 题解 |
| --- | --- | --- |
| 001 | [ciscn_2019_n_8](pwn/%E6%A0%88/001.ciscn_2019_n_8) | [查看题解](pwn/%E6%A0%88/001.ciscn_2019_n_8/%E9%A2%98%E8%A7%A3.md) |
| 002 | [get_started_3dsctf_2016](pwn/%E6%A0%88/002.get_started_3dsctf_2016) | [查看题解](pwn/%E6%A0%88/002.get_started_3dsctf_2016/%E9%A2%98%E8%A7%A3.md) |
| 003 | [jarvisoj_level0](pwn/%E6%A0%88/003.jarvisoj_level0) | [查看题解](pwn/%E6%A0%88/003.jarvisoj_level0/%E9%A2%98%E8%A7%A3.md) |
| 004 | [mrctf2020_easyrop](pwn/%E6%A0%88/004.mrctf2020_easyrop) | [查看题解](pwn/%E6%A0%88/004.mrctf2020_easyrop/%E9%A2%98%E8%A7%A3.md) |
| 005 | [rip](pwn/%E6%A0%88/005.rip) | 待补 |
| 006 | [ciscn_2019_c_1](pwn/%E6%A0%88/006.ciscn_2019_c_1) | 待补 |
| 007 | [blind_pwn](pwn/%E6%A0%88/007.blind_pwn) | [查看题解](pwn/%E6%A0%88/007.blind_pwn/%E9%A2%98%E8%A7%A3.md) |
| 008 | [easytl](pwn/%E6%A0%88/008.easytl) | 待补 |
| 009 | [shellcode](pwn/%E6%A0%88/009.shellcode) | [查看题解](pwn/%E6%A0%88/009.shellcode/%E9%A2%98%E8%A7%A3.md) |
| 010 | [seccomp_orw](pwn/%E6%A0%88/010.seccomp_orw) | [查看题解](pwn/%E6%A0%88/010.seccomp_orw/%E9%A2%98%E8%A7%A3.md) |
| 011 | [wustctf2020_babyfmt](pwn/%E6%A0%88/011.wustctf2020_babyfmt) | [查看题解](pwn/%E6%A0%88/011.wustctf2020_babyfmt/%E9%A2%98%E8%A7%A3.md) |
| 012 | [axb_2019_fmt32](pwn/%E6%A0%88/012.axb_2019_fmt32) | [查看题解](pwn/%E6%A0%88/012.axb_2019_fmt32/%E9%A2%98%E8%A7%A3.md) |
| 013 | [hitcontraining_playfmt](pwn/%E6%A0%88/013.hitcontraining_playfmt) | [查看题解](pwn/%E6%A0%88/013.hitcontraining_playfmt/%E9%A2%98%E8%A7%A3.md) |
| 014 | [suctf_2019_playfmt](pwn/%E6%A0%88/014.suctf_2019_playfmt) | [查看题解](pwn/%E6%A0%88/014.suctf_2019_playfmt/%E9%A2%98%E8%A7%A3.md) |
| 015 | [wdb_2018_2nd_easyfmt](pwn/%E6%A0%88/015.wdb_2018_2nd_easyfmt) | [查看题解](pwn/%E6%A0%88/015.wdb_2018_2nd_easyfmt/%E9%A2%98%E8%A7%A3.md) |
| 016 | [bctf2018_hardcore_fmt](pwn/%E6%A0%88/016.bctf2018_hardcore_fmt) | [查看题解](pwn/%E6%A0%88/016.bctf2018_hardcore_fmt/%E9%A2%98%E8%A7%A3.md) |
| 017 | [bbctf_2020_fmt_me](pwn/%E6%A0%88/017.bbctf_2020_fmt_me) | [查看题解](pwn/%E6%A0%88/017.bbctf_2020_fmt_me/%E9%A2%98%E8%A7%A3.md) |
| 018 | [guarded_echo](pwn/%E6%A0%88/018.guarded_echo) | 待补 |
| 019 | [babypie](pwn/%E6%A0%88/019.babypie) | [查看题解](pwn/%E6%A0%88/019.babypie/%E9%A2%98%E8%A7%A3.md) |
| 020 | [pwn118](pwn/%E6%A0%88/020.pwn118) | [查看题解](pwn/%E6%A0%88/020.pwn118/%E9%A2%98%E8%A7%A3.md) |
| 021 | [pwn119](pwn/%E6%A0%88/021.pwn119) | [查看题解](pwn/%E6%A0%88/021.pwn119/%E9%A2%98%E8%A7%A3.md) |
| 022 | [rpg](pwn/%E6%A0%88/022.rpg) | 待补 |
| 023 | [stack1](pwn/%E6%A0%88/023.stack1) | 待补 |
| 024 | [Caged_Signal](pwn/%E6%A0%88/024.Caged_Signal) | [查看题解](pwn/%E6%A0%88/024.Caged_Signal/%E9%A2%98%E8%A7%A3.md) |
| 025 | [ciscn_2019_es_7](pwn/%E6%A0%88/025.ciscn_2019_es_7) | [查看题解](pwn/%E6%A0%88/025.ciscn_2019_es_7/%E9%A2%98%E8%A7%A3.md) |
| 026 | [rootersctf_2019_srop](pwn/%E6%A0%88/026.rootersctf_2019_srop) | [查看题解](pwn/%E6%A0%88/026.rootersctf_2019_srop/%E9%A2%98%E8%A7%A3.md) |
| 027 | [下溢](pwn/%E6%A0%88/027.%E4%B8%8B%E6%BA%A2) | 待补 |
| 028 | [baby_randomized_vm_001](pwn/%E6%A0%88/028.baby_randomized_vm_001) | 待补 |
| 029 | [release](pwn/%E6%A0%88/029.release) | 待补 |
| 030 | [考核_canary](pwn/%E6%A0%88/030.%E8%80%83%E6%A0%B8_canary) | 待补 |
| 031 | [考核_shellcode](pwn/%E6%A0%88/031.%E8%80%83%E6%A0%B8_shellcode) | 待补 |

</details>

<details>
<summary>PWN · 堆 · 13 个目录 / 9 篇题解</summary>

| 编号 | 题目目录 | 题解 |
| --- | --- | --- |
| 001 | [bad_puppet](pwn/%E5%A0%86/001.bad_puppet) | 待补 |
| 002 | [babel](pwn/%E5%A0%86/002.babel) | [查看题解](pwn/%E5%A0%86/002.babel/%E9%A2%98%E8%A7%A3.md) |
| 003 | [oldsvr](pwn/%E5%A0%86/003.oldsvr) | [查看题解](pwn/%E5%A0%86/003.oldsvr/%E9%A2%98%E8%A7%A3.md) |
| 004 | [wdb_2018_1st_babyheap](pwn/%E5%A0%86/004.wdb_2018_1st_babyheap) | [查看题解](pwn/%E5%A0%86/004.wdb_2018_1st_babyheap/%E9%A2%98%E8%A7%A3.md) |
| 005 | [hacknote](pwn/%E5%A0%86/005.hacknote) | [查看题解](pwn/%E5%A0%86/005.hacknote/%E9%A2%98%E8%A7%A3.md) |
| 006 | [ciscn_2019_es_1](pwn/%E5%A0%86/006.ciscn_2019_es_1) | [查看题解](pwn/%E5%A0%86/006.ciscn_2019_es_1/%E9%A2%98%E8%A7%A3.md) |
| 007 | [ciscn_2019_final_3](pwn/%E5%A0%86/007.ciscn_2019_final_3) | [查看题解](pwn/%E5%A0%86/007.ciscn_2019_final_3/%E9%A2%98%E8%A7%A3.md) |
| 008 | [hitb2018_gundam](pwn/%E5%A0%86/008.hitb2018_gundam) | [查看题解](pwn/%E5%A0%86/008.hitb2018_gundam/%E9%A2%98%E8%A7%A3.md) |
| 009 | [VIPhouse](pwn/%E5%A0%86/009.VIPhouse) | [查看题解](pwn/%E5%A0%86/009.VIPhouse/%E9%A2%98%E8%A7%A3.md) |
| 010 | [are_you_root](pwn/%E5%A0%86/010.are_you_root) | [查看题解](pwn/%E5%A0%86/010.are_you_root/%E9%A2%98%E8%A7%A3.md) |
| 011 | [格子](pwn/%E5%A0%86/011.%E6%A0%BC%E5%AD%90) | 待补 |
| 012 | [驿站](pwn/%E5%A0%86/012.%E9%A9%BF%E7%AB%99) | 待补 |
| 013 | [挤占的格子](pwn/%E5%A0%86/013.%E6%8C%A4%E5%8D%A0%E7%9A%84%E6%A0%BC%E5%AD%90) | 待补 |

</details>

<details>
<summary>PWN · 内核 · 5 个目录 / 1 篇题解</summary>

| 编号 | 题目目录 | 题解 |
| --- | --- | --- |
| 001 | [ironclad](pwn/%E5%86%85%E6%A0%B8/001.ironclad) | [查看题解](pwn/%E5%86%85%E6%A0%B8/001.ironclad/%E9%A2%98%E8%A7%A3.md) |
| 002 | [D3CTF_d3kbus](pwn/%E5%86%85%E6%A0%B8/002.D3CTF_d3kbus) | 待补 |
| 003 | [D3CTF_d3kbus-revenge](pwn/%E5%86%85%E6%A0%B8/003.D3CTF_d3kbus-revenge) | 待补 |
| 004 | [D3CTF_d3kheap2pro](pwn/%E5%86%85%E6%A0%B8/004.D3CTF_d3kheap2pro) | 待补 |
| 005 | [D3CTF_d3kheap2pro-revenge](pwn/%E5%86%85%E6%A0%B8/005.D3CTF_d3kheap2pro-revenge) | 待补 |

</details>

## 持续更新

继续补充 Android 逆向、glibc 堆与调试复盘。附件、截图和引用随对应题目整理；引用公开资料的题解在文中保留来源。这里只记录已收录的内容与验证范围，后续复现结果会更新到具体题目中。
