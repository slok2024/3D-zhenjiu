# 数据来源与许可声明

本文件的代码部分采用 MIT 许可（见 `LICENSE`）。但 `铜人针灸-3D穴位学习.html` 内嵌了以下第三方的**数据**，各自遵循其原始许可。公开发布或再分发时请保留本声明。

## 汇总

| 数据 | 来源 | 许可 | 说明 |
|---|---|---|---|
| 3D 人体模型 | BodyParts3D 4.0，经 [tcm-3d](https://github.com/JICio/tcm-3d) 简化 | **CC BY 4.0** | 需署名 "The Database Center for Life Science" |
| 经穴 3D 坐标 | tcm-3d `teaching-points.json` | **MIT** | |
| 奇穴 3D 坐标、国标编码 | [meridian-atlas](https://github.com/aisokua/meridian-atlas)（TPS 姿势配准后重投影到体表） | **AGPL-3.0** | 派生数据 |
| 穴位名称与定位 | GB/T 12346-2021《经穴名称与定位》 | 国标条款引用 | 事实性引用，不构成标准全文复制 |
| 现代主治 | 《Chinese Acupuncture and Moxibustion》1999（经 TARA 整理） | 关键词级摘录 | 仅摘录主治关键词并附页码 |
| 古籍原文 | [中医笈成](https://jicheng.tw) 整理本 | **CC0** | 6 部 52 卷 100.7 万字 |
| 治症配穴 | 《针灸大成》卷九「治症總要」 | 古籍原文（公有领域） | 149 条 |
| 现代临床指南 | Acu-EBG dataset（中国针灸学会《循证针灸临床实践指南》） | **AGPL-3.0** | 258 条 / 27 病种 |
| 十二经病候 | 《灵枢集注·经脉第十》 | 古籍原文（公有领域） | |
| 穴位别名 | 《针灸甲乙经》卷三 | 古籍原文（公有领域） | |
| 古籍刺灸法 | 《针灸甲乙经》卷三 | 古籍原文（公有领域） | |

## AGPL-3.0 相关说明

内嵌数据中包含两份以 **AGPL-3.0** 分发的来源：

1. **meridian-atlas** 派生的奇穴坐标与国标编码
2. **Acu-EBG dataset** 整理的《循证针灸临床实践指南》条目（258 条）

本项目的做法：

- 仅提取**事实**（病名、穴位组合、操作描述、疗程、推荐等级、结局指标），事实本身不受版权保护
- 内嵌数据与代码在同一个单文件中发布；如对外分发，请保留本声明，并注明上述数据按 AGPL-3.0 分发
- 原项目对 AGPL 数据的处理规则见 <https://github.com/DSXiangLi/tongren-acupuncture-mcp> 的 `data/AGPL-NOTICE.md`

## 3D 模型署名要求

BodyParts3D 4.0 采用 CC BY 4.0，再分发时需保留以下署名：

> "The Database Center for Life Science" — BodyParts3D 4.0 (CC BY 4.0), simplified via tcm-3d

## 使用声明

本项目面向**针灸学习与教学**，内容整理自教材、标准与古籍，**不构成医疗建议**，不能替代执业医师的诊断与治疗。
