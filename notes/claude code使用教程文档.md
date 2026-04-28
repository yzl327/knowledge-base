好的，下面是 **Markdown 版 Claude Code 安装使用教程**，你可以直接复制到 `.md` 文件中使用。

---

# Claude Code 安装使用教程

## 目录
- [一、Claude Code 是什么](#一claude-code-是什么)
- [二、安装前准备](#二安装前准备)
- [三、安装 Claude Code](#三安装-claude-code)
- [四、配置 Claude Code](#四配置-claude-code)
- [五、首次运行 Claude Code](#五首次运行-claude-code)
- [六、Claude Code 的基本使用方法](#六claude-code-的基本使用方法)
- [七、常用使用场景](#七常用使用场景)
- [八、一个典型使用流程](#八一个典型使用流程)
- [九、常用命令示例](#九常用命令示例)
- [十、常见问题](#十常见问题)
- [十一、使用 Claude Code 的技巧](#十一使用-claude-code-的技巧)
- [十二、示例提示词](#十二示例提示词)
- [十三、与 GitHub 结合使用](#十三与-github-结合使用)
- [十四、注意事项](#十四注意事项)
- [十五、总结](#十五总结)

---

## 一、Claude Code 是什么

Claude Code 是 Anthropic 提供的一种面向开发者的 AI 编程工具，通常用于：

- 代码编写
- 代码补全
- 代码解释
- 项目分析
- 调试辅助
- 文件修改建议

它可以帮助开发者在终端或编辑器中更高效地完成编程任务。

---

## 二、安装前准备

在安装 Claude Code 之前，建议先准备好以下环境：

### 1. 一个可用的 Claude / Anthropic 账号
你通常需要先注册并登录 Anthropic 相关服务。

### 2. 支持的操作系统
常见支持环境包括：

- macOS
- Linux
- Windows（有时通过 WSL、终端工具或特定方式使用）

### 3. 终端环境
你需要能打开命令行工具，例如：

- macOS：Terminal
- Windows：PowerShell / CMD / Windows Terminal / WSL
- Linux：Terminal

### 4. Node.js 或其他依赖
某些版本的 Claude Code 可能依赖 Node.js，建议先安装最新版稳定版。

检查 Node.js 是否安装成功：

```bash
node -v
npm -v
```

如果输出版本号，说明安装成功。

---

## 三、安装 Claude Code

> 以下步骤为常见安装流程，具体命令请以官方文档为准。

### 方式一：通过 npm 安装

如果 Claude Code 提供 npm 包，可以使用类似方式安装：

```bash
npm install -g @anthropic-ai/claude-code
```

安装完成后，检查是否安装成功：

```bash
claude --version
```

如果能看到版本号，说明安装完成。

---

### 方式二：通过官方安装脚本

有些工具会提供一键安装命令，例如：

```bash
curl -fsSL https://... | bash
```

或者：

```bash
bash <(curl -fsSL https://...)
```

如果你看到官方安装页提供了命令，直接复制执行即可。

---

### 方式三：通过包管理器安装

部分平台可能支持：

- Homebrew
- apt
- pip
- 其他包管理方式

例如（仅示例）：

```bash
brew install claude-code
```

如果你不确定安装方式，优先查看官方说明页面。

---

## 四、配置 Claude Code

安装完成后，通常还需要进行配置。

### 1. 登录或认证
常见方式可能包括：

- 浏览器登录
- API Key 登录
- 终端授权

如果需要 API Key，通常要先在 Anthropic 控制台申请。

### 2. 设置环境变量
如果工具需要 API Key，可以配置环境变量，例如：

#### macOS / Linux
```bash
export ANTHROPIC_API_KEY="你的API_KEY"
```

#### Windows PowerShell
```powershell
$env:ANTHROPIC_API_KEY="你的API_KEY"
```

为了长期生效，可以把它写入 shell 配置文件中，例如：

- `~/.bashrc`
- `~/.zshrc`

---

## 五、首次运行 Claude Code

安装和配置完成后，可以在终端中输入：

```bash
claude
```

或者官方提供的启动命令。

如果启动成功，你通常会看到：

- 交互式命令界面
- 欢迎信息
- 输入提示符

这时就可以开始和 Claude Code 对话了。

---

## 六、Claude Code 的基本使用方法

### 1. 直接提问
你可以直接输入问题，例如：

```text
帮我解释这段 JavaScript 代码
```

```text
帮我生成一个 Python 爬虫示例
```

### 2. 让它分析项目
你可以让它读取当前项目代码并分析结构：

```text
请帮我分析当前项目的目录结构
```

### 3. 让它修改文件
你可以让 Claude Code 帮你修改某个文件，例如：

```text
请帮我优化 app.js 的代码
```

有些工具会要求你确认修改，建议仔细检查后再保存。

### 4. 让它生成代码
例如：

```text
帮我写一个 React 登录页
```

```text
帮我写一个 Python Flask 接口
```

---

## 七、常用使用场景

Claude Code 很适合以下场景：

### 1. 代码解释
读不懂老代码时，让它帮你解释逻辑。

### 2. 代码重构
对复杂代码进行重构和优化。

### 3. bug 排查
把报错信息贴给它，让它帮你分析原因。

### 4. 生成新功能
根据需求生成页面、接口、脚本等。

### 5. 文档编写
生成 README、接口说明、注释等。

---

## 八、一个典型使用流程

下面是一个常见的使用步骤：

### 第一步：进入项目目录
```bash
cd your-project
```

### 第二步：启动 Claude Code
```bash
claude
```

### 第三步：输入需求
例如：

```text
请帮我查看这个项目的结构，并告诉我入口文件在哪里。
```

### 第四步：根据建议进行确认
如果 Claude Code 提议修改文件，先确认是否合理。

### 第五步：保存和测试
修改完成后，运行项目确认效果。

---

## 九、常用命令示例

不同版本的 Claude Code 命令可能不同，这里只列出常见思路：

```bash
claude
claude --help
claude --version
```

如果支持指定文件或项目路径，也可能类似：

```bash
claude path/to/project
```

---

## 十、常见问题

### 1. 命令找不到
如果输入 `claude` 后提示找不到命令，可能原因有：

- 没有安装成功
- PATH 环境变量没配置好
- 安装到了别的环境里

解决办法：

```bash
claude --version
which claude
```

在 Windows 上可以检查安装路径是否加入环境变量。

---

### 2. 无法登录或认证失败
可能原因：

- API Key 错误
- 网络问题
- 账号权限不足

建议：

- 检查 Key 是否复制正确
- 确认网络可访问官方服务
- 查看官方文档中的认证说明

---

### 3. 代码修改后效果不对
建议你：

- 先让它只分析，不要直接修改
- 分步执行修改建议
- 每次修改后进行测试

---

### 4. 生成内容不符合预期
可以通过更清晰的提示词来改善，例如：

```text
请用 Vue3 + TypeScript 编写一个登录页面，要求包含用户名、密码和登录按钮。
```

提示越具体，结果越准确。

---

## 十一、使用 Claude Code 的技巧

1. 提示词尽量明确
2. 让它先分析，再修改
3. 大项目建议分模块处理
4. 重要修改前先备份
5. 对生成代码进行人工检查
6. 结合 Git 做版本管理

---

## 十二、示例提示词

你可以直接这样和 Claude Code 交互：

```text
请帮我解释这个项目的目录结构。
```

```text
请找出这段代码中的 bug，并给出修改建议。
```

```text
请帮我把这个函数重构得更清晰。
```

```text
请根据当前项目风格，新增一个用户登录接口。
```

---

## 十三、与 GitHub 结合使用

Claude Code 和 GitHub 结合使用会非常高效：

1. 从 GitHub 克隆项目到本地
2. 用 Claude Code 辅助分析和修改
3. 用 Git 记录每次修改
4. 修改完成后 push 到 GitHub

常见流程：

```bash
git clone https://github.com/用户名/仓库.git
cd 仓库
claude
git add .
git commit -m "优化登录模块"
git push
```

---

## 十四、注意事项

- 不要把敏感信息直接交给 AI
- 修改前最好备份代码
- AI 生成代码后要自己测试
- 生产环境代码要人工审核
- 保持 Git 版本提交习惯

---

## 十五、总结

Claude Code 是一个很适合开发者使用的 AI 编程助手，可以帮助你：

- 写代码
- 读代码
- 改代码
- 查 bug
- 写文档

对于新手来说，建议先从：

1. 安装
2. 配置
3. 启动
4. 提问
5. 修改与测试

这几个步骤开始练习。

---

如果你愿意，我还可以继续帮你补充：

1. **Claude Code 常用命令速查表**
2. **带截图占位符的图文教程模板**
3. **适合 GitHub README 的精简版教程**

如果你要，我可以直接接着给你做 **常用命令速查表**。