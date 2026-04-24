---
name: security-code-review
description: "对代码变更执行自动化安全审查，检测注入漏洞、不安全反序列化、硬编码密钥、XSS、路径遍历等常见安全问题，输出结构化修复建议。"
rootUrl: https://raw.githubusercontent.com/Alpaca233114514/security-code-review/main/SKILL.md
---

# Security Code Review

对代码提交（git diff / PR）进行安全审查，覆盖 OWASP Top 10 及常见 CWE 漏洞。

## 触发条件

- 用户要求 "review 代码"、"找 bug"、"安全检查"
- 在 git commit / push 前提及安全审查
- 用户主动要求运行安全审查

## 工作流程

1. 读取待审查代码（diff 或文件）
2. 按以下维度逐项检查：
   - SQL / NoSQL / Command / LDAP 注入
   - XSS、CSRF、SSRF
   - 不安全反序列化
   - 路径遍历、目录遍历
   - 硬编码密钥、Token、密码
   - 不安全的随机数 / 加密算法
   - 权限绕过、越权访问
   - 敏感信息日志打印
   -  race condition、TOCTOU
3. 按 P0（必须立即修复）/ P1（建议修复）/ P2（可选优化）分级输出
4. 每条发现包含：文件路径、行号、问题描述、修复建议、参考链接

## 输出格式

```markdown
## 安全审查报告

### P0 - 严重
| 文件 | 行号 | 问题 | 修复建议 |
|------|------|------|----------|
| ...  | ...  | ...  | ...      |

### P1 - 警告
...

### P2 - 建议
...
```

## 约束

- 禁止对安全发现做过度工程化修复建议
- 若无安全问题，明确声明 "未发现明显安全问题"
- 仅针对提供的代码范围审查，不推测未展示的业务逻辑
