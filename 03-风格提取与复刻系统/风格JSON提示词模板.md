# 风格 JSON 提示词模板

先分析具体参考作品，再填入 style_locked。空值不是既定风格特征。

```json
{
  "purpose": "recreate visual style while adapting to a new theme",
  "style_locked": {
    "composition": null,
    "graphic_language": null,
    "symbol_system": null,
    "palette": null,
    "typography": null,
    "chart_expression": null,
    "spatial_system": null,
    "texture_material": null,
    "visual_narrative": null,
    "gestalt_principles": null,
    "constraints": []
  },
  "theme_variables": {
    "topic": "replaceable theme",
    "dataset": [],
    "key_message": null,
    "objects": [],
    "labels": [],
    "charts": [],
    "annotations": []
  },
  "quality_checks": [
    "preserve locked style features",
    "keep data and labels legible",
    "do not invent unsupported data",
    "adapt layout only when content requires it",
    "test consistency across theme variations"
  ]
}
```

分析参考图后，稳定特征写入 style_locked；主题内容放入 theme_variables。避免把原作的主题对象误当风格固定元素。