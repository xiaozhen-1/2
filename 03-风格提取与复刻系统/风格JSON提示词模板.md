# 风格 JSON 提示词模板（13+N）

先观察具体参考作品，再填写 `style_locked`。空值表示尚未分析，不表示默认风格特征。必须将原作主题内容与可迁移的视觉形式分开。

## 标准 JSON 模板

```json
{
  "metadata": {
    "style_name": null,
    "mode": "style_extraction",
    "lock_strength": "balanced_clone",
    "reference_source": null,
    "evidence_status": "not_assessed"
  },
  "content_to_remove": {
    "specific_subjects": [],
    "objects": [],
    "scene_elements": [],
    "original_text": [],
    "original_data": []
  },
  "style_locked": {
    "01_style_identity_and_stance": null,
    "02_color_syntax": {
      "palette": null,
      "dominant_secondary_accent_ratio": null,
      "hue_shift": null,
      "saturation_value_range": null,
      "forbidden_colors": []
    },
    "03_lighting_logic": null,
    "04_composition_rules": {
      "visual_center": null,
      "grid": null,
      "viewpoint": null,
      "negative_space": null,
      "reading_path": null
    },
    "05_scale_relations": null,
    "06_form_and_line_quality": null,
    "07_edge_control": {
      "hard_edges": null,
      "soft_edges": null,
      "lost_edges": null
    },
    "08_finish_distribution": null,
    "09_material_and_texture": null,
    "10_subject_scene_rules": null,
    "11_information_density": null,
    "12_visual_anchor": null,
    "13_visual_tension": null,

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
  "extension_fields": {
    "14_layout_and_typography": null,
    "15_symbol_geometry": null,
    "16_negative_prompt_rules": [],
    "17_plus_experience_fields": {}
  },
  "adaptive_translation": {
    "target_category": null,
    "color_translation": null,
    "material_translation": null,
    "density_and_format_reflow": null,
    "focal_detail_shift": null
  },
  "theme_variables": {
    "topic": null,
    "key_message": null,
    "dataset": [],
    "objects": [],
    "labels": [],
    "charts": [],
    "annotations": [],
    "aspect_ratio": null,
    "required_text": []
  },
  "quality_checks": [
    "preserve the extracted style rules",
    "remove the original subject matter unless explicitly requested",
    "keep all data, scales, labels and chart geometry accurate",
    "keep text readable and avoid fabricated text or data",
    "adapt composition only when the new content requires it",
    "test consistency across at least two different themes before claiming cross-theme stability"
  ]
}
```

## 使用规则

1. 先填写 `content_to_remove`，列出原作中的具体对象、场景、文字和数据，防止主题污染。
2. 再填写 `style_locked` 的 13 个基础字段；没有图像证据的字段留空或标记待核。
3. 只有实际需要时才启用 `extension_fields`；扩展字段需在参数词典中登记。
4. 新主题内容写入 `theme_variables`，不得混入固定风格区。
5. 跨品类时填写 `adaptive_translation`，说明哪些风格规则保留、哪些构图规则需要适配。
6. 信息图/数据图任务中，任何风格调整都不得改变数据值、坐标尺度、比例关系、图例含义或文字可读性。

## 原有字段兼容说明

模板保留了旧版的 `composition`、`graphic_language`、`symbol_system`、`palette`、`typography`、`chart_expression`、`spatial_system`、`texture_material`、`visual_narrative`、`gestalt_principles` 和 `constraints` 字段。新旧字段用于映射和迁移；实际填表时避免重复记录相同信息。

## 输出版本

- 核心：中文 JSON、英文 JSON、中文自然语言提示词。
- 扩展：简洁中文提示词、完整英文自然语言提示词。
