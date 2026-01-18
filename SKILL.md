---
name: LLskill-storyboard
description: Film storyboard generator. Transform scripts, scenes, or story outlines into professional storyboard sequences. Supports multiple visual styles and camera techniques. Use when user asks to create "分镜", "storyboard", "镜头设计", or "shot breakdown".
---

# Film Storyboard Generator

Transform scripts and story ideas into professional storyboard sequences with consistent visual style and cinematic language.

## Usage

```bash
# From script file
/LLskill-storyboard path/to/script.md

# With style specification
/LLskill-storyboard path/to/script.md --style noir
/LLskill-storyboard path/to/script.md --style anime
/LLskill-storyboard path/to/script.md --style blockbuster

# With aspect ratio
/LLskill-storyboard path/to/script.md --ratio 2.39:1
/LLskill-storyboard path/to/script.md --ratio 16:9

# Direct content input
/LLskill-storyboard
[paste script/scene description]

# Outline only (no image generation)
/LLskill-storyboard path/to/script.md --outline-only
```

## Options

| Option | Description |
|--------|-------------|
| `--style <name>` | Visual style preset (see Style Gallery) |
| `--ratio <ratio>` | Aspect ratio: 2.39:1 (cinema), 16:9 (standard), 4:3 (classic), 1:1 (square) |
| `--shots <number>` | Target shot count per scene (default: auto) |
| `--outline-only` | Generate shot breakdown only, skip image generation |

## Two Dimensions

| Dimension | Controls | Options |
|-----------|----------|---------|
| **Style** | Visual aesthetics: color, lighting, mood | noir, blockbuster, indie, anime, documentary, horror, romance, scifi, wuxia |
| **Shot Type** | Camera language: framing, angle, movement | establishing, wide, medium, close-up, extreme-close-up, over-shoulder, pov, tracking, crane |

Style × Shot Type can be freely combined for each frame.

## Style Gallery

| Style | Description | Variants |
|-------|-------------|----------|
| `noir` | High contrast, dramatic shadows | warm-noir / cold-noir / blood-noir |
| `blockbuster` | Epic scale, rich colors | teal-orange / epic-gold / neon-action |
| `indie` | Naturalistic, subtle, intimate | natural-light / golden-hour / overcast |
| `anime` | Stylized, vibrant, expressive | shonen / shoujo / seinen |
| `documentary` | Authentic, raw, observational | verite / social-realism / nature |
| `horror` | Dark, unsettling, atmospheric | supernatural / psychological / gothic |
| `romance` | Soft, warm, dreamy | classic / melancholic / passionate |
| `scifi` | Futuristic, sleek, tech-driven | cyberpunk / sterile / space-opera |
| `wuxia` | Elegant, flowing, traditional | ink-wash / golden-age / moonlight |
| `sketch` | Pencil drawings, hand-drawn feel | classic-pencil / warm-sketch / blue-pencil |

⚠️ **COLOR LOCK SYSTEM**: Each style has 2-3 variants with FIXED color palettes. Once a variant is chosen at project start, ALL shots must use the EXACT hex codes from that variant. See `references/styles/<style>.md` for detailed color specifications.

## Shot Type Reference

### Framing (景别)

| Shot | Chinese | Description | Emotional Effect |
|------|---------|-------------|------------------|
| `establishing` | 大全景 | Shows entire location | Context, scale |
| `wide` | 全景 | Full figure with environment | Relationship to space |
| `medium` | 中景 | Waist up | Conversation, action |
| `close-up` | 近景 | Face/object detail | Emotion, importance |
| `extreme-close-up` | 特写 | Eyes, hands, details | Intensity, intimacy |

### Angle (角度)

| Angle | Chinese | Description | Emotional Effect |
|-------|---------|-------------|------------------|
| `eye-level` | 平视 | Neutral perspective | Normal, relatable |
| `low-angle` | 仰拍 | Looking up at subject | Power, dominance |
| `high-angle` | 俯拍 | Looking down at subject | Vulnerability, overview |
| `dutch` | 斜角 | Tilted frame | Tension, disorientation |
| `birds-eye` | 鸟瞰 | Directly overhead | Detachment, fate |

