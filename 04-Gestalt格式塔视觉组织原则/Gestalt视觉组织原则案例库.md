# Gestalt 视觉组织原则案例库（18 个案例）

> 每条原则包含两个实践案例。案例分为真实设计应用/经典视觉示例与信息图/界面设计中的可复用场景。分析重点不是仅贴标签，而是说明该组织线索如何改变感知、何时有用、何时可能误导。九原则列表为工作性集合，学界与设计资料的分项数不完全一致。

## 1. 邻近律 Proximity

### G-01a｜同组图表 + 图例就近放置
- **情境**：信息图里每个小图下紧贴标题、数值和解释；图与图之间留更大的空隙。
- **组织作用**：空间距离让读者无需线条连接就能识别图与注释的对应关系。
- **应用**：组内间距小于组间间距；同一条目字段靠近对象。
- **风险**：页面紧凑导致跨组元素靠得太近，会破坏分组。

### G-01b｜列表/菜单项分组
- **情境**：设置界面将“账号”相关选项放在一组，“隐私”放另一组，中间用明显空白或分隔。
- **组织作用**：用户把相邻选项看作同一任务类别。
- **应用**：短列表分组、目录索引、卡片字段。
- **风险**：仅靠间距区分不够时，加入标题、边界或色彩辅助。

## 2. 相似律 Similarity

### G-02a｜同类数据点用同一颜色/形状
- **情境**：散点图中同一类别使用相同点形/色，不同类别另编码。
- **组织作用**：读者通过视觉相似性迅速聚类并比较。
- **应用**：图例与数据点一致，类别编码跨模块保持稳定。
- **风险**：颜色太多、色差不足或形状复用导致类别混淆。

### G-02b｜统一样式的图标目录
- **情境**：一组公共服务、物种或产品图标统一线宽、角度、尺度和细节层级。
- **组织作用**：一致的外观让读者将图标理解为同一集合，同时辨认内部差异。
- **应用**：图标系统、信息卡、图例。
- **风险**：为统一风格过度简化会削弱对象识别。

## 3. 闭合律 Closure

