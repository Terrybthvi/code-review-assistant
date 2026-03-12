# Code Review Assistant - FAQ

常见问题解答

## 通用问题

### Q: Code Review Assistant 是什么？

A: Code Review Assistant 是一个 Claude Code Skill，可以自动审查代码质量、检查安全漏洞、性能问题和代码风格。

### Q: 如何安装？

A: 三种方式：
1. 复制到 `~/.claude/skills/` 目录
2. 从 GitHub 克隆到本地
3. 作为独立 Python 模块使用

### Q: 支持哪些编程语言？

A: 支持所有主流语言，包括 Python、JavaScript/TypeScript、Java、Go、Rust、C/C++ 等。

### Q: 审查需要多长时间？

A: 取决于代码量：
- 单个文件：几秒到十几秒
- 小型项目（<1000 行）：1-2 分钟
- 中型项目（1000-10000 行）：5-10 分钟
- 大型项目（>10000 行）：建议分模块审查

## 配置问题

### Q: 如何自定义审查规则？

A: 在项目根目录创建 `EXTEND.md` 文件：

```markdown
# Code Review Assistant - 项目配置

## 自定义规则

### 安全规则
- 禁止使用`eval()`
- 所有SQL查询必须参数化

### 忽略规则
- `tests/` - 测试文件
```

### Q: 如何忽略特定文件？

A: 在 `EXTEND.md` 的 `忽略规则` 部分添加：

```markdown
## 忽略规则

以下文件/路径跳过审查：
- `tests/` - 测试文件
- `*.min.js` - 压缩文件
- `vendor/` - 第三方库
```

### Q: 如何只审查某些维度？

A: 使用维度参数：

```bash
# 只检查安全性
/code-review-assistant 只检查安全性

# 检查安全性和性能
/code-review-assistant 检查安全性和性能
```

支持的维度：
- `style` - 代码风格
- `correctness` - 正确性
- `security` - 安全性
- `performance` - 性能
- `maintainability` - 可维护性
- `test` - 测试质量

## 使用问题

### Q: 如何审查 Pull Request？

A:

```bash
# 方式1：提供 PR 编号
/code-review-assistant 审查 PR #123

# 方式2：提供分支名
/code-review-assistant 审查分支 feature/new-feature
```

### Q: 审查结果不准确怎么办？

A: 代码审查基于常见最佳实践，可能不完全适用于你的项目。建议：

1. 使用 `EXTEND.md` 定义项目规范
2. 对建议进行人工判断
3. 持续优化配置，让 Assistant 更懂你的项目

### Q: 为什么有些问题没有检测到？

A: 可能的原因：
- 问题类型不在当前审查维度中
- 代码逻辑过于复杂，AI 难以静态分析
- 需要运行时信息才能检测

建议：结合动态分析工具（如测试覆盖率、性能分析）一起使用。

### Q: 审查报告如何保存？

A: 审查报告会在对话中直接展示。你可以：

1. 手动复制报告内容
2. 要求 Claude 保存到文件：
   ```
   请把审查报告保存为 review-report.md
   ```

## 技术问题

### Q: Assistant 会修改我的代码吗？

A: 不会。Assistant 只会：
- 分析代码
- 指出问题
- 提供修复建议和示例

你需要手动应用修改，或者明确要求 Claude 帮你修改。

### Q: 审查会泄露我的代码吗？

A: 代码审查在本地进行，只有在你使用 Claude Code 的云服务时才会上传代码。请注意：
- 不要上传敏感代码（密钥、密码等）
- 企业用户建议使用私有部署

### Q: 可以离线使用吗？

A: 需要 Claude Code 运行。如果使用本地 LLM，理论上可以离线，但效果可能不如云端模型。

## 集成问题

### Q: 可以集成到 CI/CD 吗？

A: 可以。示例 GitHub Actions 配置：

```yaml
name: Code Review
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Code Review
        run: |
          # 需要配置 Claude Code 环境
          claude-code /code-review-assistant pr:${{ github.event.number }}
```

### Q: 可以和其他工具配合使用吗？

A: 可以。建议组合：
- **Linter**（如 ESLint、Pylint）：检查语法和风格
- **Type Checker**（如 mypy、TypeScript）：检查类型
- **Security Scanner**（如 Bandit、Snyk）：扫描安全漏洞
- **Code Review Assistant**：整体质量审查

## 其他问题

### Q: 如何报告 bug？

A: 请在 [GitHub Issues](https://github.com/zwlh/code-review-assistant/issues) 提交 Issue，包含：
- 复现步骤
- 预期行为 vs 实际行为
- 环境信息

### Q: 如何贡献？

A: 欢迎！请查看 [CONTRIBUTING.md](../CONTRIBUTING.md) 了解详情。

### Q: 有商业支持吗？

A: 目前是开源项目，不提供商业支持。欢迎在 Discussions 中提问。

---

还有其他问题？请在 [Discussions](https://github.com/zwlh/code-review-assistant/discussions) 中提问！
