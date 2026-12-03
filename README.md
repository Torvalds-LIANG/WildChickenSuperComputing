# ASC27 学习实验台 2.0.2 · 便携版

给零基础备赛 ASC27 的本地自学软件：**38 课 / 114 个练习**。课程内代码框可以直接编辑，并用**当前编辑内容**真实编译/执行，显示工具链、标准输出、错误输出和退出码。内置 C++17、Bash、Make、OpenMP、MS-MPI、OpenBLAS、HPL 2.3、CloverLeaf 与 clang-format，下载解压即可使用，不依赖本机 Node、编译器或 MPI。

## 下载

- 在线下载页：<https://torvalds-liang.github.io/WildChickenSuperComputing/>
- 最新版：<https://github.com/Torvalds-LIANG/WildChickenSuperComputing/releases/latest>
- 文件：`asc-skill-tree-portable.zip`（276,521,877 字节，约 264 MiB）
- SHA-256：`1BE7A9B4CAE72C541F6F1D159BD43D393F984DB39EEC5B74B017F35B7473279E`
- 解压后约 928 MiB（973,171,193 字节）
- 平台：Windows 10 / 11 x64

## 使用

## 2.0.2 修复

- 修复代码题 token 检查对空格和换行敏感的问题：`long long sum = 0`、`for (int i = 0; ...)` 等正常格式不再被误判成“没有实际使用算法”。
- 37 道代码题的正确解全部增加“随包格式化器排版后仍能通过”的回归。
- 保留 2.0.1 的工程命令/实机命令分类和课内示例缺文件修复。

## 2.0.1 修复

- 修复 `cpp-build` 的 O0/O2 示例缺少 `workload.cpp`、`broken.cpp` 的问题；编译失败现在返回真实非零退出码。
- 课内共享目录只补齐缺失文件，不覆盖学习者已经修改过的内容。
- 依赖本课工程产物、集群调度器、Intel oneAPI、CUDA 或 Nsight 的命令，改为「工程命令 / 实机命令」参考卡，不再在课内沙箱里伪装成可运行示例并报缺失文件。
- 逐课审计了全部课程示例；可运行示例保留编辑器和真实执行，工程/实机命令保留原文与复制入口。

1. 解压**整个** zip（不要只复制启动脚本）。
2. 双击 `启动 ASC27 技能树.cmd`。
3. 浏览器会自动打开；若没有自动打开，手动访问 <http://127.0.0.1:7100/>。
4. 学习期间保留启动窗口；关闭窗口即退出。
5. 端口 7100 被占用时，先关闭旧窗口；也可以运行 `启动 ASC27 技能树.cmd 7101` 指定其他端口。

## 2.0 课程与练习

- 38 课、114 题：概念 38、代码 37、工程 39；8 条路线、6 个里程碑、11 个“待实机”课程。
- **课内代码框**：可编辑、格式化、还原、复制；用当前编辑内容真实编译/执行；可修改标准输入；结果显示工具链、stdout、stderr、退出码；同一课的 C++ 与 Bash 小节共享课内沙箱，后续 Bash 能直接使用你刚改过的 `main.cpp`。
- **参考资料**：日志、参数表、矩阵图、CUDA 硬件相关代码等显示为只读「参考资料」块，不再伪装成可执行框架。
- **工程练习**：文件树 + 共享 Bash 终端 + 产物验收（编译、运行日志、结果比对），不是勾选自报。
- 真实工具链：GCC/GFortran 16.2、Bash 5.2、MS-MPI、OpenBLAS、HPL 2.3、CloverLeaf、clang-format。
- 修复：展开提示不再丢失工程中未保存的代码；课内示例不再出现“能编辑但跑不了”的框。

## 验证记录

- `test/examples.js`：140 个 C++/MPI/Make 课内示例真实编译、运行通过；90 个 Bash 块语法通过；47 个资料块。
- `test/browser.js`：38 课可编辑与草稿保留、修改稿真实编译、工程提示保留未保存代码、工程验收、备份回滚、375–1440px 无溢出、控制台零错误/零失败请求。
- 便携包冷启动（无空格路径、含中文和空格的路径 + 双击启动脚本）：MPI / OpenMP / HPL / CloverLeaf / 备份实际运行通过。

## 目录与许可

- `runtime/`：独立 Node.js 运行时。
- `vendor/`：GCC/GFortran/Make（w64devkit）、Bash、MS-MPI、OpenBLAS、HPL、CloverLeaf、clang-format。
- 第三方来源、版本与 SHA-256 见 `CREDITS.md`；各许可证原文随对应目录分发。
- CloverLeaf 为 GPL-3.0，HPL 使用官方许可，其余组件许可见 `CREDITS.md`。
- 本机小算例仅验证流程与正确性，不作为 ASC27 正式集群性能成绩；“待实机”课程需对应集群、GPU 或授权。

## 已知限制

- Slurm 跨节点、Intel 编译器、CUDA/V100/A100 与 Nsight 需要对应硬件/授权；相关课程会标记“待实机”。
- 本软件为学习实验台，不替代官方赛题、官方评分脚本和正式集群提交。
