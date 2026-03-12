# Contributing to Code Review Assistant

感谢你对 Code Review Assistant 的关注！我们欢迎各种形式的贡献。

## 如何贡献

### 报告问题

如果你发现了 bug 或有功能建议：

1. 检查 [Issues](https://github.com/zwlh/code-review-assistant/issues) 是否已存在相同问题
2. 如果没有，创建新的 Issue，提供：
   - 清晰的标题
   - 详细的问题描述
   - 复现步骤（如果是 bug）
   - 预期行为 vs 实际行为
   - 环境信息（操作系统、Python 版本等）

### 提交代码

1. **Fork 仓库**
   ```bash
   # 在 GitHub 上点击 Fork 按钮
   ```

2. **克隆你的 fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/code-review-assistant.git
   cd code-review-assistant
   ```

3. **创建特性分支**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **进行修改**
   - 遵循现有的代码风格
   - 添加必要的文档
   - 确保修改通过测试

5. **提交更改**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

   提交信息格式：
   - `feat:` - 新功能
   - `fix:` - 修复 bug
   - `docs:` - 文档更新
   - `style:` - 代码格式
   - `refactor:` - 重构
   - `test:` - 测试相关
   - `chore:` - 构建/工具

6. **推送到你的 fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **创建 Pull Request**
   - 在 GitHub 上创建 PR
   - 填写 PR 模板
   - 等待审查

### 代码规范

- 遵循 [PEP 8](https://pep8.org/) 代码风格
- 添加适当的文档字符串
- 编写测试覆盖新功能
- 更新相关文档

### 测试

在提交 PR 前，请确保：

```bash
# 运行测试（如果有）
python -m pytest tests/

# 检查代码风格
flake8 .
```

## 添加新的审查规则

如果你想添加新的审查规则或检查项：

1. 在 `SKILL.md` 中添加新的检查项
2. 更新 `README.md` 中的功能列表
3. 在 `docs/` 中添加规则说明文档
4. 提供测试用例

## 文档贡献

改进文档同样重要！你可以：

- 修正错别字和语法错误
- 添加更多使用示例
- 翻译文档
- 改进文档结构和可读性

## 行为准则

- 尊重所有贡献者
- 接受建设性批评
- 关注对社区最有利的事情
- 对不同观点表示同理心

## 获取帮助

如果你有任何问题：

- 查看 [文档](docs/)
- 在 [Discussions](https://github.com/zwlh/code-review-assistant/discussions) 中提问
- 联系维护者

---

再次感谢你的贡献！
