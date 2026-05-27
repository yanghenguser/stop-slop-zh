# Stop Slop 中文版 🚫🤖

> 去除AI中文写作的模板化表达。让AI写的文字不再"一股AI味"。

基于 [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) 项目适配的中文版。

## 这是什么

AI中文写作有固定的模板化表达：爱用"值得注意的是"开头、必写"首先其次最后"、每段结尾来一句金色总结、张口就是"在当今XX的背景下"...

这个项目把AI中文写作的"通病"汇总成规则，让AI（Claude/ChatGPT/文心一言等）知道自己**不能说哪些话**。

## 项目结构

```
stop-slop-zh/
├── SKILL.zh.md                    # 核心指令（导入AI的知识库）
├── references/
│   ├── phrases.zh.md              # 禁止短语清单（15类，200+条）
│   ├── structures.zh.md           # 禁止结构模式（12类）
│   └── examples.zh.md             # Before/After示例（8组）
└── README.md
```

## 快速使用

**Claude Code / 任何支持skill的AI工具：**
把整个仓库clone下来，将 SKILL.zh.md 导入项目的 skills 目录。

**ChatGPT / 文心一言 / 通义千问：**
把 SKILL.zh.md 的内容粘贴到系统提示词或对话里，告诉它"按这个规则写"。

**自己写文章时参考：**
打开 references/phrases.zh.md，写完逐条对照检查。

## 示例效果

Before：
> 在当今数字化浪潮席卷全球的大背景下，企业正面临着前所未有的转型压力。值得注意的是，数字化转型不仅仅是技术的升级，更是一场深刻的思维变革。

After：
> 企业数字化转型有两个坎：技术能买，思维改不了。

## 评分体系

| 维度 | 满分10分 |
|------|---------|
| 直接性（上来就讲还是先铺垫？） | /10 |
| 节奏感（长短句交替还是每句一样长？） | /10 |
| 信任读者（有没有喂饭式解释？） | /10 |
| 真实感（像人写的还是AI写的？） | /10 |
| 密度（有没有可删的词？） | /10 |

**满分50分，低于35分必须重写。**

## 致谢

基于 [Hardik Pandya](https://hvpandya.com) 的 [stop-slop](https://github.com/hardikpandya/stop-slop) 项目（MIT License）。英文原版教AI去除"AI味"，中文版适配了中文特有的模板化表达。

## License

MIT
