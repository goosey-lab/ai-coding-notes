# VCS：initreg 与 xmerge 参数速查

- **日期**：2026-10-22
- **更新**：2026-11-30（补充 DUT 范围初始化与 cfg 用法）
- **标签**：VCS · initreg · Xprop · RTL 仿真

依据：Synopsys《VCS User Guide V-2023.12》；其他版本应核对随安装提供的手册。本文为用法总结，命令未在 VCS 环境实跑。

## 1. 参数放在哪个阶段

| 功能 | 编译/展开：`vcs` | 仿真：`./simv` |
| --- | --- | --- |
| 设置启动初值 | `+vcs+initreg+random` 启用 | `+vcs+initreg+0/1/random/种子` 选值 |
| 使用 xmerge | `-xprop=xmerge` 启用并选择模式 | 正常启动，无须重复添加 |

三步流程 `vlogan → vcs → simv` 中，上述编译/展开选项加在 `vcs` 阶段。[1]

## 2. initreg 的基本用法

```bash
# 编译一次，启用初始化能力
vcs -sverilog -f filelist.f +vcs+initreg+random -o simv_init

# 以下运行命令任选一条
./simv_init +vcs+initreg+0
./simv_init +vcs+initreg+1
./simv_init +vcs+initreg+random
./simv_init +vcs+initreg+12345
```

| 运行参数的后缀 | 含义 |
| --- | --- |
| `0` | 各 bit 初值为 0 |
| `1` | 各 bit 初值为 1，如 8 位变量为 `8'hFF` |
| `random` | 各 bit 随机取 0/1，使用默认种子 |
| `12345` | 各 bit 随机取 0/1，使用种子 12345 |

数字 12345 是种子，不是寄存器赋值；0、1 有特殊含义，不能作为这里的随机种子。初始化在零时刻进行，随后由 RTL 正常驱动。只在运行阶段加参数不能替代编译时启用。[1]

按层级限定范围可使用 `+vcs+initreg+config+配置文件`；运行时配置可覆盖编译时配置，但编译时须已启用 initreg 支持。[1]

## 3. initreg config：只初始化 DUT

更新日期：2026-11-30。以下按 V-2023.12 手册整理，适用于 RTL 或门级仿真中需要限制初始化范围的场景；未在实际 VCS 环境运行。

### 3.1 推荐方案：一次编译，运行时选择配置

编译/展开阶段：

```bash
vcs -full64 -sverilog -f filelist.f +vcs+initreg+random -o simv
```

创建 `initreg_0.cfg`（将示例路径替换为展开后的真实 DUT 实例路径）：

```text
defaultvalue x
tree tb_top.dut 0 0
```

仿真阶段：

```bash
./simv +vcs+initreg+config+initreg_0.cfg
```

- `defaultvalue x`：全局排除 initreg；后续规则可以重新纳入指定范围。
- `tree tb_top.dut 0 0`：仅 DUT 及其所有后代实例中受支持的变量初始化为全 0。第一个 0 是深度，第二个 0 是初值。
- DUT 外部的 TB、VIP 等不受 initreg 影响；DUT 内部的模型仍属于所选范围。
- 若省略 defaultvalue，初始化也仅覆盖明确列出的范围。建议保留该行以明确意图。

正式参数关键字是 `config`，不是 `cfg`；.cfg 仅为文件扩展名。

### 3.2 配置语法速查

| 规则 | 作用 |
| --- | --- |
| `defaultvalue VALUE` | 全局默认行为；如使用须为首行，且只能出现一次 |
| `instance PATH VALUE` | 单个实例自身 |
| `tree PATH DEPTH VALUE` | 指定实例及其下级层次 |
| `module TYPE VALUE` | 指定模块类型的所有实例自身 |
| `modtree TYPE DEPTH VALUE` | 指定模块类型的所有实例及其下级层次 |

DEPTH 为 0 表示一直到叶子层；1 表示仅自身；2 表示自身及直接下级，以此类推。PATH 是实例层次名，TYPE 是模块定义名。

VALUE 可为 0（全零）、1（全一）、z（高阻）、x（排除初始化，不是强制赋 X）、random（逐 bit 随机 0/1）或 random 后跟种子，例如 `random 12345`。旧版手册（如 [2]）将范围规则中的 VALUE 标为可选，但 V-2023.12 未如此标注，因此统一显式指定，不依赖省略值的行为。

### 3.3 编译与运行阶段的组合

