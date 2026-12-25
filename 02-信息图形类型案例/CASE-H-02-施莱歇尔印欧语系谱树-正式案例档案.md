# CASE-H-02｜奥古斯特·施莱歇尔印欧语系谱树（1853／1861）

> **主类型：** 层级型（Hierarchical）  
> **辅助逻辑：** 编年演化叙事、分类关系  
> **作者：** August Schleicher（奥古斯特·施莱歇尔）  
> **作品：** 印欧语系语言谱系树（Stammbaum）

## 1. 原图与来源

- [Indiana University Press：Graphic Representation of Models in Linguistic Theory — Tree diagrams](https://publish.iupress.indiana.edu/read/graphic-representation-of-models-in-linguistic-theory/section/d0ddb20d-2684-4a81-8637-cc64d5693cdb)：介绍树形图在语言学中的历史来源，并指出施莱歇尔在 1860 年《Die deutsche Sprache》中使用语言谱系树。
- [Springer：Depicting the Tree of Life](https://link.springer.com/article/10.1007/s12052-011-0355-0)：图 11 对照展示施莱歇尔 1853 与 1861 年的印欧语系谱树，并讨论其历史语境。
- [University of Texas：A Reader in Nineteenth Century Historical Indo-European Linguistics](https://lrc.la.utexas.edu/books/reader/8-a-schleicher)：收录施莱歇尔相关文本及对谱系树模型的历史评述。
- [Priestly, 1975：Schleicher, Čelakovský, and the Family-Tree Diagram](https://www.benjamins.com/catalog/hl.2.3.03pri)：讨论施莱歇尔与同时代学者的谱系树图历史。

研究中可确认：施莱歇尔在 1853 年已发表语言谱系树图，1861 年又出现更成熟的树形版本。这里以学术论文图 11 所展示的 1853/1861 图像为对象，不把后世重绘图误当作原版。

## 2. 作品解决的问题

谱系树试图把语言之间的亲缘和分化关系转化为可见结构：从共同来源向下分支，读者可沿树干与枝条理解语言群体之间被假定的历史从属关系。其核心不是统计数量，而是表达分类与分化关系。

## 3. 五类逻辑判型

### 主类型：层级型

树干、主枝和次级枝条构成由上位到下位的分支结构。节点之间的连接表达谱系上的从属/分化关系，树的拓扑结构决定信息组织方式。

### 辅助逻辑：编年型

分支隐含历史分化过程，但图面树枝并不自动等于精确时间轴；若没有明确年代刻度或分支长度标尺，不应把枝条长度解释为具体时间。

### 排除其他类型

- 不是编目型主导：虽然列出语言名称，但语言条目由谱系分支组织。
- 不是字母表型：没有按名称字母序检索。
- 不是地理图形型：树形布局并非地理位置或空间路径地图。

## 4. 数据结构

| 数据字段 | 含义 | 视觉关系 |
|---|---|---|
| language_id | 语言/语言群体标识 | 节点 |
| parent_group | 假定的上位祖系 | 父子连接 |
| descendant_group | 下位分支 | 子节点 |
| split_relation | 分化关系 | 分叉 |
| historical_period | 历史时期（若有可靠证据） | 辅助注释 |

上述字段是对谱系树数据模型的分析抽象，并非声称原图包含数据库字段。原图中各语言标签与分支关系应以对应版本的图像为准。

## 5. 图形方法与视觉编码

1. **树状图（Tree Diagram）：** 节点通过枝干连接。
2. **分叉拓扑：** 一个上位节点可分化为多个下位节点。
3. **节点标签：** 语言或语言群体名称。
4. **空间层级：** 靠近根部表示较上位/共同来源，末端表示下位分支。
5. **枝条方向：** 帮助追踪分化路径；除非图例明确，不代表数量或时间长度。

| 信息 | 视觉编码 | 阅读作用 | 误读风险 |
|---|---|---|---|
| 上下位关系 | 树干与枝条连接 | 识别谱系组织 | 把图形上下位置误当作价值高低 |
| 分化事件 | 分叉点 | 表达分支关系 | 误认为分叉年代精确 |
| 语言名称 | 末端/枝条标签 | 识别对象 | 标签密集时易混淆 |
| 共同来源 | 根部或主干 | 建立共同祖系概念 | 理论模型不等于直接观测事实 |

## 6. 信息架构与叙事

信息架构由共同来源、主要分支、次级分支和具体语言标签构成。典型阅读路径是从根部开始，沿分支向末端追踪，再横向比较同一层级的不同分支。

其叙事是“由共同来源向多支分化”的结构叙事，而不是按事件逐年展开的时间线。

## 7. 优点与局限

**优点**
- 分支和包含关系直观，适合解释分类层级。
- 可把复杂亲缘假设压缩为可浏览的拓扑结构。
- 支持从整体到局部的逐级阅读。

**局限**
- 树形图容易让人误以为所有关系都严格树状；实际语言接触、借词和混合现象可能形成网络关系。
- 图面分叉不能自动证明历史因果。
- 施莱歇尔模型属于特定历史阶段的语言学理论，不能不加说明地当作现代语言学共识。
- 若无比例尺，枝长和角度不能当作定量时间或距离。

## 8. 对异宠项目的迁移

可用树状结构解释“动物大类—目/科—具体类群”的分类层级，但必须采用可靠且一致的分类依据。若物种之间存在交叉属性（例如栖息环境、饲养难度、法规风险），这些关系不宜强行塞进单棵树，可另用标签或关系网络表达。SIM数据的饲养记录不能直接证明物种分类关系。

## 9. 案例结论

**正式判型：层级型；辅助标签：谱系树、分类树、分支关系图。** 该案例展示了如何用树的拓扑结构表达上位来源与下位分支，同时也提醒设计者：树形图表达的是模型化关系，不应把图面几何距离解释成未经定义的数值。

## 10. 参考文献

1. Indiana University Press, *Graphic Representation of Models in Linguistic Theory: One—Tree diagrams*.
2. *Depicting the Tree of Life: The Philosophical and Historical Roots of Evolutionary Tree Diagrams*, Springer, Figure 11.
3. University of Texas, *A Reader in Nineteenth Century Historical Indo-European Linguistics: August Schleicher*.
4. Priestly, T. M. S. (1975). “Schleicher, Čelakovský, and the Family-Tree Diagram.” *Historiographia Linguistica*, 2(3), 299–333.

---
**证据边界：** 本档案以学术文献展示的施莱歇尔谱系树及其历史讨论为依据。未将谱系关系当作无争议的现代语言学事实，也未转录未经逐项核对的原始数据。
