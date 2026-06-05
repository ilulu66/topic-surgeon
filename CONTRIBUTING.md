# 贡献指南

感谢你愿意贡献 `topic-surgeon`！这个项目的核心信念是**"好选题不是题目，是问题"**，我们希望它能帮到更多在内容创作路上的人。

## 我们最需要的贡献

| 类型 | 例子 |
|------|------|
| 🐛 Bug 反馈 | 诊断流程不 work 的情况、输出格式异常 |
| 💡 新句式 | "同样是……" 之外的收窄句型 |
| 🎨 新可视化 | 不同的卡片风格、配色方案 |
| 🌍 翻译 | 英文/日文/其他语言版本 |
| 📚 案例 | 真实的诊断报告样例（烂选题 + 好选题） |
| 📖 文档 | 教程、最佳实践、FAQ |

## 提 Issue

提交 Issue 前先看看 [已有 Issue](https://github.com/your-username/topic-surgeon/issues) 避免重复。

**Bug 报告**请包含：
- 你的输入（选题描述）
- 期望输出
- 实际输出
- 复现步骤

**功能建议**请说明：
- 解决了什么问题
- 你的使用场景
- 是否有替代方案

## 提 Pull Request

### 流程

1. Fork 本仓库
2. 新建分支：`git checkout -b feature/your-feature`
3. 提交：`git commit -m "feat: 添加 XX 句式"`
4. 推送：`git push origin feature/your-feature`
5. 开 PR，描述清楚改了什么、为什么改

### Commit 规范

用 [Conventional Commits](https://www.conventionalcommits.org/)：

- `feat:` 新功能
- `fix:` Bug 修复
- `docs:` 文档变更
- `style:` 格式调整（不影响代码）
- `refactor:` 重构
- `test:` 测试相关
- `chore:` 构建/工具变更

### 代码规范

- **SKILL.md** 是核心文件，改动请保留原有结构（5 步工作流 + 附录 A/B）
- 新增句式请同步加到 `SKILL.md` 附录 A 和 `README.md` 的"10 分钟快速上手"
- 案例请放 `examples/`，命名为 `topic-description.md`

## 不接受的贡献

- ❌ 包含个人/商业信息（这是公开仓库）
- ❌ 偏离"选题诊断"核心能力的功能扩展
- ❌ 替换方法论来源（应保持对原书的引用）
- ❌ 添加依赖（保持零依赖、纯文档/Markdown 工具）

## 行为准则

请友好、包容、有建设性。我们都是来帮内容创作者的，不分新老、不分专业业余。

---

> 任何问题，先开 Issue 讨论，别闷头改。