| vcs 编译/展开参数 | simv 运行参数 | 效果 |
| --- | --- | --- |
| `+vcs+initreg+random` | `+vcs+initreg+config+a.cfg` | 按 a.cfg 初始化，推荐 |
| `+vcs+initreg+config+a.cfg` | 无 | 使用编译阶段的配置 |
| `+vcs+initreg+config+a.cfg` | `+vcs+initreg+config+b.cfg` | b.cfg 替代 a.cfg，而非合并 |
| 无 initreg 编译选项 | `+vcs+initreg+config+a.cfg` | 不满足运行时配置前提 |

不应把范围放在运行时 cfg，而把初始化值放在另一条全局运行参数：

```bash
# 不推荐：全局 +0 被忽略，VCS 发出警告
./simv +vcs+initreg+config+initreg_0.cfg +vcs+initreg+0
```

运行时 config 与全局 0、1、random 同时出现时，以配置文件为准。随机种子是例外，可用 `+vcs+initreg+12345` 配合运行时 config 控制其中的随机初始化。若某条规则已经内嵌种子，不依赖其与全局种子的未验证优先级。

### 3.4 回归配置示例

下表每个文件第一行均为 `defaultvalue x`：

| 文件 | 第二行 |
| --- | --- |
| initreg_0.cfg | `tree tb_top.dut 0 0` |
| initreg_1.cfg | `tree tb_top.dut 0 1` |
| initreg_random.cfg | `tree tb_top.dut 0 random` |
| initreg_seed.cfg | `tree tb_top.dut 0 random 12345` |
| initreg_disable.cfg | 无（仅 defaultvalue x） |

排除 DUT 内某个 Memory model 子树：

```text
defaultvalue x
tree tb_top.dut 0 0
tree tb_top.dut.u_mem 0 x
```

如果要全局禁止 Memory/MDA 初始化，也可在编译时配合 `+vcs+initreg+random+nomem`；反之 `+vcs+initreg+random+noreg` 用于禁止非数组变量初始化。不要将 initreg 理解为仅初始化触发器。

### 3.5 检查实际生效范围

```bash
export VCS_PRINT_INITREG_INITIALIZATION=1
./simv +vcs+initreg+config+initreg_0.cfg
```

检查运行目录中的 `vcs_initreg_random_value.txt`，包括：

1. 文件存在且 DUT 中预期目标有初始化记录。
2. 没有 DUT 之外的初始化记录，例如 TB/VIP 独立实例。
3. 0/1/random 模式及排除规则符合预期；保留 cfg、种子、VCS 版本和日志便于复现。

建议在正式回归前，用含 DUT 子模块、独立 TB 变量及 Memory 的小型设计做 0/1/random/disable 四组对照，确认实际工具版本的行为。检查时应避免零时刻其他赋值干扰。

### 3.6 后仿使用边界

initreg 仅改变仿真启动状态，不证明复位逻辑正确，不会在运行中复位时自动重新执行；确定性初值可能掩盖缺失复位和 X 传播问题。保留不使用 initreg 的基线与复位/X 检查场景。该功能支持特定 Verilog/SystemVerilog 变量、Memory/MDA 和 sequential UDP 内部变量，不保证适用于全部对象或网表模型（如 named block、结构体、用户 task/function 内变量）。initreg 与 Xprop 的组合限制见下节。

## 4. xmerge 的基本用法

```bash
vcs -sverilog -f filelist.f -xprop=xmerge -o simv_xmerge
./simv_xmerge
```

`xmerge` 改变 X 的传播规则：控制条件为 X 时，受影响的结果更悲观地传播为 X。`initreg` 设置初值，两者用途不同。只写 `-xprop` 时默认使用 `tmerge`。[1]

## 5. 组合使用的版本限制

V-2023.12 的 Xprop “Limitations” 明确列出不支持与 `+vcs+initreg` 配合。以上两套命令应分别构建、运行；不能默认其他版本支持组合使用。[1]

## 参考资料

[1] Synopsys, *Verification Continuum™ VCS User Guide*, V-2023.12：

- Chapter 4：Initializing Verilog Variables, Registers, and Memories。
- Chapter 4：第 156–159 页（启用方式、Memory 选择与初始化报告）。
- Appendix C：第 1510–1514 页（配置规则、范围和实例示例）。
- Appendix D：第 1608–1609 页（运行阶段覆盖与参数优先级）。
- Chapter 12：Using X-Propagation、Specifying X-propagation Merge Mode、Limitations。

[公开镜像全文](https://device.report/m/21147a58a2161729f264107c63437223e00ed7e3bf0dc09504e86cb06b5da352)（文档作者为 Synopsys，镜像站点并非 Synopsys 官方发布站点）。

[2] Synopsys, *VCS MX/VCS MXi User Guide*, 旧版，Appendix C，C-23（配置语法中范围规则的值使用可选标记）。[公开镜像](https://www.francisz.cn/download/vcsmx_ug.pdf)。
