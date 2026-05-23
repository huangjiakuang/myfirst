# AGENTS.md — 开发规范

## 项目概述

<!-- 在此描述项目用途、技术栈和架构选型 -->

## 技术栈

- **语言**: <!-- 如 Python 3.12, TypeScript 5.x, Go 1.22 等 -->
- **框架**: <!-- 如 FastAPI, Next.js, Gin 等 -->
- **构建工具**: <!-- 如 uv, npm, pnpm, go mod 等 -->
- **测试**: <!-- 如 pytest, vitest, go test 等 -->
- **Lint/Format**: <!-- 如 ruff, eslint + prettier, golangci-lint 等 -->
- **类型检查**: <!-- 如 mypy, tsc, pyright 等 -->

## 编码规范

### 通用

- 遵循现有代码风格，保持一致性
- 不应添加不必要的注释；代码应自文档化
- 命名使用有意义的英文（禁止拼音）
- 文件编码：UTF-8，行尾：LF

### 命名约定

- **变量/函数**: `snake_case`（Python/Go） / `camelCase`（TypeScript）
- **类/类型**: `PascalCase`
- **常量**: `UPPER_SNAKE_CASE`
- **私有成员**: 前导下划线 `_`（Python）
- **文件/目录**: `snake_case`

### 导入规范

- 标准库 → 第三方库 → 本地模块，分组排序
- 避免循环依赖
- 显式导入所需内容，避免 `*`

### 错误处理

- 所有公开函数/API 必须正确处理错误/异常
- 返回明确的错误信息，不吞没异常
- 使用类型化异常而非裸字符串

### 函数设计

- 单一职责原则（一个函数只做一件事）
- 参数不超过 3-4 个；超过则封装为对象/结构体
- 尽量减少副作用

## 测试规范

- 核心逻辑必须包含单元测试
- 测试文件与被测文件同目录，后缀为 `_test`（如 `foo_test.go` / `foo_test.py`）
- 测试命名：`test_<被测函数>_<场景>` 或 `Test<被测函数>_<场景>`
- 测试应独立、可重复执行，不依赖外部环境
- 每次修改后执行测试：<!-- 填写命令，如 `pytest` / `npm test` / `go test ./...` -->

## Git 规范

- 分支命名：`feat/<描述>` / `fix/<描述>` / `chore/<描述>`
- 提交信息格式：`<type>(<scope>): <简短描述>`
  - 类型：`feat` `fix` `refactor` `test` `docs` `chore` `style`
  - 示例：`feat(api): add user login endpoint`
- 提交前检查 `git diff`，确保不包含密钥/凭据
- 不强制推送（`--force`）除非明确要求

## 项目结构

<!-- 填写后删除此注释 -->
```
src/
├── main/
├── handlers/
├── models/
├── services/
├── middleware/
└── utils/
tests/
docs/
```

## 构建与运行

> 以下命令由你填写，完成后删除此注释

```bash
# 安装依赖

# 本地开发启动

# 运行测试

# 运行 lint

# 类型检查
```

## 开发工作流

1. 了解需求
2. 阅读相关代码和测试
3. 编写代码，遵循上述规范
4. 确保 lint 和测试通过
5. 提交 PR

## 约束

- 不要删除或修改 `.gitignore`、`.github/` 下的 CI 文件，除非特别要求
- 不要提交密钥或凭据
- 使用统一的环境变量管理配置
