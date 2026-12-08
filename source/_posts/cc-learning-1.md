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



## a. Talk to your codebase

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



## b. Steer with modes

**Claude Code 的四个工作模式（`Shift + Tab` 可以循环切换工作模式）**：

- **Normal 模式**：默认模式。Claude 每要做一步操作，都会先征求 `user` 的同意。
- **accept edits**：自动接受编辑。信任 Claude 进行改代码，但对它**执行命令**这种动作还是 `user` 把关。例如，`npm install` 或者 `rm`  还是会由 `user` 确认。
- **Plan 模式**：计划模式。先规划，给出思路，`user` 来决定正确与否，`user` 给出反馈才会继续执行。
- **auto 模式**：自动模式。比 **accept edits** 更加激进，全权放任 **Claude**。



## c. Undo anything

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



## d. Run in the background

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



### e. Teach Claude your rules

**CLAUDE.md** 可以解决 **Claude** 遗忘项目信息的问题。



#### （1）CLAUDE.md 是什么？怎么来工作的？

**CLAUDE.md** 是放在项目根目录的文件，**Claude Code** 在每次启动时都会自动读取这个文件的内容，**Claude Code** 以 **CLAUDE.md** 中的内容当作理解项目的背景资料。

如此一来，那在使用 **Claude Code** 时便不会出现遗忘项目信息的问题。



#### （2）怎么创建 CLAUDE.md 以及文件书写原则

- `/init` 创建

> 最简单的方式便是在项目根目录下通过 `/init` 来创建，这时 Claude 便会自动扫描项目结构，自动生成一份 `CLAUDE.md` ，其中内容就是项目信息，包括项目的基本信息、技术栈、目录结构等。
>
> 当然，这个通过 `/init` 来创建的 `CLAUDE.md` 用户也可以进行修改。



- 书写原则

> `CLAUDE.md` 应该避免其内容过多、过详细，因为文件内容越多会分散 Claude 的注意力，反而效果会减弱。
>
> 原则即为 **“越精准越好，不是越长越好”**
>
> 应该写的：项目简介、技术栈、代码规范、目录结构
>
> 不应该写的：详细的 API 文档、每次都变得临时需求、过于泛泛得描述

 

#### （3）/memory 管理记忆

`/memory` 命令是在项目级 `CLAUDE.md` 之外的，可以用来管理个人记忆，这些记忆是跨项目的。

![img](./../images/1776239314311-699585f7-17ab-4955-9814-0cb93f2a8e5a.png)

它会打开一个编辑界面，能够查看和修改所有的记忆文件，还可以打开或关闭 `auto memory` 功能。



#### （4）CLAUDE.md 的层级

- **项目级**：放在项目根目录的 `CLAUDE.md` （或者 `.claude/CLAUDE.md`），只在当前项目里生效。适合写项目相关信息，文件可提交到 Git，团队成员共享
- **用户级**：放在 home 目录下的 `~/.claude/CLAUDE.md`，在所有项目都生效。适合个人的通用偏好。
- **个人项目级**：`CLAUDE.local.md`，也放在项目根目录，但通常加到 `.gitignore` 里不提交。适合个人的临时调试偏好、sandbox 地址这种 **自己用** 的内容，不会干扰到团队中的其他队友。



### f. Extend with tools

关于 **MCP** 的介绍具体来看这篇 ``（不过暂时还没写完......还在学习中.......）





### g. Automate your workflow

- **Skills**

  - **Claude** 的技能包，安装上后 **Claude** 会在某个特定领域表现更好

  - 以 **frontend-design** 为例

    > ```cmd
    > -- 安装 fronted-design
    > /plugin install frontend-design@claude-plugins-official
    > ```
    >
    > ```cmd
    > -- 让新 skill 立刻在当前会话生效，无需重新 Claude Code
    > /reload-plugins
    > ```
    >
    > ```cmd
    > -- Claude 自动识别是否为前端任务，若为则加载 frontend-design
    > 帮我设计一个 xxx 产品的web页面，三档套餐。
    > 
    > -- 显式触发
    > /frontend-design 帮我重新设计这个页面的样式
    > ```
    >
    > ```cmd
    > -- 如果用不到了，卸载 fronted-design
    > /plugin uninstall frontend-design@claude-plugins-official
    > ```

