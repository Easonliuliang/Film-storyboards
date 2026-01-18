# LLskill-storyboard

用 AI 生成专业电影分镜。输入剧本或场景描述，输出完整的分镜序列。

> Claude Code Skill，配合 Gemini 图像生成使用。

## 效果展示

**《教父》开场 - Noir 风格**

![Godfather Storyboard](./examples/godfather-sample.png)

**《低俗小说》- Sketch 风格**

![Pulp Fiction Storyboard](./examples/pulp-fiction-sample.png)

## 特性

- **10 种视觉风格**：noir / blockbuster / indie / anime / wuxia / horror / romance / scifi / documentary / sketch
- **色彩锁定系统**：每种风格 2-3 个变体，固定调色板保证全片一致性
- **专业镜头语言**：景别、角度、运动、180度规则、视线匹配
- **完整工作流**：剧本分析 → 角色定义 → 情绪节奏板 → 镜头分解 → Prompt 生成 → 图像生成

## 快速开始

```bash
# 基础用法
/storyboard your-script.md

# 指定风格
/storyboard your-script.md --style noir
/storyboard your-script.md --style sketch

# 指定画幅
/storyboard your-script.md --ratio 2.39:1

# 只生成大纲，不生成图片
/storyboard your-script.md --outline-only
```

## 风格一览

| 风格 | 描述 | 变体 |
|------|------|------|
| `noir` | 黑色电影，高对比阴影 | warm-noir / cold-noir / blood-noir |
| `blockbuster` | 好莱坞大片 | teal-orange / epic-gold / neon-action |
| `indie` | 独立电影，自然光 | natural-light / golden-hour / overcast |
| `anime` | 日式动画 | shonen / shoujo / seinen |
| `wuxia` | 武侠水墨 | ink-wash / golden-age / moonlight |
| `horror` | 恐怖片 | supernatural / psychological / gothic |
| `romance` | 爱情片 | classic / melancholic / passionate |
| `scifi` | 科幻 | cyberpunk / sterile / space-opera |
| `documentary` | 纪录片 | verite / social-realism / nature |
| `sketch` | 铅笔素描 | classic-pencil / warm-sketch / blue-pencil |

## 色彩锁定

每种风格变体有 5 个固定颜色，全片必须严格遵守：

```
Style: noir
Variant: WARM NOIR
- Primary:    #000000 (Pure Black)
- Secondary:  #F5F0E6 (Off-White)
- Accent:     #D4A44C (Warm Amber)
- Shadows:    #1A1510 (Deep Brown-Black)
- Highlights: #FFE4B5 (Golden Cream)
```

这保证了所有镜头的视觉一致性。

## 输出结构

```
project/
├── characters/
│   └── characters.md    # 角色定义
├── beat-board.md        # 情绪节奏板
├── outline.md           # 分镜大纲
├── prompts/
│   ├── shot-1-1.md
│   ├── shot-1-2.md
│   └── ...
└── images/
    ├── shot-1-1.png
    ├── shot-1-2.png
    └── ...
```

## 镜头语言

### 景别 (Framing)
| 缩写 | 中文 | 用途 |
|------|------|------|
| EWS | 大全景 | 环境建立 |
| WS | 全景 | 人物与环境 |
| MS | 中景 | 对话、动作 |
| CU | 特写 | 情绪、重要细节 |
| ECU | 极端特写 | 强调、张力 |

### 角度 (Angle)
- 平视 (Eye-level) - 中性
- 仰拍 (Low angle) - 权力、威胁
- 俯拍 (High angle) - 脆弱、渺小
- 荷兰角 (Dutch) - 紧张、不安

### 运动符号
- ◎ 静止
- → ← ↑ ↓ 摇镜
- ⟳ 跟拍
- ↗ ↘ 升降

## 依赖

- [Claude Code](https://claude.ai/code) - 运行 Skill
- [baoyu-gemini-web](https://github.com/baoyu/gemini-web) - 图像生成（或其他图像生成工具）

## 使用技巧

1. **先看电影** - 理解原片的镜头语言再做分镜
2. **少即是多** - 一个场景 5-10 个镜头足够
3. **情绪优先** - 先画 Beat Board，再分镜头
4. **保持一致** - 同一场景用同一个 sessionId 生成图像

## License

MIT

---

*用 Claude Code 和一点电影审美做的。*
