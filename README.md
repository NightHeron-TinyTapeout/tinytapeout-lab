# NightHeron TinyTapeout 学习导航

状态：2026-11-29 已发布课程规划与骨架；组织及 7 个独立仓库已创建。所有课程设计待实现，尚无已验证可流片项目。

## 学习路线

Wokwi 入门 → 按钮计数器 → PWM → LFSR → UART。每个课程独立仓库；先选一个完成，不要求全部流片。

| 仓库（计划名称） | 难度 | 学习重点 | 状态 |
|---|---|---|---|
| [ttgf-button-counter](https://github.com/NightHeron-TinyTapeout/ttgf-button-counter) | 入门 1 | 同步、消抖、边沿检测、模 10 计数、七段译码 | 骨架，待实现/测试/GDS |
| [ttgf-pwm](https://github.com/NightHeron-TinyTapeout/ttgf-pwm) | 入门 2 | 计数器、比较器、占空比、时钟使能 | 骨架，待实现/测试/GDS |
| [ttgf-lfsr](https://github.com/NightHeron-TinyTapeout/ttgf-lfsr) | 中级 | 反馈多项式、状态空间、参考模型、自检 | 骨架，待实现/测试/GDS |
| [ttgf-uart](https://github.com/NightHeron-TinyTapeout/ttgf-uart) | 进阶 | 波特率计数、采样、状态机、握手 | 骨架，待实现/测试/GDS |

## 如何开始

当前还不能作为成品交给学生。维护者先实现课程、完善测试和文档，验证 GF 构建后发布 v1.0。

发布后，学生从对应模板 Use this template 创建自己的仓库；修改设计与文档，跑通测试及 GDS，再在 Tiny Tapeout 原 Wokwi 项目中 Change Repo → Submit a new revision。

- [学生操作说明](guides/student-workflow.md)
- [模板发布标准](guides/template-standard.md)
- [组织与权限规划](guides/organization.md)
- [提交记录空表](tracking/submissions.csv)

课程模板放组织，第一期学生作品建议先放各自账号，降低门户授权复杂度。需要统一保管时再在组织内建学生独立仓库。

## 维护者入口

- [组织首页](https://github.com/NightHeron-TinyTapeout)
- [GF 公共基础模板](https://github.com/NightHeron-TinyTapeout/ttgf-lab-base)

5 个工程仓库已开启 Template repository；可以用 Use this template 复制骨架，但不代表功能实现或流片验证已完成。
