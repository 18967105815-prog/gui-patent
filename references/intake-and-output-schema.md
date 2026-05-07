# Intake And Output Schema

用这个参考文件把零散案件材料整理成结构化输入，供 `scripts/build-case-packet.ps1` 生成**最终 Word 成稿前的 markdown 预填包**。

注意：  
这个脚本不是主工作流本身，也不替代最终 Word 导出；它只是把字段、状态图和正文草稿素材先整理好，并产出供人工复核或主 skill 继续使用的 markdown 预填包。

## Recommended JSON Shape

```json
{
  "date": "2026年4月30日",
  "patent_type": "GUI外观设计专利",
  "domain": "软件界面外观设计",
  "product_name": "电子设备的广告智能投放图形用户界面",
  "product_name_candidates": [
    "电子设备的广告智能投放图形用户界面"
  ],
  "applicant": "",
  "inventor": "曹振",
  "id_card": "待补充",
  "phone": "18967105815",
  "email": "example@example.com",
  "carrier_product": "PC端、平板电脑",
  "filing_goal": "帮助广告主进行广告智能投放分析",
  "core_novelty": [
    "顶部问答区域与中部图表区域的组合布局",
    "下钻分析与报表状态的多状态界面呈现"
  ],
  "single_state_images_ready": true,
  "interaction_summary": "用户按照状态图顺序在各界面之间进行操作和跳转，完成从首页分析到下钻决策的连续交互流程。",
  "interface_states": [
    {
      "name": "AI投放工作台首页",
      "description": "页面上部显示问候信息和提示语，中部显示图表和摘要区域，下部显示建议卡片和输入区域。",
      "image_path": "01-homepage.jpg"
    },
    {
      "name": "Asset Details下拉选择状态",
      "description": "用户点击Asset Details后展开下拉菜单，菜单中显示多个资产名称供选择。",
      "image_path": "02-asset-details.jpg"
    }
  ]
}
```

## Minimum Required Fields

这些字段缺失时，脚本生成的预填包只能作为半成品：

- `carrier_product`
- `interface_states`

## Useful Optional Fields

这些字段建议提供，便于直接落标准模板：

- `date`
- `patent_type`
- `domain`
- `product_name`
- `applicant`
- `inventor`
- `id_card`
- `phone`
- `email`
- `filing_goal`
- `core_novelty`
- `interaction_summary`
- `single_state_images_ready`
- `interface_states[].description`
- `interface_states[].image_path`

## Output Sections

脚本默认输出这些板块：

- 标准模板字段
- 单张状态图检查
- 成稿前检查
- 摘要草稿
- 各界面状态说明草稿
- 交互说明草稿

不再默认输出：

- 案件摘要
- 申请策略建议
- 视图计划
- 风险与待确认事项

## Usage

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\scripts\build-case-packet.ps1 -InputPath .\case.json -OutputPath .\word-prep.md
```

如果 `-OutputPath` 省略，脚本会在输入文件同目录生成同名 `.word-prep.md` 文件。  
如果误传入 `.docx` 输出路径，脚本会自动改写为 `.md`，因为最终 Word 仍应由主 skill 按标准模板导出。
