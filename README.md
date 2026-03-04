# Agent Learning Project (Go)

这是一个用 Go 构建简单 Agent 的学习项目，参考教程：  
<https://ampcode.com/notes/how-to-build-an-agent>

## 项目做了什么

- 使用 `anthropic-sdk-go` 与 Claude 对话
- 维护多轮会话上下文
- 支持工具调用（tool use）
- 内置 3 个本地工具：
  - `read_file`
  - `list_files`
  - `edit_file`
- 在 TTY 终端中对 Claude 的 Markdown 输出做基础格式化显示

## 快速开始

1. 安装 Go（建议 `1.24+`）
2. 配置 Anthropic API Key：

```bash
export ANTHROPIC_API_KEY=your_api_key
```

3. 安装依赖并运行：

```bash
go mod tidy
go run .
```

启动后你会看到：

```text
Chat with Claude (use 'ctrl-c' to quit)
You:
```

## 使用说明

- 在 `You:` 后输入问题，回车发送
- Agent 会自动决定是否调用工具
- `Ctrl + C` 退出

## 项目结构

- `main.go`: Agent 主流程、工具定义、工具实现、终端输出渲染
- `go.mod` / `go.sum`: 依赖管理

## 后续可扩展方向

- 增加更多工具（如执行命令、搜索、HTTP 请求等）
- 增加工具权限控制与路径沙箱
- 将工具注册与 Agent 主循环拆分到多个文件
- 补充单元测试与集成测试