### Movement (运动)

| Movement | Chinese | Description |
|----------|---------|-------------|
| `static` | 固定 | No camera movement |
| `pan` | 横摇 | Horizontal rotation |
| `tilt` | 纵摇 | Vertical rotation |
| `tracking` | 跟拍 | Following subject |
| `crane` | 升降 | Vertical movement |
| `zoom` | 变焦 | Focal length change |
| `handheld` | 手持 | Unstable, documentary feel |

## Auto Style Selection

When no `--style` is specified, analyze content for genre signals:

| Content Signals | Selected Style |
|----------------|----------------|
| Mystery, detective, shadow, night, cigarette | `noir` |
| Action, explosion, hero, epic, battle | `blockbuster` |
| Personal, quiet, everyday, subtle | `indie` |
| Japanese, manga, emotional, school, transform | `anime` |
| Real, interview, archive, truth | `documentary` |
| Fear, dark, monster, blood, suspense | `horror` |
| Love, kiss, relationship, heart, wedding | `romance` |
| Space, future, robot, AI, dystopia | `scifi` |
| Sword, martial arts, ancient China, honor | `wuxia` |
| Draft, concept, rough, storyboard, previs | `sketch` |

## File Management

### With Script Path

```
path/to/
├── script.md
└── storyboard/
    ├── characters/
    │   ├── characters.md    # 角色定义文本
    │   └── characters.png   # 角色参考图 (可选)
    ├── beat-board.md        # 情绪节奏板
    ├── outline.md           # 详细分镜大纲
    ├── prompts/
    │   ├── shot-1-1.md
    │   ├── shot-1-2.md
    │   └── ...
    ├── images/
    │   ├── shot-1-1.png
    │   ├── shot-1-2.png
    │   └── ...
    └── validation.md        # 验证检查记录 (可选)
```

### Without Script Path

```
storyboard-outputs/
└── YYYY-MM-DD/
    └── [project-slug]/
        ├── characters/
        │   ├── characters.md
        │   └── characters.png
        ├── beat-board.md
        ├── outline.md
        ├── prompts/
        │   └── ...
        └── images/
            └── *.png
```

## Workflow Overview

```
Step 1: 分析剧本 + 选择风格变体 + 锁定色彩
        ↓
Step 2: 定义角色 → characters/
        ↓
Step 3: 创建 Beat Board (情绪节奏板)
        ↓
    ════════════════════════════
    ║ Checkpoint #1: 前期验证  ║
    ════════════════════════════
        ↓
Step 4: 详细镜头分解 → outline.md
        ↓
    ════════════════════════════
    ║ Checkpoint #2: 分镜验证  ║
    ════════════════════════════
        ↓
Step 5: 生成 Prompt 文件 → prompts/
        ↓
Step 6: 生成图像 → images/
        ↓
    ════════════════════════════
    ║ Checkpoint #3: 成品验证  ║
    ════════════════════════════
        ↓
Step 7: 完成报告
```

---

### Step 1: Analyze Script & Select Style + Color Variant

1. Read script/scene content
2. If `--style` specified, use that style; otherwise auto-select
3. **CRITICAL: Select COLOR VARIANT from the style file**
   - Read `references/styles/<style>.md`
   - Choose ONE variant (A, B, or C) based on content mood
   - Record the EXACT hex codes - these are MANDATORY for all prompts
4. Extract key information:
   - Characters and their descriptions
   - Locations and environments
   - Key actions and emotions
   - Dialogue and its subtext
   - Time of day, weather, mood

**Example Color Lock Decision:**
```
Style: noir
Variant: A (WARM NOIR)
Locked Colors:
- Primary: #000000
- Secondary: #F5F0E6
- Accent: #D4A44C
- Shadows: #1A1510
- Highlights: #FFE4B5
```

---

### Step 2: Define Characters (角色定义)

**Purpose**: Establish visual consistency before any shot generation.

1. Extract all characters from script
2. Create `characters/characters.md` with detailed specs:
   - Physical appearance (face, body type, age)
   - Hair style and color
   - Costume for this project
   - Key identifying features
   - Expression range needed
