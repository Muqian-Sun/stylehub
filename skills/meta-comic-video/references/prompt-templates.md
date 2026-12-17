# 提示词模板库 · Prompt Templates

按目标模型和任务类型取用对应模板。投喂 Kling / Veo / Seedance 等国际或原生多模态视频模型时优先使用**英文结构版**，中文版用于审稿与中文优先模型。

---

## 一、首帧「契诃夫之枪」锁图模板（I2V 起点用）

把纸面载体、6 格布局、出口记号、可裁白纸边与桌边实景双胞胎道具在首帧一次钉死：

```text
Top-down 90-degree macro photograph of a thick textured [CARRIER_PAPER: e.g., cream cotton vintage 6-panel comic sheet] lying flat on an aged scratched [DESK_SURFACE: e.g., dark walnut wooden desk], bathed in warm golden afternoon sunlight raking from the upper-left.
The sheet features crisp hand-inked borders, authentic [PRINT_CRAFT: e.g., fine Ben-Day halftone dot shading / ink wash grain / blueprint grid], plus a clean blank vertical margin strip along the right edge.
Just off the right edge of the paper on the real desk sits a photorealistic 3D [TWIN_PROP: e.g., pair of red-handled stainless steel scissors].
Inside the printed layout (strictly NO text, NO letters, NO numbers anywhere):
- Opening panel: a charming flat 2D hand-inked [PROTAGONIST_2D] in dynamic motion.
- Middle panels: [IN_PAGE_ELEMENTS: e.g., drawn staircase, glossy hand-drawn puddle, drawn wooden table with drawn matching twin prop and a completely empty speech bubble, one completely blank transition panel].
- Exit panel (bottom-right): a clear [PORTAL_MARK: e.g., dashed black rectangle enclosing a large dashed circle].
Natural optical macro realism on the desk and paper fibers, strict 2D hand-drawn craft inside the panels, 16:9 widescreen composition.
```

---

## 二、45 秒一镜到底全长模板（适配 Kling 4.5 等长镜头音画同步模型）

```text
[STYLE & MEDIUM LOCK]
Single continuous 45-second one-take mixed-media live-action & 2D hand-drawn animation short film, 24fps, 16:9, ZERO hard cuts, ZERO on-screen text, ZERO background music (pure tactile close-mic Foley and natural outdoor ambience only).
The real world is filmed in warm cinematic macro live-action photography on [DESK_SURFACE] beside [WINDOW_OR_EXIT], lit consistently by golden afternoon side-light from upper-left.
The protagonist remains strictly a flat 2D hand-inked cartoon [PROTAGONIST_2D] throughout the ENTIRE film—bold ink outlines, flat vintage colors. Once exiting the paper into the 3D world, they stay a flat animated 2D cutout with a razor-thin 1px white die-cut paper edge, grounded exclusively by realistic contact shadows and directional cast shadows on the paper and desk—NEVER morphing into a 3D CGI character.

[OPENING SETUP — 0s]
Top-down 90-degree macro view of [CARRIER_PAPER] on [DESK_SURFACE], with a blank right-hand paper margin strip and the real 3D [TWIN_PROP] resting on the desk off the right edge.

[CONTINUOUS TIMELINE]
0–5s (Break Panel Borders): Overhead camera glides smoothly as the 2D protagonist bursts across the panel gutter into the next panel, performing [GAG_1_CROSS_PANEL]. Sound: brisk cartoon footsteps and physical tumble Foley.
5–12s (Materialize Medium): [GAG_2_PAPER_PEEL_OR_SPILL], followed by [GAG_3_SYMBOL_TO_3D_POP], dropping the protagonist next to the drawn [TWIN_PROP]. Sound: crisp paper peel, liquid splash / balloon stretch and sharp POP, solid thump.
12–19s (Tunnel Beneath Paper): Failing to lift the flat drawn [TWIN_PROP], the protagonist angrily stomps/scratches until cracks radiate and rip open a jagged black paper hole. They plunge through; a soft translucent shadow scurries UNDERNEATH the semi-translucent paper across the blank panel toward [PORTAL_MARK]. Sound: stomps, sharp paper rip, muffled scurrying beneath paper.
19–21s (Break Into 3D World): They burst upward right through the center of [PORTAL_MARK], curling jagged white fibrous paper petals that reveal [DESK_SURFACE] below. Now standing ON TOP of the paper as a living 2D cutout with a crisp 1px white edge and a long warm directional cast shadow, they dart off the right edge, hoist the oversized real 3D [TWIN_PROP], and drag it onto the blank right paper margin. Sound: explosive paper tear, metallic/wood tool clatter, gentle [OUTDOOR_AMBIENCE] softly fading in.
21–31s (Camera Crane-Down & Cutting): As the protagonist pushes the giant real [TWIN_PROP] straight down the blank margin—slicing off a long paper strip while kicking up tiny paper shavings—the camera performs a seamless continuous crane-down from 90-degree overhead to a low-angle macro eye-level tabletop shot with shallow depth of field (creamy sunlit bokeh background). At the final cut, the strip flips up as the protagonist tumbles playfully onto the real desk, giggles, and hops up. Sound: rhythmic ASMR-like cutting Foley on thick paper, desk tumble, playful short giggle.
31–38s (Handcraft 3D Vehicle): On the sunlit desk (sheet and real tool softly blurred to the left), the 2D protagonist energetically folds/crafts the cut strip into a real 3D [HANDCRAFT_VEHICLE] (retaining slightly ragged cut edges) and hops aboard. Sound: crisp authentic paper folding and creasing Foley, outdoor ambience.
38–45s (Takeoff & Escape): [TAKEOFF_ACTION]; the 2D protagonist pilots the real 3D [HANDCRAFT_VEHICLE] low over the blurred printed sheet below and straight out through [WINDOW_OR_EXIT], soaring into [OPEN_EXIT_COLOR_WORLD] until shrinking into a joyful tiny speck. Sound: scampering takeoff, breezy whoosh, wide sunny outdoor ambience fading naturally.
```

