# CASE-T-01｜约瑟夫·普里斯特利《人物传记图表》（1765）

> **主类型：** 编年型（Chronological / Timeline）  
> **辅助逻辑：** 层级/分类组织（人物职业类别分栏）  
> **作者：** Joseph Priestley（约瑟夫·普里斯特利，1733—1804）  
> **出版时间：** 1765 年  
> **作品原名：** *A Chart of Biography*

## 1. 原图与可靠来源

- **馆藏原作记录：** [Wellcome Collection：A chart of biography](https://wellcomecollection.org/works/vsfs2wzg)（记录作者、1765 年出版信息及作品题名）
- **数字化原图：** [Wikimedia Commons：PriestleyChart.gif](https://commons.wikimedia.org/wiki/File:PriestleyChart.gif)（页面提供 2,463 × 1,177 像素文件及公有领域信息）
- **可交互学术数字版：** [University of Oregon：A Specimen of a Chart of Biography](https://darkwing.uoregon.edu/~dbr/priestley/)（对照原版刻印与索引，展示人物条目和时间线）
- **历史地图馆藏说明：** [David Rumsey Map Collection：A Chart of Biography](https://www.davidrumsey.com/luna/servlet/detail/RUMSEY~8~1~356170~90123068)
- **背景研究：** [National Endowment for the Humanities：Joseph Priestley Created Revolutionary “Maps” of Time](https://www.neh.gov/article/joseph-priestley-created-revolutionary-maps-time)
- **原始说明书数字文本：** [A Description of a Chart of Biography（1765）](https://pages.uoregon.edu/infographics/timeline/pages/biography/text/full.pdf)

原图档案显示该作品为 1765 年出版；Wellcome Collection 与 David Rumsey 的馆藏记录可用于核对作者、题名和年代。原图可通过 Commons 页面查看；若复制图片到其他平台，仍应遵守对应档案页的署名与许可要求。

## 2. 作品要解决的问题

作品把历史人物的生存年代放在同一张图中，使读者能够比较不同人物何时生活、彼此是否同时代、寿命长短以及不同知识/职业领域在时间上的交叠。它把抽象的历史时间转化为可横向浏览和比较的图形空间。

## 3. 基础数据逻辑与类型判定

### 主类型：编年型

作品最核心的组织轴是连续时间：人物生命的起点和终点沿时间轴定位，读者通过横向位置判断年代，通过线段长度判断寿命跨度。因此，时间先后与持续区间构成主要数据逻辑。

### 辅助逻辑：分类分栏

人物同时被分配到不同职业/成就类别中，类别分栏帮助读者比较同一时期不同领域的人物。但类别不是主轴；若没有时间坐标，人物生平区间的比较就无法成立。

### 数据结构

- 人物实体：姓名及人物身份。
- 时间区间：出生与死亡年份；部分历史人物的日期信息存在不确定性。
- 分类字段：政治家与军事人物、神学家与形而上学家、数学家与医生、艺术家、诗人、演说家与评论家、历史学家与古物研究者、律师等类别（以具体版本的图面分类为准）。
- 关系字段：人物之间的同时代关系、寿命跨度和跨类别时间重叠。

## 4. 使用的统计图形与图表方法

1. **时间轴（Timeline）：** 横向位置对应历史年代。
2. **区间线段（Interval / Lifespan Bar）：** 每条短横线表示人物生命或可考活动的时间跨度。
3. **分面/分栏（Faceted Categories）：** 按职业或成就领域分区，便于跨类别比较。
4. **网格与刻度：** 提供年代定位和横向比较的参照。
5. **索引/目录：** 配合原始说明书中的姓名目录和日期，帮助读者从名字查回图表位置。

这不是以柱高表示数值的统计柱状图，而是以时间位置和区间长度为核心的编年图形。

## 5. 视觉编码拆解

| 数据字段 | 视觉编码 | 作用 | 阅读注意 |
|---|---|---|---|
| 出生/起始年代 | 线段左端的横向位置 | 表示时间起点 | 需依赖年代刻度 |
| 死亡/结束年代 | 线段右端的横向位置 | 表示时间终点 | 历史日期可能不精确 |
| 寿命跨度 | 横线长度 | 比较持续时间 | 不能把线长误读为人物重要性 |
| 人物类别 | 分栏/分区位置 | 形成领域分类 | 分类体系反映作者时代的知识观 |
| 人物姓名 | 文字标签 | 识别具体对象 | 高密度区域容易出现拥挤 |
| 年代参照 | 网格线与刻度 | 帮助估读时间 | 缩小观看时刻度辨识度下降 |

**关键编码关系：** 横向位置 = 时间；横线长度 = 时间跨度；分栏位置 = 类别。它将“何时发生/存在”与“持续多久”放在同一条线段上表达。

## 6. 信息架构与视觉叙事

### 信息架构
- 第一层：整体时间范围及年代刻度。
- 第二层：人物类别分栏。
- 第三层：每位人物的时间区间。
- 第四层：姓名索引与说明文字。

### 阅读路径
1. 先找到横向年代刻度，理解全图覆盖的时间范围。
2. 选择一个类别分栏，浏览其中人物的生命区间。
3. 沿横向比较不同人物的线段，判断是否同时代及持续时间。
4. 跨分栏比较同一时期不同领域的人物活动。
5. 使用姓名目录或索引确认具体人物信息。

### 叙事方式

作品不是讲述单一人物的线性故事，而是建立一张“历史同时性地图”：通过大量人物生命区间的并置，让读者发现时代交叠、领域并存和时间跨度。

## 7. 优点与局限

### 优点
- 将抽象时间转化为可直接比较的空间位置。
- 同时呈现起止时间和持续时长。
- 通过分类分栏保留领域差异，又允许跨领域比较。
- 大量人物能够在一个统一坐标系统中被检索和比较。

### 局限与批判性阅读
- 人物入选标准并非中立。NEH 的历史介绍指出，普里斯特利按名望而非道德功绩选人；图表的人物构成也体现其时代偏见，女性及非欧洲人物代表性不足。
- 分类体系反映十八世纪知识分类方式，不应直接视为今天通用的职业分类。
- 对古代人物的出生、死亡年代常存在不确定性，线段可能是估计或近似值。
- 人名密集，读者需要借助索引和较高分辨率图像，快速扫读并不容易。

## 8. 对异宠饲养信息图项目的可迁移方法

- 若未来获得真实的饲养起始年份、饲养持续时间或转养时间，可使用时间线或区间条展示饲养历程。
- 若要比较不同物种的生命周期、寿命区间或照护阶段，可把物种类别作为分栏，把时间跨度作为线段。
- 不应将横线长度编码为“饲养人数”；人数需要单独的数量编码。
- 当前 SIM 数据并未提供可核验的个体连续追踪时间序列，因此不能据此制作真实饲养历程时间线。若使用演示数据，必须明确标注为模拟情景。

## 9. 案例结论

**正式判型：编年型；辅助标签：分类分栏、区间图、历史信息可视化。**

普里斯特利的《人物传记图表》是早期系统性时间图表的代表作品。其最值得学习的不是装饰风格，而是将时间位置、持续区间和类别分组映射到统一坐标系统的设计方法。

## 10. 参考文献与来源

1. Priestley, Joseph. *A Chart of Biography*. 1765. [Wellcome Collection 馆藏记录](https://wellcomecollection.org/works/vsfs2wzg).
2. [University of Oregon：A Specimen of a Chart of Biography](https://darkwing.uoregon.edu/~dbr/priestley/).
3. [David Rumsey Historical Map Collection：A Chart of Biography](https://www.davidrumsey.com/luna/servlet/detail/RUMSEY~8~1~356170~90123068).
4. [National Endowment for the Humanities：Joseph Priestley Created Revolutionary “Maps” of Time](https://www.neh.gov/article/joseph-priestley-created-revolutionary-maps-time).
5. Priestley, Joseph. *A Description of a Chart of Biography*. 1765. [University of Oregon 数字文本](https://pages.uoregon.edu/infographics/timeline/pages/biography/text/full.pdf).

---
**档案说明：** 本文依据可访问的原图、馆藏记录及学术数字版撰写。对具体人物年代、入选标准和类别的进一步量化分析，应以原始说明书及逐条数据核验为依据，不将图面估读值冒充精确原始数据。
