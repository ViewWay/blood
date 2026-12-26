# Evidence 目录

本目录存放 Blood 仓库的**测试运行结果与行为验证记录**（evidence）：每条记录对应一次可复现的命令执行及其输出摘要，用于支撑 docs/features 规格与 docs/test-cases 用例矩阵中的行为断言。

## 状态约定

- 每条登记项在 `evidence-log.md` 中有唯一 ID、对应命令与状态。
- 当前**所有条目状态均为「待执行」**：尚无任何验证在本目录登记过实际运行结果。执行后由执行者把状态改为「已执行」，并附命令输出摘要与执行时间；不得回填虚构结果。
- 尚未运行的测试不得声称通过；行为断言在证据落档前一律视为未验证。

## 相关文档

- 证据登记表：[evidence-log.md](evidence-log.md)
- 用例矩阵：[../test-cases/test-matrix.md](../test-cases/test-matrix.md)
- 测试基础设施说明：[../guide/testing.md](../guide/testing.md)
- 所有权规则规格：[../features/ownership-spec.md](../features/ownership-spec.md)