---

## 三、10–15 秒分段首尾帧接力模板（常规视频模型用）

单次生成上限 10–15s 时，按 **4 个物理稳定锚点** 分段，每段用上一段**末帧**作 I2V 首帧：

| 分段 | 建议时长 | 首帧来源 | 必须锁稳的末帧交接态 | 核心提示词焦点 |
| --- | --- | --- | --- | --- |
| **Clip 1** | `10–12s` | 首帧锁图静帧 | 主角落定在画内「双胞胎道具」旁，正俯拍该格 | 跨格越界 + 卷纸角/泼溅出框 + 符号变 3D 炸裂坠落 |
| **Clip 2** | `9–10s` | Clip 1 末帧 | 主角破出虚线圆洞，带 1px 白边与长影站在右侧白边旁，刚抓起桌边真实 3D 道具（仍俯拍） | 跺破纸洞 + 纸背暗影穿空白格 + 撕瓣跃出 + 取真道具 + 淡入室外环境声 |
| **Clip 3** | `10–12s` | Clip 2 末帧 | 白纸条已完整裁断平摊在木桌上，主角站稳准备折纸；**机位已完成压低至桌面低角微距浅景深** | **核心任务：借推剪刀直线裁纸完成顶拍→微距低角连续压镜** + 纸屑飞溅 + 翻倒咯咯笑弹起 |
| **Clip 4** | `12–13s` | Clip 3 末帧 | 室外开放天空/雨景构图，载具缩成远方小点 | 亲手折成 3D 载具 + 助跑起飞/启航 + 低空掠过原稿 + 冲出窗框融入明亮室外 |

---

## 四、两套即用换题材完整示范

