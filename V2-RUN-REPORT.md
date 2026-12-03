# V2 复验报告

状态：**A 已按用户要求停止；C 已通过**。此前状态：截至 2026-12-02 14:35（北京时间），A 的 RH 依赖构建仍在运行；C 的原生检查与独立匹配复验已完成。

## A 原生合成

| 阶段 | 状态 | 退出码 |
| --- | --- | --- |
| 固定提交检出、资源检查、初始探针 | PASS | 0 |
| Lean 安装与版本校验 | PASS | 0 |
| cube_git、cube_setup、cube_data | PASS | 0 |
| cube_dependencies、cube_analytic、cube_finite | PASS | 0；有限验证 64/64 组 |
| rh_git | PASS | 0 |
| rh_build | FAIL（用户主动停止） | 143；构建在该阶段终止 |
| native_composition、RH 与两条立方声明的公理审计 | NOT_RUN | 尚无 |

固定版本：运行脚本提交 `b62a2fb90f3736f56d1d2fc5aeef27e4f47ce1c8`；Lean 4.33.1 `819816b2e0a3bf405af45ae5c7af2491d8f5bee6`；Mathlib `0df444a360eaa60ab8c11dca51a86af692955474`；RH `58afe6f4b8167e8945f7c82954b0fc477541f9d0`。后续须确认实际导入该 RH 的 Main、`native_composition=PASS` 和运行退出码 0，且 RH 与两条立方声明仅依赖允许的三个公理、无额外数学前提。

当前 `summary.txt` 脱敏内容：

```text
CUBE_INTERNAL_RUN_V1
mode=--run
host_max_vm_mappings=2560000
host_vmem_limit_kib_or_unlimited=unlimited
lean=4.33.1:819816b2e0a3bf405af45ae5c7af2491d8f5bee6
mathlib=0df444a360eaa60ab8c11dca51a86af692955474
rh_source=58afe6f4b8167e8945f7c82954b0fc477541f9d0
cryptids=3647718b5df22e1a61462dec0376bd204526285a
cube_git=PASS
cube_setup=PASS
cube_data=PASS
cube_dependencies=PASS
cube_analytic=PASS
cube_finite=PASS
finite_groups=64/64
candidate_sha256=fc3053b39f17074f257eda1798041a8b33c7eaa2cb72c611c7764bef9a599b1d
rh_git=PASS
```

上次尝试的首个可操作错误：拉取 RH 构建依赖时 Git 收到服务器空响应（Git 退出 128）；固定依赖已准备并在原运行目录续跑。下一步等待当前构建结束并核对原生验收条件。

## A 独立复验

**NOT_RUN**；尚无退出码。同次成功构建的最终导出尚未就绪。完成原生验收后按提交 `d8ce662a1a105b0d8a8d3220b1df1f3e6af80900` 的导出说明准备输入，以提交 `b349053b2678be0f4fdf9ddb5e13bf63ff8f6c3b` 的 `match-final` 独立核验。

## B 已归档结果