### G-03a｜WWF 熊猫标志
- **来源**：[Interaction Design Foundation Gestalt guide](https://ixdf.org/literature/topics/gestalt-principles?ep=ug0)
- **组织作用**：不完整的黑白形块被感知为熊猫完整形态；视觉系统主动补全缺失轮廓。
- **应用**：图标、标志、简化插画、有限线条图。
- **风险**：轮廓提示不足、对象不熟悉时闭合不一定成功。

### G-03b｜IBM 条纹标志
- **来源**：[Interaction Design Foundation Gestalt guide](https://ixdf.org/literature/topics/gestalt-principles?ep=ug0)
- **组织作用**：断续水平线被整合为字母整体，读者通过闭合与连续性识别字形。
- **应用**：图形文字、简化符号、遮挡式标志。
- **风险**：缩小、低对比或线条过少时，识别速度下降。

## 4. 连续律 Continuity / Good Continuation

### G-04a｜折线图的视线追踪
- **情境**：连续连接的数据点形成一条趋势线；即使与辅助线/标记交叉，视线仍沿原趋势延续。
- **组织作用**：平滑方向与连接关系引导阅读路径。
- **应用**：时间序列、流程、路径图。
- **风险**：连线可能暗示中间值连续或数据有因果；离散数据应谨慎连接。

### G-04b｜道路/线路图的弯曲路径
- **来源**：可参照 [Gestalt image-map examples in TUM thesis](https://mediatum.ub.tum.de/doc/1198079/1198079.pdf)
- **组织作用**：道路或路径在遮挡、交叉后仍被看作连续线路。
- **应用**：地理线路、时间轴、Sankey/流向、阅读导线。
- **风险**：路径交叉时连续性会使错误线路被读成同一条；交叉点需区分。

## 5. 图底关系 Figure–Ground

### G-05a｜Rubin Vase（鲁宾花瓶/双人侧脸）
- **来源**：[Figma Gestalt principles](https://www.figma.com/resource-library/gestalt-principles/)
- **组织作用**：同一形状可在白色花瓶与黑色侧脸之间切换；背景/主体身份取决于注意焦点。
- **应用**：负空间标志、双重含义图形、主视觉强调。
- **风险**：多义图形可能令人惊艳但不适合需要快速、唯一识别的指引。

### G-05b｜照片上的文字加暗色遮罩
- **来源**：[UX360 Gestalt guide](https://ux360.design/gestalt-principles-design/)
- **组织作用**：暗色遮罩将文字从复杂照片背景中分离，建立前景与背景层次。
- **应用**：图像信息图、标题叠图、海报。
- **风险**：遮罩/文字对比不足或遮挡照片关键信息，都会降低可读性。

## 6. 共同命运律 Common Fate

### G-06a｜动画流程中的同步移动节点
- **情境**：流程图里一组节点沿同方向移动或同时高亮，另一组静止。
- **组织作用**：同步变化被感知为一个群组或共同阶段。
- **应用**：动态数据故事、交互图表、步骤演示。
- **风险**：运动过多造成分心；动态分组必须代表真实关系，避免无意义动画。

### G-06b｜流向图/迁移地图中的同向粒子
- **情境**：地图上粒子沿同一路线方向移动，表示交通、迁移或流量方向。
- **组织作用**：共同方向与速度形成群组感，流向比静态箭头更直观。
- **应用**：风场、航线、物流、迁移流。
- **风险**：方向/数量/速度的编码需要明确；粒子密度不能被误当精确流量。

## 7. 对称与秩序 Symmetry & Order

### G-07a｜Target 标志
- **来源**：[Figma Gestalt principles](https://www.figma.com/resource-library/gestalt-principles/)
- **组织作用**：同心圆的对称、重复和秩序形成稳定、易识别的整体。
- **应用**：中心焦点、径向图、徽章与信息层级。
- **风险**：对称可稳定但不自动产生优先级；重点仍需尺寸/颜色/位置引导。

### G-07b｜规则网格目录/小 multiples
- **情境**：对象图或小图表按一致网格排列，模块尺寸、对齐、间距统一。
- **组织作用**：秩序降低寻找成本，读者更容易比较内容而非重新理解布局。
- **应用**：编目型信息图、统计小 multiples、图标表。
- **风险**：过度规整使所有内容权重相同；可用有限破格突出主项。

## 8. 共同区域律 Common Region

### G-08a｜卡片/面板式信息分区
- **来源**：[Interaction Design Foundation Gestalt guide](https://ixdf.org/literature/topics/gestalt-principles?ep=ug0)
- **组织作用**：同一边框/背景内的标题、图、按钮被感知为一个模块。
- **应用**：仪表盘、信息卡、图文条目。
- **风险**：过多边框与卡片会让画面碎片化；留白和弱边界可能更优。

### G-08b｜分组统计图背景区域
- **来源**：可参照 [Gestalt design examples in Figma](https://www.figma.com/resource-library/gestalt-principles/)
- **组织作用**：同一淡色背景区域把多个数据点、标签或图表归为主题组。
- **应用**：比较模块、分区图表、章节分组。
- **风险**：背景色区域边界与数据色彩冲突；不要让分组背景被误读为量值编码。

## 9. 简洁/良好形态 Prägnanz

### G-09a｜奥运五环
- **来源**：[Figma Gestalt principles](https://www.figma.com/resource-library/gestalt-principles/)
- **组织作用**：复杂交叠曲线被感知为简洁、稳定的圆环系统，而不是无规则线段集合。
- **应用**：品牌符号、关系图、复杂形状简化。
- **风险**：过度简化会丢失类别或结构信息；简洁应建立在可识别与准确上。

### G-09b｜简化公共图标/ pictogram
- **情境**：将对象轮廓简化为少量几何特征，使其在小尺寸、远距离、快速浏览下可辨认。
- **组织作用**：减少视觉复杂度，读者倾向选择最简洁可解释的形态。
- **应用**：图标系统、ISOTYPE、地图符号、信息指示。
- **风险**：符号过度抽象或相互相似，可能让类别混淆；需进行识别测试。

## 复合原则观察
一个优秀的信息图通常不是只应用一条 Gestalt 原则：
- **邻近 + 共同区域**：加强分组。
- **相似 + 秩序**：建立分类与目录。
- **连续 + 共同命运**：引导阅读路径与流向。
- **图底 + 简洁**：突出主要数据并减少噪声。
- **闭合 + 相似**：简化重复符号、图形文字。

## 参考来源
- [Figma—Gestalt principles](https://www.figma.com/resource-library/gestalt-principles/)
- [Interaction Design Foundation—Gestalt Principles](https://ixdf.org/literature/topics/gestalt-principles?ep=ug0)
- [UX360—11 Gestalt Principles with examples](https://ux360.design/gestalt-principles-design/)
- [Gestalt Principles interactive guide](https://www.gestaltprinciples.com/)
- [TUM—Image Map Perception thesis (Gestalt laws and aerial examples)](https://mediatum.ub.tum.de/doc/1198079/1198079.pdf)
- [Johns Hopkins Library—Effective Data Visualizations](https://dataservices.library.jhu.edu/wp-content/uploads/sites/41/2024/03/DesigningEffectiveDataVisualizations.pdf)
