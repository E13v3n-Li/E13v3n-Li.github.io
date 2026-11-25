---
title: cc-learning-day1
date: 2026-11-17 19:29:18
tags:
  - AI Agent
  - Claude Code
categories:
  - AI Agent
  - Claude Code	
---

# /powerup

> /powerup 是 cc 内置的官方交互式教程命令，包括以下
>
> ![image-20261117194016015](./../images/image-20261117194016015.png)



## a. Talk to your codebase: 与代码库对话

假如此时电脑上存在一个项目目录 `/src`。如果此时让 **cc** 直接去读项目，读的就是整个项目目录的代码，这时候就很容易把上下文窗口给吃满。

如果我们只是要修改一部分特定代码，那就没有必要让 **cc** 把整个项目都去读一遍。

假如，我们 `/src` 下存在一个 `index.html` 是我们的前端页面。我们此时对前端页面不是很满意，那么我们可以去利用 `@` 来引用这个文件，让 **cc** 只去读 `/src/index.html`，这样便能节省很多上下文窗口。

以 `/src/index.html` 为例，使用方法为 `@/src/index.html`。

`@` 的用法不只是局限于单个文件：

- `@/src`: 引用整个目录
- `@/src/index.html @/src/admin.html`: 引用多个文件



### permissions 规则屏蔽敏感文件

当我们项目目录中存在一些敏感文件时，比如说 `.env` 文件存储了 `api_key`。这时就可以在 `.claude/settings.json` 里用 `permissions.deny` 规则把这些路径拦住：

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```



## b. Steer with modes: 用模式驾驭 Claude

**Claude Code 的四个工作模式（`Shift + Tab` 可以循环切换工作模式）**：

- **Normal 模式**：默认模式。Claude 每要做一步操作，都会先征求 `user` 的同意。
- **accept edits**：自动接受编辑。信任 Claude 进行改代码，但对它**执行命令**这种动作还是 `user` 把关。例如，`npm install` 或者 `rm`  还是会由 `user` 确认。
- **Plan 模式**：计划模式。先规划，给出思路，`user` 来决定正确与否，`user` 给出反馈才会继续执行。
- **auto 模式**：自动模式。比 **accept edits** 更加激进，全权放任 **Claude**。



## c. Undo anything: 撤销 Claude 的修改

当我们使用 **Claude** 进行编程时，万一 **AI** 误解了我们的意思，编程不符合我们的预期方向，那我们就可能会想去回滚。**Claude Code** 便考虑到了这种情况，能让我们在不符合预期时，可以去回滚上一版本。

- **存在两种撤销方式**：
  - 连按两次 `Esc`
  - 会打开一个回滚菜单。会显示一个修改的时间线，可以通过方向键选择要回滚的版本。
  - 输入 `/rewind` 命令

- **回滚的范围**：

上面所介绍 **Claude Code** 的两种撤销方式，回滚的不只是文件内容，对话上下文也会一起回滚。

- **Git**:

**Claude Code** 自带的回滚存在一个局限：智能回滚 **Claude** 直接创建或编辑的文件。如果 **Claude** 执行了 `npm install` 之类的命令，生成了 `node_modules`、`package-lock.json`等文件，**Claude** 的回滚是管不了的。

所以，要做大改动时，最靠谱还是用 Git 存档一份：

```bash
git add .
git commit -m "改动前的存档"
```

靠 Git 来管理仓库，回滚到安全状态：

```bash
git checkout .
```



## d. Run in the background: 让 Claude 在后台干活

当我们在使用 **Claude** 执行构建命令 `npm run build` 时，正常模式下，在这期间，我们只能等待。

针对这个问题，**Claude Code** 存在后台运行的方式。让 `npm run build` 在后台跑，我们则可以继续跟 **Claude** 交互。

- **怎么在后台运行？**

  - 直接告诉 **Claude** 要在后台跑

    ```bash
    请帮我在后台运行 npm run build，跑完了告诉我
    ```

- **查看后台任务**

  ```bash
  /tasks
  ```

  使用 `/tasks` 命令查看当前有哪些后台任务在跑

- **适合的场景**

  耗时长但不需要盯着的任务

  - 项目构建 (npm run build)
  - 测试用例 (npm run test)
  - 安装依赖 (npm install)
  - 数据库迁移



### e. Teach Claude your rules: 让 Claude 记住你的规则