3. (Optional) Generate `characters/characters.png` reference sheet

**Reference**: `references/character-template.md`

---

### Step 3: Create Beat Board (情绪节奏板)

**Purpose**: Map emotional arc before detailed shot breakdown.

1. Identify 3-7 key emotional beats per scene
2. For each beat, define:
   - Time point
   - Emotion keyword
   - Intensity (1-5)
   - Visual description (atmosphere, not shots)
   - Audio/music hints
3. Draw emotion curve diagram
4. Save as `beat-board.md`

**Reference**: `references/beat-board-template.md`

---

### Checkpoint #1: Pre-Production Validation

Before proceeding, verify:
- [ ] Style + Variant selected and locked
- [ ] All 5 color hex codes recorded
- [ ] Characters defined with key features
- [ ] Beat Board complete with emotion curve
- [ ] Emotion arc makes narrative sense

**Reference**: `references/validation-checklist.md`

---

### Step 4: Shot Breakdown (镜头分解)

Analyze each scene and break into shots following these principles:

**Shot Rhythm**:
| Scene Type | Shot Pacing |
|------------|-------------|
| Action | Fast cuts, 2-3 seconds per shot |
| Dialogue | Medium pacing, shot-reverse-shot |
| Emotional | Slow, longer takes |
| Transition | Establishing → Medium → Close-up |

**Coverage Checklist**:
- [ ] Establishing shot for new locations
- [ ] Master shot for scene geography
- [ ] Coverage of each character
- [ ] Reaction shots
- [ ] Insert shots for important details
- [ ] Cutaways for pacing

**Continuity Requirements** (for each shot):
- [ ] 轴线位置标注 (180-degree rule)
- [ ] 视线方向标注 (Eyeline match)
- [ ] 屏幕位置标注 (Screen direction)
- [ ] 时间关系标注 (Temporal continuity)

**Reference**:
- `references/shot-types/framing.md` - 景别详解
- `references/shot-types/angles.md` - 角度详解
- `references/shot-types/movement.md` - 运动详解
- `references/shot-types/composition.md` - 构图详解
- `references/continuity-rules.md` - 连贯性规则

---

### Step 5: Generate Outline

```markdown
# Storyboard Outline: [Project Title]

**Source**: [script file or "Direct input"]
**Style**: [selected style]
**Variant**: [chosen variant - e.g., "WARM NOIR"]
**Aspect Ratio**: [ratio]
**Total Shots**: N shots
**Generated**: YYYY-MM-DD HH:mm

---

<COLOR_LOCK>
⚠️ MANDATORY - USE THESE EXACT COLORS FOR ALL SHOTS:
- Primary:    [hex] - [name]
- Secondary:  [hex] - [name]
- Accent:     [hex] - [name]
- Shadows:    [hex] - [name]
- Highlights: [hex] - [name]
</COLOR_LOCK>

---

<STYLE_INSTRUCTIONS>
Visual Style: [Overall style description]
Color Palette: Locked to [variant name] - see COLOR_LOCK above
Lighting: [Key lighting approach - using locked colors only]
Line Style: [For storyboard rendering]
Reference Films: [1-2 reference films]
</STYLE_INSTRUCTIONS>

---

<CHARACTER_REFERENCE>
[Character Name]:
- Appearance: [physical description]
- Costume: [typical clothing]
- Key features: [distinguishing features]
- Reference: [actor/character reference if any]

[Repeat for each character]
</CHARACTER_REFERENCE>

---

## Scene 1: [Scene Title]

**Location**: [Where]
**Time**: [When - day/night, weather]
**Characters**: [Who is present]
**Scene Goal**: [What this scene accomplishes]

---

### Shot 1.1

**Filename**: shot-1-1.png
**Shot Type**: establishing / wide
**Angle**: eye-level
**Movement**: static → slow pan right
**Movement Symbol**: ◎→

// VISUAL
[Detailed description of what we see]

// COMPOSITION
- 构图法则: [三分法/中心/对角线等]
- FG (前景): [描述]
- MG (中景): [描述]
- BG (背景): [描述]

// CONTINUITY
- 轴线: [描述轴线位置和机位]
- 视线方向: [角色看向哪里]
- 屏幕位置: [角色A=左/右, 角色B=左/右]
- 与上一镜衔接: [动作匹配/视线匹配/硬切]

// ACTION
[What happens in this shot]

// AUDIO
Sound: [ambient sounds, music cue]
Dialogue: [if any]

// DURATION
Approx: 4 seconds

// TRANSITION → [Cut/Dissolve/Fade等]

// NOTES
[Director notes]

---

### Shot 1.2
...
```

