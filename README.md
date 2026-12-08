# 专业内容短视频脚本框架

一个**与行业无关、与品牌无关**的短视频创作技能包。适用于面向专业受众（B 端决策者、行业从业者）的口播内容。

适用于 WorkBuddy、Claude Code 等支持 Agent Skills 的工具。

---

## 它解决什么问题

专业内容做成短视频，常见四个毛病：

1. **前 3 秒留不住人**——开口就是"大家好""今天分享"
2. **AI 味太重**——满口"赋能、闭环、抓手、打通、沉淀"
3. **信息过载**——一条视频塞七个观点，中段掉人
4. **只有判断没有证据**——全篇说"效果好"，没有一个具体数字

这个框架用八段式结构 + 口语化标准 + 审核清单，把这四个问题按流程卡住。

---

## 核心：八段式逻辑链

```
钩子 → 答案 → 三个反问 → 背书/调研 → 案例 → 三个点 → 结尾 → CTA
```

| 段 | 时长 | 作用 |
|---|---|---|
| 钩子 | 0–6s | 只放冲突或结果，前 3 秒留人 |
| 答案 | 6–12s | 钩子埋的疑问马上答 |
| 三个反问 | 12–25s | 把痛点排成三问，对应后面三个点 |
| 背书 | 25–33s | 权威或数据给痛点加压 |
| 案例 | 33–50s | 结果前置，标清时间/口径/来源 |
| 三个点 | 50–105s | 每点写清过去→现在→交给谁→解决第几个反问 |
| 结尾 | 105–120s | 划边界 + 回收开头 + 金句 |
| CTA | 最后 6s | 只放一个 |

---

## 目录结构

```
professional-video-content-sop/
├── SKILL.md                          # 主文件（框架与规则）
├── README.md
├── .gitignore
└── references/
    ├── structure-and-hooks.md        # 八段式详解、钩子三型、标题公式
    ├── plain-language-guide.md       # 去 AI 味口语化对照
    ├── review-checklist.md           # 审核清单与三审制
    ├── template.md                   # 空白填空模板
    └── medical-compliance.md         # 医疗合规扩展模块
```

---

## 安装

### WorkBuddy
```bash
cp -r professional-video-content-sop ~/.workbuddy/skills/
```

### Claude Code
```bash
cp -r professional-video-content-sop .claude/skills/
```

装好后直接说"帮我写一条专业内容的口播脚本"或"审一下这篇稿子"，技能会自动触发。

---

## 使用示例

- 帮我写一条口播脚本，选题是"上了新系统效率反而更低"
- 这个选题给我 5 版标题
- 这段话太书面了，帮我改成真人说话的样子
- 这篇稿子帮我审一下，看看有没有 AI 味

---

## 适用与不适用

**适用**：行业洞察、方法论讲解、产品能力解读、问题诊断——面向 B 端或专业人士。

**不适用**：娱乐、剧情、纯带货、C 端情绪内容。

**行业合规**：医疗、健康、医药、医疗器械内容已内置专项合规模块（`references/medical-compliance.md`），含九条红线与身份判断。金融、教育等其他行业需另行补充专项条款。

---

## 定制建议

框架本身可直接用。需要定制时，改这三处：
- `references/structure-and-hooks.md` 的示例换成你的行业
- `references/plain-language-guide.md` 的替换表补充你的行业黑话
- `references/review-checklist.md` 补上行业特殊合规条款

做医疗类内容时，直接读 `references/medical-compliance.md`，不用自己写合规条款。

---

## License

未附带开源协议。如需开源，请自行添加 `LICENSE`（如 MIT、Apache-2.0）。
