# Code Review Best Practices

代码审查最佳实践指南

## 核心原则

### 1. 建设性反馈

❌ **不好的反馈**：
> "这个代码写得不好"

✅ **好的反馈**：
> "建议将这个函数拆分为更小的函数，每个函数只做一件事。这样可以提高可读性和可测试性。"

### 2. 解释原因

❌ **不好的反馈**：
> "改用列表推导式"

✅ **好的反馈**：
> "建议使用列表推导式，因为：
- 代码更简洁
- 性能更好（比循环快 10-20%）
- Pythonic 风格

示例：
```python
# 之前
result = []
for item in items:
    result.append(item * 2)

# 之后
result = [item * 2 for item in items]
```"

### 3. 优先级明确

按优先级分类问题：

- 🔴 **高优先级**：安全漏洞、严重 bug、性能瓶颈
- 🟡 **中优先级**：代码风格、可读性、小性能问题
- 🟢 **低优先级**：微小改进、建议性质

## 审查清单

### 安全性

- [ ] SQL 注入风险
- [ ] XSS 漏洞
- [ ] 硬编码密钥/密码
- [ ] 不安全的随机数生成
- [ ] 权限检查缺失
- [ ] 敏感信息日志

### 性能

- [ ] N+1 查询问题
- [ ] 不必要的循环嵌套
- [ ] 缺少缓存
- [ ] 大文件未使用流式处理
- [ ] 未释放的资源

### 可维护性

- [ ] 代码重复
- [ ] 过长的函数（>50 行）
- [ ] 过多的参数（>5 个）
- [ ] 魔法数字
- [ ] 缺少文档字符串

### 测试

- [ ] 关键路径缺少测试
- [ ] 边界条件未测试
- [ ] 异常情况未覆盖
- [ ] Mock 使用不当

## 常见问题模式

### 1. 过早优化

❌ **不要**：
> "这个变量应该用位运算代替乘法"

✅ **应该**：
> "这个循环在性能关键路径上，建议使用更高效的算法"

### 2. 风格争论

❌ **不要**：
> "单引号应该改成双引号"

✅ **应该**：
> 遵循项目现有的风格配置（如 .editorconfig、prettier 配置）

### 3. 个人偏好

❌ **不要**：
> "我不喜欢这个变量名"

✅ **应该**：
> "变量名可以更描述性，比如 `user_data` 改为 `authenticated_user`"

## 沟通技巧

### 提问而非命令

❌ **命令式**：
> "你必须修复这个问题"

✅ **询问式**：
> "你觉得这样改会不会更好？"

### 承认不确定性

❌ **绝对化**：
> "这是唯一正确的做法"

✅ **谦虚**：
> "根据我的经验，这样做通常更好。你的想法呢？"

### 先肯定再建议

✅ **三明治法**：
> "这个函数的思路很好！我有一个小建议：如果在这里添加错误处理会更健壮。整体代码很清晰！"

## 不同场景的审查策略

### 新手代码

- 重点关注：基本规范、安全漏洞
- 耐心解释：提供学习资源
- 鼓励为主：肯定做得好的地方

### 经验开发者

- 重点关注：架构设计、性能优化
- 讨论式反馈：探讨不同方案的优劣
- 尊重选择：接受合理的技术决策

### 紧急修复

- 重点关注：是否解决了问题、是否引入新问题
- 快速审查：不要过度追求完美
- 跟进优化：记录技术债务，后续处理

## 学习资源

### 通用代码审查

- [Google Code Review Guide](https://google.github.io/eng-practices/review/)
- [Effective Code Review](https://medium.com/@palantir/code-reviews-best-practices-5c08ee29c749)

### 语言特定

#### Python
- [PEP 8](https://pep8.org/)
- [The Zen of Python](https://www.python.org/dev/peos/pep-0020/)

#### JavaScript/TypeScript
- [Airbnb Style Guide](https://github.com/airbnb/javascript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### 安全

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Secure Coding Practices](https://wiki.sei.cmu.edu/confluence/display/seccode/Top+10+Secure+Coding+Practices)

---

持续学习和改进是优秀代码审查者的关键！
