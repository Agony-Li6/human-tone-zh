# human-tone-zh

把中文写成人话：去掉"找补"，去掉 AI 腔，写完之后还能自己判断像不像人写的。

作者：human-writing-Chinese
许可：MIT

## 仓库简介（GitHub 的 About 直接抄这段）

> 中文写作 skill：按母语者的习惯写报告和文章，去掉"找补"与 AI 腔，附 AI 文本判断清单、15 组对照案例和一篇完整范文。

英文一句：A Chinese writing skill that removes AI-flavored prose, hedge-heavy sentences and definitional filler, with a checklist for spotting AI-written text.

推荐 Topics：`writing` `chinese` `skill` `ai-writing` `prompt` `report`

## 装在哪

放进 agent 的 skills 目录，保留 `SKILL.md` 和 `references/`：

- Claude Code：`~/.claude/skills/human-tone-zh/`
- DeepSeek Harness：`~/.dsh/skills/human-tone-zh/`

装完确认一下：

```text
~/.claude/skills/human-tone-zh/SKILL.md
~/.claude/skills/human-tone-zh/references/writing-rules.md
~/.claude/skills/human-tone-zh/references/before-after.md
~/.claude/skills/human-tone-zh/references/sample.md
~/.claude/skills/human-tone-zh/references/ai-detection.md
```

## 怎么用

- 写作：把体裁、字数、格式要求和素材一起给它，缺的素材它会先问。
- 改稿：把原稿发过去，说一句"按 human-tone-zh 改"。
- 审稿：把待判断的文本发过去，问"是不是 AI 写的"。

## 改一段给你看

改前：

> 这两件事是我最想弄清楚的。分数撑起来的自信不稳，这一点我用了两年才看清楚。

改后：

> 我想弄清楚高三、高考那些经历给我留下了什么，如今又是怎样看待自己的。现在，我确实弄清楚了。

两处毛病：先把内容归纳成"两件事"再判断，像提纲；结尾留一句金句。改后先说想弄清什么，末尾落一个结果。

## 里面有什么

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 什么时候用、三条底线、开头到结尾的写法、自检、判断方法、流程 |
| `references/writing-rules.md` | 全部写作要求、十七轮教学细则、范文里学到的语气 |
| `references/before-after.md` | 十五组"原句 / 改后 / 为什么" |
| `references/sample.md` | 一篇完整范文，含闲笔与不体面的细节 |
| `references/ai-detection.md` | 判断清单、四个判例、两次判错的教训 |

## 目录

```text
human-tone-zh/
├── SKILL.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── .gitattributes
└── references/
    ├── writing-rules.md
    ├── before-after.md
    ├── sample.md
    └── ai-detection.md
```

## 来源

这套规则是和一个使用者一对一改稿改出来的。十七轮要求，十几次逐句对照，外加四次 AI 文判断，其中两次判错，错误也写进了文档。

## 贡献

欢迎提 issue 补案例。新增案例请按"原句 / 改后 / 为什么"三行写，不要只贴改后。

## 许可

MIT，见 `LICENSE`。
