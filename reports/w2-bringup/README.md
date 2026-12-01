# W2 · 环境搭建与模块验证材料索引

> **正本在团队仓，此处只贴地址。**
> 按本仓约定「同一份文件不在两边各存一份，需要引用时贴链接」。

- 团队仓：https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot
- 对应 Issue：**[#16 [W2-03] 电气系统设计、独立CAD建模与控制接口测试](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/issues/16)**（负责人：组长）
- 归档状态：**已合并进 `main`**（PR [#17](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/pull/17)，经 `chenpingan1205` Review 后合并，2026-11-30）
- 合并提交：`007f6ff`（8 个文件，+457 行）

## 一、交付清单

| # | 文件 | 内容 | 团队仓位置 |
|---|---|---|---|
| 1 | W2-01 电气连接方案 | 12V 动力 / 5V 控制 / 3.3V 逻辑三级架构，含上电与接线流程、共地要求 | [hardware/w2-bringup/electrical_connection.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/main/hardware/w2-bringup/electrical_connection.md) |
| 2 | W2-02 BOM 核对记录 | 逐件核对 BOM，区分「BOM 已列明」与「工程兼容性已验证」 | [hardware/w2-bringup/bom_check.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/main/hardware/w2-bringup/bom_check.md) |
| 3 | W2-03 电源分配方案 | 动力与逻辑分路供电的电源树、限流与压降考虑 | [hardware/w2-bringup/power_distribution.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/main/hardware/w2-bringup/power_distribution.md) |
| 4 | W2-04 模块验证流程 | 模块 A—E 验证顺序、测试前安全检查表、实验记录模板、W2 验收汇总 | [tests/w2-bringup/module_test_plan.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/main/tests/w2-bringup/module_test_plan.md) |
| 5 | ESP32 串口测试程序 | 最小验证：电脑识别、编译上传、串口输出（115200） | [firmware/w2-serial-test/ESP32_Serial_Test.ino](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/main/firmware/w2-serial-test/ESP32_Serial_Test.ino) |

分类依据团队仓目录约定：`hardware/` 放 BOM、接线与器件说明，`tests/` 放测试流程与记录，`firmware/` 放固件与烧录说明；同周产物统一收在 `w2-bringup/`（固件为 `w2-serial-test/`）子目录下。

## 二、我在其中的角色

| 项 | 说明 |
|---|---|
| 岗位 | 组长 / 集成协调 |
| 负责边界 | 电源与安全链路（W2-01、W2-03）、BOM 与预算台账（W2-02）、验证流程与记录规范（W2-04） |
| 可核验证据 | [Issue #16](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/issues/16) + PR [#17](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/pull/17)（`chenpingan1205` APPROVED）+ 合并提交 `007f6ff` |

## 三、状态说明（不要误读）

- 以上第 1—4 份是**方案与计划**，第 5 份是**最小固件**；**均不代表电机、编码器或整机功能已通过验证**。
- `module_test_plan.md` 第 9 节的 W2 验收汇总，没有实测数据的项按约定标「未测」，不写「通过」。
- BOM 中缺失的关键参数（电机堵转/启动电流、DC-DC 最大输出电流、开关直流额定）在实测补齐前不作已知条件使用。

## 四、与 Issue #16 验收项的对照

| Issue #16 要求 | 状态 | 说明 / 证据位置 |
|---|---|---|
| 核对最新 BOM | 部分完成 | `bom_check.md`：逐件核对并标出缺失参数，**兼容性未验证** |
| 12V/5V 电源分配方案 | 完成（方案） | `power_distribution.md` |
| 完整电气连接图 | 完成（方案） | `electrical_connection.md`，Mermaid 接线图 + 接线流程 |
| 低风险模块验证流程 | 完成（计划） | `module_test_plan.md`，含安全检查表与记录模板 |
| ESP32/TB6612/电机/编码器接口核对 | 部分完成 | 引脚与信号已列；**编码器电平、堵转电流 BOM 未给** |
| 启动/堵转电流与电源、驱动板匹配 | **未完成** | 需实测，现无数据 |
| 急停硬件断电方案审核 | 部分完成 | 方案与切断路径已写，**未做断电实测** |
| 编码器读取程序 | **未完成** | 本批只有串口最小程序 |
| 200ms 通信超时保护 | **未完成** | 仅写入测试计划模块 D |
| 程序整合与编译测试 | 部分完成 | 仅 `ESP32_Serial_Test.ino` 编译验证（GPIO/PWM 未写） |
| 主底盘 CAD 建模（任务二） | **未完成** | 不在本批交付范围 |
| GPIO/PWM 接口测试程序（任务三） | **未完成** | 需补 `firmware/interface_test/` 与测试记录 |

> 结论：这批材料覆盖 Issue #16 的**设计方案部分**，不构成任务完成。PR #17 虽已合并，**Issue 保持 open、验收框不勾**，待实测数据、主底盘 CAD 与 GPIO/PWM 测试补齐后再逐项勾选。

<sub>更新：2026-11-30 ｜ W2</sub>


