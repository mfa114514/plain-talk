# Plain Talk

一个面向 **Antigravity** 的轻量级全局沟通规范插件。

它用来解决和 AI 长期协作时最常见的几个表达毛病：**无意义夸赞和拔高、被刚出现的新信息牵着走、抽象大词堆砌、对非技术背景用户滥用工程行话、固定套模板，以及一句话塞太满读着累**。

## 核心思路

- **常驻极瘦 + 按需展开**：`rules/AGENTS.md` 严格控制在 30 行以内，用 4 步标准流程 + 6 条具体底线兜住每轮对话；详细的表达流程和正反例放进 Skill，命中文字交付时自动查阅，既不容易被模型忽略，也不会拖慢日常对话。
- **合适的才是对的**：所有规则都是纠偏用的默认倾向，不是死禁令。不写死板映射表，按具体场合、文体和当前对话的新要求灵活调整。
- **编号对齐 + 正反例校准**：规则、写作流程、自检清单和 17 组正反例全部按 `[1]`–`[6]` 对齐，并附上每条的“核心用意”，减少 AI 理解跑偏或机械执行。

## 目录结构

```text
plain-talk/
├── plugin.json                                           # 插件清单
├── rules/
│   └── AGENTS.md                                         # 常驻 4 步流程与 [1]–[6] 底线
├── skills/
│   ├── plain-talk-expression/
│   │   ├── SKILL.md                                      # 表达与内容交付标准流程
│   │   └── references/
│   │       └── style-examples.md                         # [1]–[7] 经典正反例参考库
│   └── plain-talk-maintain/
│       └── SKILL.md                                      # 插件自维护与防膨胀规矩
├── README.md
└── LICENSE
```

## 安装方式

将本仓库文件夹复制到 Antigravity 的全局插件目录下即可（重启或下一轮对话自动生效）：

- **Windows**：`%USERPROFILE%\.gemini\config\plugins\plain-talk`
- **macOS / Linux**：`~/.gemini/config/plugins/plain-talk`

安装后可以在 Antigravity 的插件管理页随时开启或关闭。

## 如何按自己的习惯调整

装好之后，平时对话里如果你觉得某类说法别扭，直接告诉 AI“帮我调整一下 Plain Talk 里的规则”即可。插件自带 `plain-talk-maintain` 维护手册，会先给你看修改草案，再更新对应文件，并控制常驻规则不超过 40 行。

## License

MIT
