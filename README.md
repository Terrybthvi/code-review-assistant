# Code Review Assistant

> 全面的代码审查助手，自动检查代码质量、安全漏洞、性能问题

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-2.0.0-orange.svg)](https://github.com/zwlh/code-review-assistant)
[![Skill](https://img.shields.io/badge/Claude_Code-Skill-green.svg)](https://claude.ai/code)

## 功能特性

- **六大审查维度**：代码风格、正确性、安全性、性能、可维护性、测试
- **智能项目分析**：自动识别项目类型、语言、框架
- **自定义规则**：支持项目级配置（EXTEND.md）
- **灵活审查**：支持全量审查或指定维度
- **详细报告**：生成专业格式的审查报告，包含评级和改进建议
- **建设性反馈**：每个问题都提供具体的修复方案和代码示例

## 使用方法

### 方式一：在 Claude Code 中使用

直接在对话中触发：

```bash
# 审查单个文件
/code-review-assistant 审查这个文件 src/user.py

# 审查 PR
/code-review-assistant 审查 PR #123

# 指定审查维度
/code-review-assistant 只检查安全性

# 审查整个项目
/code-review-assistant 审查整个项目
```

### 方式二：复制到你的 Claude Code Skills 目录

```bash
# macOS/Linux
cp -r code-review-assistant ~/.claude/skills/

# Windows
xcopy /E /I code-review-assistant %APPDATA%\Claude\skills\code-review-assistant
```

### 方式三：作为独立脚本使用

```bash
# 克隆仓库
git clone https://github.com/zwlh/code-review-assistant.git
cd code-review-assistant

# 运行审查
python -m code_review_assistant review path/to/code.py
```

## 审查维度

| 维度 | 说明 | 优先级 |
|------|------|--------|
| **代码风格** | 命名规范、格式、注释 | 中 |
| **正确性** | 逻辑错误、边界条件 | 高 |
| **安全性** | SQL注入、XSS、权限问题 | 高 |
| **性能** | 算法复杂度、资源使用 | 中 |
| **可维护性** | 代码重复、耦合度 | 中 |
| **测试** | 测试覆盖率、测试质量 | 低 |

## 项目级配置

在项目根目录创建 `EXTEND.md` 来自定义审查规则：

```markdown
# Code Review Assistant - 项目配置

## 项目规范

### 编程语言
- 主语言：Python 3.11+
- 次语言：TypeScript 5.0+

### 命名规范
- 变量：snake_case (Python), camelCase (TypeScript)
- 常量：UPPER_SNAKE_CASE
- 类：PascalCase

## 自定义规则

### 安全规则
- 禁止使用`eval()`和`exec()`
- 所有SQL查询必须使用参数化

### 忽略规则
- `tests/` - 测试文件
- `*.generated.py` - 自动生成文件
```

## 使用示例

### 示例 1: 审查单个文件

```python
# user.py
class user:
    def __init__(self,n):
        self.name=n
    def get(self):
        return self.name
```

**审查结果**：
- 🟡 命名不符合规范（类名应使用 PascalCase）
- 🟡 缺少类型注解
- 🟡 缺少文档字符串

### 示例 2: 安全问题检测

```python
# 存在 SQL 注入风险的代码
query = f"SELECT * FROM users WHERE name = '{user_input}'"
cursor.execute(query)
```

**审查结果**：
- 🔴 **严重问题**：SQL 注入风险
  - 风险：攻击者可以通过 user_input 执行任意 SQL
  - 修复：使用参数化查询

### 示例 3: 性能问题

```python
# 循环内查询数据库
for user_id in user_ids:
    user = db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

**审查结果**：
- 🟡 性能问题：循环内数据库查询
  - 影响：N+1 查询问题
  - 优化：使用批量查询或 JOIN

## 报告格式

审查完成后，会生成包含以下内容的报告：

- 📊 **总体评分**：各维度得分和评级
- ✅ **优点**：代码中的亮点
- 🚀 **优先改进项**：按优先级排序的改进建议
- 详细的问题分析和修复方案

## 支持的编程语言

- Python
- JavaScript / TypeScript
- Java
- Go
- Rust
- C / C++
- 其他主流语言

## 技术要求

- Claude Code (推荐) 或兼容的 AI 助手
- Python 3.6+ (独立使用时)

## 安装

```bash
# 克隆仓库
git clone https://github.com/zwlh/code-review-assistant.git

# 复制到 Claude Code skills 目录
cp -r code-review-assistant ~/.claude/skills/
```

## 贡献

欢迎贡献！请查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详情。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 相关资源

- [Claude Code 官方文档](https://github.com/anthropics/claude-code)
- [代码审查最佳实践](docs/best-practices.md)
- [常见问题](docs/faq.md)

## 作者

zwlh

## 致谢

- 感谢 Claude Code 团队提供的优秀工具
- 感谢所有贡献者的反馈和建议

---

*让代码审查变得简单高效！*