---

### Checkpoint #2: Outline Validation

Before generating prompts, verify:
- [ ] 每个场景有建立镜头 (Establishing shots)
- [ ] 对话有正反打覆盖 (Shot-reverse-shot)
- [ ] 情绪高潮有特写支撑 (Close-ups for emotional peaks)
- [ ] 180度规则遵守或有合法跨轴 (180° rule)
- [ ] 视线方向匹配 (Eyeline matches)
- [ ] 屏幕方向一致 (Screen direction)
- [ ] 景别有足够变化 (Shot variety)

**Reference**: `references/validation-checklist.md`

---

### Step 6: Create Prompt Files

For each shot, create a detailed prompt file using the **Prompt Template v2**.

**Quick Format**:
```markdown
# Frame [X.X] | [Style-Variant] | [Ratio]

## COLOR PALETTE (MANDATORY)
- Primary: #XXXXXX | Secondary: #XXXXXX | Accent: #XXXXXX
- Shadows: #XXXXXX | Highlights: #XXXXXX

## SHOT SPECIFICATION
景别: [EWS/WS/MS/CU/ECU] | 角度: [Eye/Low/High] | 运动: [符号]

## CONTINUITY
轴线: [描述] | 视线: [方向] | 位置: [角色左右位置]

## COMPOSITION
构图: [法则] | FG: [前景] | MG: [中景] | BG: [背景]

## CHARACTER REFERENCE
[角色名]: [位置/动作/表情] - 参照 characters.md

## VISUAL CONTENT
[详细画面描述]

## LIGHTING
[光源描述] - 使用锁定色彩

## RENDERING
帧号 [X.X] 左上角 | 底部: "[场景] - [动作]"
运动箭头: [符号]

## TRANSITION → [下一镜转场]
```

⚠️ **CRITICAL**:
- 所有prompt必须包含完整的 COLOR PALETTE
- Hex codes 必须与 Step 1 锁定的完全一致
- 角色描述必须与 characters.md 一致

**Reference**: `references/prompt-template-v2.md` (完整版模板)

---

### Step 7: Generate Images

**Character Consistency**:
1. Generate character reference sheet first (if characters are important)
2. Use reference image upload for subsequent shots
3. Use same sessionId for entire storyboard

**Session Management**:
```bash
# Generate unique session ID at start
sessionId = "storyboard-{project-slug}-{timestamp}"

# Use for all shots
/baoyu-gemini-web --promptfiles system.md prompts/shot-1-1.md --image images/shot-1-1.png --sessionId $sessionId
```

**Generation Order**:
1. Character reference sheet (if needed) → `characters/characters.png`
2. Establishing shots first (set the visual baseline)
3. Then sequential shots
4. Save all images to `images/` directory

**On Generation Failure**:
1. Auto-retry once
2. If still fails, log error and continue to next shot
3. Mark failed shots for manual review

---

### Checkpoint #3: Post-Generation Validation

After all images generated, verify:
- [ ] 色彩方案一致 (Color consistency across all shots)
- [ ] 角色外观一致 (Character appearance consistent)
- [ ] 光线方向场景内统一 (Lighting direction consistent)
- [ ] 帧号标注正确 (Frame numbers correct)
- [ ] 故事可从图片理解 (Story readable from images alone)

**Remediation**:
- 不一致镜头: 重新生成
- 使用同一sessionId继续生成

**Reference**: `references/validation-checklist.md`

---

### Step 8: Assembly & Export

After generation:
1. Verify all images in `images/` directory
2. Generate shot list summary

