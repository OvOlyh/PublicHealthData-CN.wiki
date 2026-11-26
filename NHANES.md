# NHANES（美国国家健康与营养调查）

## 1. 基本信息

- 英文名称：National Health and Nutrition Examination Survey（NHANES）
- 中文名称：美国国家健康与营养调查
- 负责机构：美国疾病控制与预防中心（CDC）下属的国家健康统计中心（NCHS）
- 资源类型：全国性健康与营养调查项目
- 官方网站：https://www.cdc.gov/nchs/nhanes/
- 主要服务对象：公共卫生研究人员、政策制定者及相关专业学生等

## 2. 资源简介

NHANES 用于了解美国成人和儿童的健康与营养状况。调查结合健康及饮食访谈、体格检查和实验室检测，收集疾病、营养摄入、身体测量及相关社会经济信息，为公共卫生研究、政策制定和健康项目提供依据。

## 3. 数据内容与结构

### 主要数据分类

| 数据分类 | 英文名称 | 主要内容 |
|---|---|---|
| 人口统计数据 | Demographics | 人口及社会经济特征、样本权重等 |
| 膳食数据 | Dietary | 食物、营养素及补充剂摄入等 |
| 体格检查数据 | Examination | 身体测量及健康检查等 |
| 实验室数据 | Laboratory | 生物样本检测结果等 |
| 问卷数据 | Questionnaire | 健康状况及相关行为等 |

### 调查覆盖范围

连续 NHANES 的目标人群为美国非机构居住的平民人口（U.S. civilian noninstitutionalized population），涵盖成人和儿童。具体数据文件和变量的适用人群、年龄范围，应以相应代码本为准。

### 时间范围与配套文档

数据目录按调查时期组织，不同发布时期的时间跨度可能不同。

配套资料包括数据说明、代码本、问卷、实验室方法、操作手册及分析指南。

## 4. 数据获取方式

- 公开数据：可通过官方目录访问数据文件及相关文档。
- 获取路径：进入数据目录，选择调查时期，再选择数据分类，分别访问说明文档和数据文件。
- 文件示例：2021年8月至2023年8月的人口统计文件 DEMO_L 提供 HTML 说明文档及 XPT 格式数据文件，页面标注发布日期为2024年9月。
- 受限数据：需通过 NCHS 研究数据中心（RDC）的申请流程获取，并涉及费用，不能直接按公开文件下载。
- 注册要求：本次浏览公开目录与说明文档未遇到注册要求，未实际测试数据文件下载。

DEMO_L 包含该时期全部调查参与者的人口统计信息及样本权重，但不同变量的适用年龄范围可能不同。XPT 是统计数据文件格式，使用时通常需要相应的数据分析工具。

## 5. 适用研究场景

1. 结合身体测量与人口统计信息，研究不同年龄群体的肥胖状况。
2. 结合膳食与实验室数据，研究营养摄入与健康指标之间的关联。

具体研究应先确认所需变量是否存在、适用样本是否一致，以及相关分析方法是否合适。

## 6. 使用注意事项

- 区分调查时期与文件发布日期，例如2021—2023年调查数据的文件可能在2024年发布。
- 查阅代码本，确认变量定义、编码、适用年龄及缺失值说明。
- 分析时应依据官方指南使用适当样本权重，并考虑复杂抽样设计。
- 2021年8月至2023年8月调查更新了样本设计，并调整了部分问卷及检查程序，跨时期比较前需查阅分析指南。
- 部分信息属于受限数据，应遵守相应申请及访问条件。

### 数据使用条件

使用 NCHS 公开数据即表示同意其数据用户协议。用户必须：

1. 仅将数据用于统计分析和统计报告。
2. 不得尝试识别数据中的参与者或机构身份。
3. 不得将数据与其他含有个人身份识别信息的数据进行关联。
4. 不得开展针对其保密处理措施的评估或重新识别方法研究。

公开数据的使用应遵守 NCHS 官方数据用户协议。

## 7. 资源评价

- 优势：结合访谈、体格检查和实验室检测，数据类型丰富，配套说明文档较完整，可支持多方面的人群健康与营养研究。
- 局限：分析需要理解复杂抽样设计；不同调查时期的方法与变量可能变化，部分信息存在访问限制。
- 推荐使用人群：公共卫生、营养学、流行病学及相关领域的学生和研究人员。

### 相关资源与选用建议

本资源适合研究美国人群的健康与营养状况，分析时需考虑调查设计。若需全球儿童健康指标，可查看 [UNICEF Data](https://github.com/OvOlyh/PublicHealthData-CN/wiki/UNICEF%E2%80%90Data)；若需查找其他来源的健康数据，可查看 [HealthData.gov](https://github.com/OvOlyh/PublicHealthData-CN/wiki/HealthData%E2%80%90gov)。

## 8. 知识维护记录

- 页面创建者：OctopusKiss
- 审核者：Isma
- 创建日期：2026年11月17日
- 最近核验日期：2026年11月26日
- 修改内容：页面链接跳转。
- 相关 Issue：见[Issue](https://github.com/OvOlyh/PublicHealthData-CN/issues/1#issue-6617885104)

## 9. 参考来源

- [NHANES 官方网站](https://www.cdc.gov/nchs/nhanes/)
- [调查参与者介绍](https://www.cdc.gov/nchs/nhanes/about/who-participates.html)
- [数据及文档目录](https://wwwn.cdc.gov/nchs/nhanes/Default.aspx)
- [2021年8月至2023年8月调查数据入口](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?Cycle=2021-2023)
- [2021—2023年人口统计数据目录](https://wwwn.cdc.gov/nchs/nhanes/search/datapage.aspx?Component=Demographics&Cycle=2021-2023)
- [DEMO_L 数据说明与代码本](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DEMO_L.htm)
- [NCHS 数据用户协议](https://www.cdc.gov/nchs/policy/data-user-agreement.html)
- [NHANES 受限数据说明](https://www.cdc.gov/rdc/restricted-nchs-variables/nhanes.html)

---

[返回人群健康专题导航](https://github.com/OvOlyh/PublicHealthData-CN/wiki/Population%E2%80%90Health%E2%80%90Data)