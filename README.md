# AI 工作空间模板

这是一个给 AI 助手用的「工作记忆」文件夹。

用聊天框的时候，每次新对话 AI 都不记得你是谁、你在做什么项目、上周决定了什么。
这个文件夹解决的就是这个问题：把背景、进展、决定、术语都写成文件放在这里，
AI 每次开工前先读一遍，就能接着上次的地方继续干活。

你不需要会编程。里面全部是普通的文字文件（Markdown），用任何编辑器都能打开，
大部分内容也不用你自己写，AI 会在工作过程中帮你填和更新。

## 文件夹里有什么

```text
├── README.md        你正在读的这份说明（给人看）
├── AGENTS.md        给 AI 的工作规则：先读什么、怎么记录、什么事必须先问你
├── CLAUDE.md        让 Claude 自动读取 AGENTS.md（不用管它）
│
├── knowledge/       知识库：AI 对你和你工作的全部了解
│   ├── ABOUT_ME.md      你的角色、职责、沟通和写作偏好
│   ├── PROGRESS.md      所有在跟进的事情，一页看完
│   ├── DECISIONS.md     做过的决定，以及为什么
│   ├── GLOSSARY.md      术语、缩写、内部叫法
│   ├── PEOPLE.md        同事、团队、外部联系人
│   ├── SOURCES.md       资料在哪：哪个 Drive 文件夹、哪张表、哪个群
│   └── workstreams/     每条工作线一个文件夹，记录它的详细进展
│
├── workflows/       工作流：把重复的工作写成固定步骤，一句话就能触发
│   ├── first-session.md     第一次设置（AI 采访你，把知识库填起来）
│   ├── email-digest.md      邮件整理和回复草稿
│   ├── meeting-notes.md     会议纪要 → 结论、决定、行动项
│   ├── weekly-sync.md       每周跨团队同步
│   └── closeout.md          每次任务结束后更新知识库
│
├── inbox/           把要处理的文件丢进来（PDF、Excel、会议记录……）
├── reports/         AI 产出的结果放在这里，按日期命名
└── local/           私人或敏感的东西，只留在你电脑上
```

`inbox/` 和 `local/` 里的内容不会被上传到 GitHub，只存在你自己的电脑上。

## 怎么开始

1. **拿到这个文件夹。** 在 GitHub 页面点绿色的 **Use this template** 建一份你自己的，
   然后用 [GitHub Desktop](https://desktop.github.com) 下载到电脑上。
   如果暂时不想碰 GitHub，点 **Code → Download ZIP** 解压也可以，只是没有云端备份和修改历史。
2. **用 AI 助手打开它。** 在 Claude 桌面版（Code 标签页）或 Codex 里，选择这个文件夹作为项目。
3. **说一句：「开始第一次设置」。** AI 会一步一步问你问题，把 `knowledge/` 填起来。大概 20 分钟。

## 日常怎么用

设置完之后，直接用平常说话的方式下指令，例如：

- 「帮我过一遍今天的邮件」
- 「`inbox` 里有今天的会议记录，帮我整理」
- 「出一份本周的同步」
- 「X 项目现在到哪一步了？」
- 「记一下：我们决定下个月再上线」

如果某件事你发现自己重复做了三次，就跟 AI 说
「把刚才的做法存成一个 workflow」，它会在 `workflows/` 里新增一份，以后一句话就能调用。

## 学习路径

| 阶段 | 做什么 | 对应的能力 |
| --- | --- | --- |
| 1 | 把知识库填起来，每天在这个文件夹里跟 AI 工作 | AI Knowledge Management |
| 2 | 把 2–3 个重复场景固化成 workflow | Workflow Automation |
| 3 | 连接 Gmail、Calendar、Drive、Sheets，让 workflow 自己取数据 | 工具连接 |
| 4 | 用 AI 分析数据、做 dashboard、做一个内部小工具 | AI Data Analysis & Coding |
| 5 | 让 workflow 定时自动运行，多步骤任务交给 AI 自己完成 | AI Agents |

顺序是有意这样排的：知识库和 workflow 先做好，后面的自动化和 agent 才有东西可用。

## 两个提醒

- **AI 只起草，不替你发。** 邮件、日历邀请、对共享文件的修改，都要你确认后才会执行。
- **敏感信息不要进仓库。** 密码、证件、合同金额这类内容放 `local/`，或者干脆不放。