- **Hooks**

  - **Claude Code** 的自动化钩子机制

  - **Hooks** 的两种类型

    - **PreToolUse**：在工具执行之前触发。适合做输入校验、拦截不安全的操作。
    - **PostToolUse**：在工具执行之后触发。适合做自动格式化、自动测试等后续处理。

  - **Hooks** 的配置是写在项目的 `.claude/settings.json` 或全局的 `~/.claude/settings.json` 里。

  - **Claude Code** 的 **hook** 脚本通过标准输入（**stdin**）接受一段 **JSON**，拿到文件路径的，其 **JSON** 中包含了此次操作的所有信息。

  - **example**：我们希望 **Claude** 在每次修改文件后，都可以自动运行格式化工具（**Prettier**）。那么就可以设置一个 **PostToolUse** **Hook**，挂在 **Edit** 工具上。如此，**Claude** 在使用 **Edit** 工具改完文件后，便会自动执行 **Prettier** 来格式化代码。

    - 一个自动化格式的 Hook 的写法

      - ```json
        {
          "hooks": {
            "PostToolUse": [
              {
                "matcher": "Edit|Write",
                "hooks": [
                  {
                    "type": "command",
                    "command": "jq -r '.tool_input.file_path' | xargs -I {} npx prettier --write {}"
                  }
                ]
              }
            ]
          }
        }
        ```

      - > `jq` 负责从 stdin 的 JSON 中把 `tool_input.file_path` 读出，然后 `xargs` 再把它交给 Prettier 去格式化。



### h. Multiply yourself

这个是教给我们怎么去使用 **Claude Code** 的 **Subagents（子代理）**。我们可以将子代理理解为 Claude 的分身。

#### （1）为什么会存在子代理？

- **独立视角**：以 **Claude** 审查代码为例，如果一份代码是 **Claude** 写的，然后在同一个会话中让它自己审查，那么 **Claude** 可能会手下留情。但是如果是一个子代理，那么这个子代理是一个拥有自己的上下文窗口的全新实例，它不知道这段代码是谁写的，智慧客观地指出问题。

- **保护主会话的上下文**：子代理的出现是为了来节省主对话的上下文窗口，如果任何工作都在主对话中去做，那么上下文窗口很快就会被占用满。所以一些只需要最终结果的工作就可以交给子代理来做，子代理完成工作后将结果返回给主对话，这样便大量节省了主对话的上下文窗口。

#### （2）Subagents 使用方法

- 创建子代理

  - 使用 `/agents` 命令根据提示来创建子代理

- 使用子代理

  - ```cmd
    用 xxxxxx(Subagent的名字) agents 帮我审核这个项目代码
    ```

#### (3) 子代理适合的场景

- 代码审查
- 写测试
- 查文档
- 多文件批量修改



### i. Code from anywhere

`/remote-control` 和 `/teleport` 两个跨射别协作的命令。

#### （1）/remote-control：本地会话暴露给网页

```cmd
/remote-control
```

`/remote-control` 命令会让你当前的终端会话进入可远程控制的状态，可以在 [claude.ai]() 网页上连接到这个会话，从浏览器里给 **Claude** 发指令继续指挥其干活。

#### （2）/teleport：把网页上的会话传送到终端

`/teleport` 与 `/remote-control` 相反。

如果是在 [claude.ai]() 网页上开的会话，那么现在想要在本地终端继续这个会话，就可以在本地终端输入

```cmd
/teleport
```

然后在界面中选择你要继续的会话即可。



### j. Dial the model：切换模型和思考深度

- `/model` 切换模型
- `/effort` 调节思考深度
- `ultrathink` 临时将思考拉到最高档



### k. 一些高频命令

- `/context` 显示上下文窗口使用情况
- `/compact` 压缩对话，保留关键信息
- `/clear` 彻底清空会话
- `claude --resume` 恢复上次的对话，关掉了终端，想继续之前的会话





