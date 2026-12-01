# 象形文字拟人图 · AI Skill

> 输入「喜笑颜开的笑」，AI 直接画出一个挑眉坏笑的「笑」字。

一个把汉字变成「戏精」的 AI 技能：黑色马克笔手写汉字，字形的笔画本身就是人物的身体和表情。米色纸面、极简线条，像随手在纸上画的小漫画。

有生图模型时直接出图；没有生图环境时，输出可直接复制使用的完整提示词。

## 效果预览

| 抬头挺胸的「是」 | 吹胡子瞪眼的「骂」 | 满脸问号的「啥」 |
|:---:|:---:|:---:|
| ![抬头挺胸的是](examples/01_抬头挺胸_是.png) | ![吹胡子瞪眼的骂](examples/03_吹胡子瞪眼_骂.png) | ![满脸问号的啥](examples/06_满脸问号_啥.png) |

更多效果：勾脚叉腰的「爽」、邪魅一笑的「笑」、捂着脸哭的「悲」、喜笑颜开的「笑」。

## 能力

- **短语出图**：输入「姿态/情绪 + 的 + 汉字」，如 `吹胡子瞪眼的骂`，直接生成图片。
- **智能补姿态**：只给汉字时，按字义推荐一个常用姿态（是→昂首挺胸、笑→喜笑颜开……）。
- **批量统一风格**：一次生成多个字时，固定使用同一风格锚点与参数，整套图风格一致。
- **无模型也能用**：检测到环境没有生图模型时，输出中文完整提示词 + 英文简版 + 推荐参数。
- **踩坑经验内置**：提示词模板、8 条已验证姿态库、故障排查表都封装在技能里。

## 安装

这是一个 WorkBuddy Skill，安装方式任选其一：

**方式一：下载 ZIP**
1. 下载本仓库的 ZIP 包并解压。
2. 把 `hieroglyph-character-image` 文件夹放到：
   - 用户级：`~/.workbuddy/skills/`
   - 项目级：`<项目>/.workbuddy/skills/`
3. 重启 WorkBuddy 或在技能列表中刷新。

**方式二：Git Clone**
```bash
# 用户级
git clone https://github.com/haiying-ai/hieroglyph-character-image.git ~/.workbuddy/skills/hieroglyph-character-image

# 项目级
git clone https://github.com/haiying-ai/hieroglyph-character-image.git .workbuddy/skills/hieroglyph-character-image
```

## 使用方法

安装后，直接用自然语言描述你想要的汉字姿态：

```
喜笑颜开的笑
抬头挺胸的是
帮我生成：勾脚叉腰的爽、捂着脸哭的悲、满脸问号的啥
```

技能会自动判断环境：有生图模型就出图，没有就输出提示词。

> 提示：生图会额外消耗积分（约 5–10 积分/张），使用前请注意。

## 项目结构

```
hieroglyph-character-image/
├── SKILL.md                      # 技能主文件：触发条件、输入解析、出图/提示词两条流程
├── references/
│   └── prompt-guide.md           # 提示词模板、姿态细节库、英文简版、参数与排错
├── assets/
│   ├── style-anchor-sha.png      # 风格锚点图（面部表情）
│   ├── style-anchor-shi.png      # 风格锚点图（全身姿态）
│   └── style-anchor-xiao.png     # 风格锚点图（笑脸）
└── examples/                     # 效果示例图
```

## 核心经验

这套玩法最容易踩的坑，也是本技能最核心的价值：

1. **必须提供参考图**：纯文字描述会生成 3D 黏土风或普通书法，无法还原随手简笔画风格。
2. **`input_fidelity` 设为 `low`**：只迁移风格；设为 `high` 会照抄参考图内容。
3. **强调「字形仍清晰可辨」**：否则模型只画人不画字，或只写字没有人。
4. **规避「3D / 黏土 / Q版 / 卡通」等词**：会彻底带偏风格。

完整模板与排错表见 [`references/prompt-guide.md`](references/prompt-guide.md)。

## License

MIT © 2026 haiying-ai