同版五定理对照 **PASS**，checker 退出码 0，耗时 314 秒；旧版五定理比较 **FAIL**，checker 退出码 1，在 `CauSeq.Completion.Cauchy` 处被拒绝；外层脚本退出码 3 表示上述两项结果并存。精确旧 cube bridge **NOT_RUN**，现有回执不能推断其通过或失败。B 不再重跑。详见 [B 线回执](https://github.com/okcd00/primes-between-cubes/blob/bec98ee6cf04869c8fa813895a15ac4ed4aada01/B-SUMMARY.txt)。

## C 原生合成

| 阶段 | 状态 | 退出码 |
| --- | --- | --- |
| 工具链、固定源码与 Mathlib 缓存准备 | PASS | 0 |
| 实际工具链、依赖提交与原生输入一致性复核 | PASS | 0；9 个源文件逐一比较一致 |
| 实际 `BoundSolution` 依赖构建 | PASS | 0；对象已生成 |
| 原生编译前置模块 PrattCore | PASS | Lean 退出 0；允许公理审计通过 |
| 两个有限组与 SchoenfeldTightNumerics | PASS | 各模块 Lean 退出 0 |
| SchoenfeldTightCore、Gate、All、Adapter | PASS | 各模块 Lean 退出 0；Adapter 有两条战术写法警告 |
| `SchoenfeldCubeNative` | PASS | Lean 与最终编排退出 0 |
| 原生声明与公理审计 | PASS | 0；RH、Schoenfeld 界及两条立方声明均仅依赖允许的三个公理 |

固定 C 线提交 `642830bf082e5e6862e79a1b82ee1cd9e8d256e7`；Lean 4.35.0 `eb6cafb7290e8bd5f2937522d8d804f58f02bafc`；Mathlib `56a005855ea17e0b0958f73ec801ae140b0a1679`；紧凑版 RH `72fead102f663d5c7a407964a13dc0cf9d977207`；Schoenfeld `0e52d7b1a83fb548f6395546828a923a2e3d9627`。MIT 配方包 SHA-256 `0c1fcdea71d15fa40abfadda964e654eddb1961596f095335314a14cb1d62ee6` 核对通过。构建限于两个 CPU，内存保护用于优先保障 A。

2026-11-30 17:35（北京时间）复核：实际 Lean 版本和提交、Mathlib、紧凑版 RH、Schoenfeld 的检出提交均与上述固定版本一致；**9** 个待编译原生源文件与固定 C 线源码逐一比较，退出码均为 **0**。这些回执证明输入一致；后续原生编译和公理审计结果见上表。

先前缓存下载的首个可操作错误为 curl TLS 初始化失败（退出 35）；改用机器现有证书包后续跑，缓存准备退出 0。实际 provider 构建已完成（退出 0）；PrattCore 的 Lean 编译退出 0，但出现三条弃用提示，原编排按警告检查退出 65。核对后保留原日志和对象，续跑编排仅允许这两类已识别的弃用提示，其他警告仍触发检查；后续 Core、Gate、All、Adapter 的 Lean 编译均退出 0。Adapter 有两条战术写法提示，编排退出 65；两条 Adapter 声明的公理输出均为 propext、Classical.choice、Quot.sound。已保留警告记录、核对已有对象哈希并从最终模块续跑；最终模块编译和四项公理审计已完成；两条立方声明均以 n ≥ 1 为适用范围，没有 RH 前提。最终原生对象 SHA-256 `7dd2cce642cb577de30685e777aa492351caa61d13af89cc068dd8366c8c657e`。

## C 独立复验

**PASS**；独立复验退出码 **0**。隔离题面编译及导出退出码 **0**，大小 **793,592** 字节，SHA-256 核对通过；最终证明导出退出码 **0**，SHA-256 `735e5e714a835a0b05288f13dc6166cb03a8d66f32d538b8dbb955a6328c3cfe`；独立匹配复验已通过；预期导出 SHA-256 `75a70364fb0d9026f3220cf0ebae361cefb2df217f82a0cbd3279407d6728968`。检查器固定提交 `5dc36dc15b7bee891a02406b78a8ac816a47baad`；目标为 `CubePrime.primeBetweenCubes` 和 `CubePrime.primeStrictlyBetweenConsecutiveCubes`。

2026-11-30 18:01（北京时间）复核：检查器检出提交与固定版本一致，跟踪文件改动检查退出码为 **0**，检查器可执行性检查退出码为 **0**；当前 Lean 4.35.0 工具链含 `leanexport`。这项准备检查 **PASS**；后续最终导出和独立复验结果见上方。

## 有效资源

2026-11-30 17:42（北京时间）内存与 setup JSON 采样，其余配置沿用 17:10 的只读检查：当前进程实际可用逻辑 CPU 为 **22** 个，CPU cgroup 配额无限制；内存 cgroup 上限 **120 GiB**、当前用量约 **18.2 GiB**、按上限减用量约余 **101.8 GiB**，限制失败计数 **0**。工作盘共享文件系统约余 **787 TiB**，个人配额未能实测；用户已为任务分配 **512 GB**。`vm.max_map_count=2560000`，A 运行进程和 C Lake 进程的虚拟内存上限均为 unlimited。RH 根目录及依赖包编译 setup JSON 最近采样 **9,026** 个、**8,268,294,332** 字节。以上共享盘数值不代表个人可用配额。

2026-12-02 00:38（北京时间）资源采样：cgroup 内存用量约 **11.6 GiB / 120 GiB**，A 进程仍运行；C 原生编译以独立工作目录及低优先级运行，阈值保护已启用。工作盘共享文件系统空闲约 **783 TiB**；个人配额未实测。

2026-12-02 01:00（北京时间）采样：A 原进程及 C 有限组编译进程运行中，cgroup 内存用量约 **13.8 GiB / 120 GiB**；最终验收尚无回执。

2026-12-02 01:15（北京时间）采样：A 及 C 编译进程运行中，cgroup 内存用量约 **14.2 GiB / 120 GiB**；最终验收尚无回执。

2026-12-02 01:45（北京时间）采样：A 原进程运行，cgroup 内存用量约 **14.7 GiB / 120 GiB**。C 线审阅警告后于 01:47 续跑最终模块；最终验收尚无回执。

2026-12-02 02:30（北京时间）采样：A 原进程运行，cgroup 内存用量约 **19.0 GiB / 120 GiB**。C 独立题面编译已启动，执行内存保护；最终匹配复验尚无回执。

2026-12-02 02:50（北京时间）：隔离题面哈希符合固定值；最终导出使用本次原生对象，设置内存保护，独立匹配尚无回执。

2026-12-02 03:21（北京时间）：C 导出关联原生对象 `7dd2cce642cb577de30685e777aa492351caa61d13af89cc068dd8366c8c657e`，已启动固定检查器的受内存保护的独立复验，最终结果见下方回执。

2026-12-02 03:35（北京时间）C 独立复验脱敏回执：

```text
checker_source=5dc36dc15b7bee891a02406b78a8ac816a47baad
checker_binary_sha256=588c0b86a3cb5e9fbee489ec1d609435599d82b155df1bb4f5e6886d43e3a12e
jobs=1
input_bytes=5209477993
context_bytes=793592
isolated_challenge_sha256=75a70364fb0d9026f3220cf0ebae361cefb2df217f82a0cbd3279407d6728968
candidate_final_sha256=735e5e714a835a0b05288f13dc6166cb03a8d66f32d538b8dbb955a6328c3cfe
final_axioms=Classical.choice,Quot.sound,propext
con-leche: accepted 385 declarations, 2 axioms justified by the solution (206394 declarations accepted) (--verified)
con-leche: axiom CubePrime.primeBetweenCubes justified by the solution
con-leche: axiom CubePrime.primeStrictlyBetweenConsecutiveCubes justified by the solution
mode=match-final-435 step=compare_passed exit=0
```

A 线继续运行，最近 cgroup 内存用量约 **25.4 GiB / 120 GiB**。

2026-12-02 14:35（北京时间）采样：A 的 Lake 进程仍在 `rh_build`，有新模块完成；cgroup 内存用量约 **11.1 GiB / 120 GiB**。原生验收与 A 独立复验尚无结果。

## A 线停止记录

2026-12-03 18:06（北京时间）：按用户要求停止 A 线 RH 构建；原 Lake 进程已退出。summary 记录 `rh_build=FAIL`、`exit=143`、`stopped_at=rh_build`、`independent_export_replay=NOT_RUN`。退出由主动停止导致；原生合成和独立复验未完成。C 线的通过结果不代表 A 线通过。
