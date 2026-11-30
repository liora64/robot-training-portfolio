# W2 · 环境搭建与模块验证材料索引

> **正本在团队仓，此处只贴地址。**
> 按本仓约定「同一份文件不在两边各存一份，需要引用时贴链接」。

- 团队仓：https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot
- 归档分支：`feat/liora64-w2-bringup`（PR 合并后可把链接里的分支名换成 `main`）
- 新建 PR：https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/pull/new/feat/liora64-w2-bringup

## 一、交付清单

| # | 文件 | 内容 | 团队仓位置 |
|---|---|---|---|
| 1 | W2-01 电气连接方案 | 12V 动力 / 5V 控制 / 3.3V 逻辑三级架构，含上电与接线流程、共地要求 | [hardware/w2-bringup/electrical_connection.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/feat/liora64-w2-bringup/hardware/w2-bringup/electrical_connection.md) |
| 2 | W2-02 BOM 核对记录 | 逐件核对 BOM，区分「BOM 已列明」与「工程兼容性已验证」 | [hardware/w2-bringup/bom_check.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/feat/liora64-w2-bringup/hardware/w2-bringup/bom_check.md) |
| 3 | W2-03 电源分配方案 | 动力与逻辑分路供电的电源树、限流与压降考虑 | [hardware/w2-bringup/power_distribution.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/feat/liora64-w2-bringup/hardware/w2-bringup/power_distribution.md) |
| 4 | W2-04 模块验证流程 | 模块 A—E 验证顺序、测试前安全检查表、实验记录模板、W2 验收汇总 | [tests/w2-bringup/module_test_plan.md](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/feat/liora64-w2-bringup/tests/w2-bringup/module_test_plan.md) |
| 5 | ESP32 串口测试程序 | 最小验证：电脑识别、编译上传、串口输出（115200） | [firmware/w2-serial-test/ESP32_Serial_Test.ino](https://github.com/liora64/Track-B-Magnetic-Wall-Climbing-Robot/blob/feat/liora64-w2-bringup/firmware/w2-serial-test/ESP32_Serial_Test.ino) |

分类依据团队仓目录约定：`hardware/` 放 BOM、接线与器件说明，`tests/` 放测试流程与记录，`firmware/` 放固件与烧录说明；同周产物统一收在 `w2-bringup/`（固件为 `w2-serial-test/`）子目录下。

## 二、我在其中的角色

| 项 | 说明 |
|---|---|
| 岗位 | 组长 / 集成协调 |
| 负责边界 | 电源与安全链路（W2-01、W2-03）、BOM 与预算台账（W2-02）、验证流程与记录规范（W2-04） |
| 可核验证据 | 团队仓分支 `feat/liora64-w2-bringup` 的提交记录 + 对应 PR |

## 三、状态说明（不要误读）

- 以上第 1—4 份是**方案与计划**，第 5 份是**最小固件**；**均不代表电机、编码器或整机功能已通过验证**。
- `module_test_plan.md` 第 9 节的 W2 验收汇总，没有实测数据的项按约定标「未测」，不写「通过」。
- BOM 中缺失的关键参数（电机堵转/启动电流、DC-DC 最大输出电流、开关直流额定）在实测补齐前不作已知条件使用。

<sub>更新：2026-11-30 ｜ W2</sub>