```markdown
# Shot List Summary

| Shot | Type | Duration | Action | Dialogue |
|------|------|----------|--------|----------|
| 1.1 | EST | 4s | City skyline at dawn | — |
| 1.2 | WIDE | 3s | Hero walks down street | — |
| 1.3 | CU | 2s | Hero's determined face | "今天，一切都会改变。" |
...
```

---

### Step 9: Completion Report

```
Storyboard Complete!

Project: [title]
Style: [style name]
Ratio: [aspect ratio]
Location: [directory path]

Scenes: X
Total Shots: Y

Scene 1: [title] - Z shots
- scene01-shot01.png ✓ EST
- scene01-shot02.png ✓ WIDE
- scene01-shot03.png ✓ CU
...

Scene 2: [title] - Z shots
...

Output files:
- outline.md (shot breakdown)
- prompts/ (generation prompts)
- *.png (storyboard frames)
```

## Storyboard Drawing Conventions

All generated frames should include:

1. **Frame border** with shot number (e.g., "1.3")
2. **Action arrows** for character movement
3. **Camera movement notation**:
   - → PAN RIGHT
   - ↑ TILT UP
   - ⟳ TRACKING
   - ↗ CRANE UP
4. **Brief action description** below frame
5. **Dialogue snippet** (if any) in quotation marks

## Style-Specific Notes

### Noir
- Heavy use of shadows (chiaroscuro)
- Single light sources
- Venetian blind shadows
- Cigarette smoke, rain
- Dutch angles for tension

### Blockbuster
- Epic scale compositions
- Dynamic angles
- Lens flares acceptable
- Rich, saturated colors
- Rule of thirds, golden ratio

### Anime
- Expressive eyes
- Speed lines for action
- Dramatic lighting changes
- Cherry blossoms, lens flares
- Bold outlines

### Wuxia
- Flowing fabric and hair
- Ink wash backgrounds
- Bamboo, mountains, temples
- Elegant poses
- Wire-fu action lines

### Sketch
- Visible pencil strokes and hatching
- Paper texture visible
- Varying line weights
- Construction lines may show
- Hand-drawn frame borders
- Loose, gestural energy
- Cross-hatching for shadows

## References

所有参考文档位于 `references/` 目录：

### 镜头语言
| 文件 | 内容 |
|------|------|
| `shot-types/framing.md` | 景别详解 (EWS→ECU) |
| `shot-types/angles.md` | 角度详解 + 心理效果 |
| `shot-types/movement.md` | 运动类型 + 标准符号 |
| `shot-types/transitions.md` | 转场类型详解 |
| `shot-types/composition.md` | 构图法则 (三分法、引导线等) |

### 风格定义
| 文件 | 内容 |
|------|------|
| `styles/noir.md` | 黑色电影风格 (3变体) |
| `styles/blockbuster.md` | 商业大片风格 (3变体) |
| `styles/indie.md` | 独立电影风格 (3变体) |
| `styles/anime.md` | 动画风格 (3变体) |
| `styles/documentary.md` | 纪录片风格 (3变体) |
| `styles/horror.md` | 恐怖片风格 (3变体) |
| `styles/romance.md` | 爱情片风格 (3变体) |
| `styles/scifi.md` | 科幻片风格 (3变体) |
| `styles/wuxia.md` | 武侠风格 (3变体) |

### 模板与检查
| 文件 | 内容 |
|------|------|
| `character-template.md` | 角色定义模板 |
| `beat-board-template.md` | 情绪节奏板模板 |
| `prompt-template-v2.md` | 分镜提示词模板 |
| `continuity-rules.md` | 连贯性规则 (180度规则等) |
| `validation-checklist.md` | 验证检查清单 |

---

## Notes

- Storyboards are visual planning tools - clarity over beauty
- Each frame should communicate ONE clear idea
- Maintain 180-degree rule awareness
- Consider eyeline matches between shots
- Image generation: 10-30 seconds per frame
- Use cartoon/stylized versions for real public figures
- Output language matches input content
- **Always use same sessionId** for entire project to maintain consistency
- **Color lock is mandatory** - never deviate from chosen variant's hex codes