### 示范 1｜古籍宣纸 × 水墨小猫（东方纸艺逃逸，英文投喂版）
```text
Single continuous 45-second one-take mixed-media live-action & 2D ink-wash animation short film, 24fps, 16:9, ZERO hard cuts, ZERO readable text, ZERO background music (pure close-mic paper, ink splash, bamboo blade, water trickle, and gentle garden rain Foley only).
Warm moody macro photography of an antique dark elm tea table beside an open wooden window overlooking misty green bamboo in soft spring rain, soft natural daylight from upper-left.
An open thread-bound aged xuan-paper Chinese picture book lies flat on the table, with a blank vertical xuan-paper margin on the right and a real 3D bamboo paper-knife resting on the elm wood beside it. The protagonist stays strictly a flat 2D expressive black-ink cartoon kitten wearing a vermilion red collar bell—loose calligraphic brushstrokes, flat ink tones; once off the page it keeps a razor-thin pale paper fiber cutout edge and realistic directional cast shadows on the wood—NEVER becoming a 3D CGI cat.
0–12s: Top-down overhead camera follows the 2D ink kitten vaulting across the book spine gutter, swatting a drawn inkstone so black ink droplets splash OUTSIDE the printed border onto the blank margin, then bouncing off a red seal stamp that puffs into a 3D rubber block before popping into ink rings.
12–20s: Failing to drag a drawn bamboo knife, the kitten claws open a jagged hole through an old wormhole dot, dives underneath, scurries as a soft dark silhouette behind the semi-translucent blank page, and tears upward out of a dotted perforation mark into the 3D world with curled xuan-paper fibers and a crisp cast shadow. It darts onto the elm table and drags the oversized real bamboo paper-knife back onto the right margin as distant soft rain and birdsong fade in.
20–32s: Pushing the real bamboo knife straight down the margin to slice off a white xuan-paper strip—shedding soft paper lint—the camera performs a seamless crane-down from 90-degree overhead to a low-angle macro tabletop shot with shallow depth of field, revealing misty sunlit bamboo bokeh through the open window. The strip curls as the kitten tumbles onto the polished tea table, shakes its whiskers, and bounces up.
32–45s: The 2D kitten briskly folds the cut xuan-paper strip into a real 3D origami paper boat, hops inside, and launches into a shallow glistening stream of spilled tea flowing from a ceramic tea tray across the dark wood. Camera tracks left and tilts smoothly up as the tiny paper boat glides past the blurred open book toward the open wooden window, drifting out into cool silver-green rainlight and sunlit bamboo.
```

### 示范 2｜工程蓝图 × 白线小工程师（理科浪漫逃逸，中文成稿版）
```text
45 秒一镜到底混合媒介短片，24fps，16:9，全程零硬切、零可读文字、零配乐（仅保留蓝图纸沙沙声、金属圆规脆响、美工刀切纸、折翼压痕与电扇柔风拟音）。
实景为斜洒暖金夕阳的旧橡木绘图桌，桌旁敞开阳台玻璃门外可见柔和虚化的金色晚霞天空。深普鲁士蓝工程蓝图平铺在桌面上（白色细坐标网格、剖面斜坡、空白留白格、右下角白色靶心圆，右侧留有一条白色图纸边），桌右实景躺着一把黄柄金属美工刀，左后方静置一台复古金属小电扇。主角全程严格保持 2D 白色等宽工程线稿配明黄安全帽的卡通小工程师，破纸后带 1px 极细蓝白模切纸边与真实斜向投影，严禁变成 3D 建模人物。
0–12 秒：90° 顶拍跟随小工程师沿剖面斜坡滑跨图框，拔起图纸上一根白色尺寸标注箭头当撑杆跃过网格，掀开卷起的比例尺角跌落在画中黄色美工刀旁。
12–20 秒：搬不动画中美工刀后，他掏出小锤敲裂图纸撕开黑洞跳入，背透移动亮影穿过留白区，从右下角白色靶心圆中心撕破蓝图纸瓣跃上实景桌面，冲下纸缘扛起桌边真实 3D 黄柄美工刀拖回右侧白边，窗外黄昏远风轻响淡入。
20–32 秒：小工程师推着巨大真实美工刀沿白边笔直划切，切出细碎纸屑；镜头同步无剪辑摇臂压低至桌面微距浅景深平视，背景浮现逆光复古小电扇与晚霞阳台门散景；切完瞬间他向后滚倒又敏捷起身拍灰。
32–45 秒：他在反光橡木桌上将裁下的长纸条折成锋利的 3D 纸滑翔翼，钻入机腹抓稳横梁；桌边小电扇轻风拂过，他顺风助跑离地，镜头左追再流畅仰摇，目送 2D 小工程师驾驶 3D 纸滑翔翼低空掠过下方虚化蓝图，迎着温暖金风冲出敞开的阳台门，直入高明度晚霞蓝金天空远去。
```
