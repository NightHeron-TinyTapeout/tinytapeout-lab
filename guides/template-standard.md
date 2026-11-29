# 模板发布标准

每个模板仓库独立包含 src/、test/、docs/info.md、info.yaml、LICENSE、.github/workflows/、README.md、LESSON.md 和 UPSTREAM.md。不依赖本机绝对路径或旁边仓库。

## 发布门槛

- [ ] 完整实现设计；清除官方示例及空白项目字段。
- [ ] 明确输入输出、复位、时钟、ena 行为、双向 IO 方向。
- [ ] 独立参考模型或针对功能边界的自动测试通过。
- [ ] GF180 构建、precheck、门级测试与文档成功，并记录 commit 和 Actions URL。
- [ ] 面积符合所用 coupon 或已购额度；没有预先保证 1x1 可容纳。
- [ ] 实物测试说明可执行，列出所需外设。
- [ ] README 给出基础任务、扩展任务和测试步骤；保留许可证/来源/贡献。
- [ ] 从模板新建一次学生仓库，验证复制后配置和流水线。
- [ ] 设置 Template repository，发布经过验证的版本。

本次官方源版本：e0d770f2c5683019858465324f6a4c36e94504db。其 gds.yaml 使用 TinyTapeout/tt-gds-action@ttgf26c 和 pdk gf180mcuD；这里保留官方配置，不能只凭批次名字自行改成不存在的 tag。GF26d 接受情况需在实际门户验证。
