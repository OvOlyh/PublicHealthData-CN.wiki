<html>
<body>
<!--StartFragment--><h1><span>Medicare Data</span></h1>

## 1. 基本信息

- 英文名称：Medicare Data
- 中文名称：美国联邦医疗保险相关数据
- 所属分类：卫生服务
- 数据管理机构：美国医疗保险和医疗补助服务中心（Centers for Medicare & Medicaid Services，CMS）
- 资源类型：医疗保险参保、医疗服务利用、医疗费用支付及处方药相关公开数据
- 官方数据入口：[CMS Data](https://data.cms.gov/)
- Medicare 统计数据：[CMS Program Statistics](https://data.cms.gov/collection/cms-program-statistics)
- 医疗服务提供者数据：[CMS Provider Data Catalog](https://data.cms.gov/provider-data/)
- 主要服务对象：公共卫生研究人员、卫生服务研究人员、卫生政策制定者及医疗管理人员

说明：本页面仅介绍 Medicare（美国联邦医疗保险）相关数据，不涵盖 CMS 管理的全部开放数据资源。CMS Data 是官方数据发布平台，Medicare 是本页面关注的具体医疗保障项目。

## 2. 资源概述

Medicare 是美国联邦政府管理的医疗保险项目，主要面向 65 岁及以上人群，以及符合条件的部分年轻残障人士和特定疾病患者。该项目由美国医疗保险和医疗补助服务中心（CMS）负责管理。

Medicare 主要包括以下几个部分：

- **Medicare Part A（Hospital Insurance）**：医院保险，主要涉及住院治疗、专业护理机构护理、临终关怀及部分家庭医疗服务。
- **Medicare Part B（Medical Insurance）**：医疗保险，主要涉及医生服务、门诊医疗、预防性服务及部分医疗设备。
- **Medicare Part C（Medicare Advantage）**：由经 CMS 批准的私人保险计划提供 Medicare 福利，通常整合 Part A 和 Part B 的保障内容，部分计划还包含 Part D 药品保障。
- **Medicare Part D（Prescription Drug Coverage）**：处方药保险，主要用于覆盖符合条件的处方药费用。

CMS 通过官方网站发布 Medicare 相关的统计数据、医疗服务提供者信息、医疗服务利用与支付数据、处方药数据及部分公开理赔数据。

这些数据可用于分析 Medicare 参保人群特征、医疗服务利用情况、医疗费用支出、处方药使用及不同地区医疗服务资源分布等问题。

需要注意，Medicare Data 并不是一个统一的患者级电子病历数据库。不同公开数据集在研究对象、数据粒度、统计口径及隐私保护处理方面存在差异，部分数据为汇总统计或去标识化数据。

## 3. 数据内容与结构

- 主要数据主题：Medicare 参保情况、医疗服务提供者、医疗服务利用、医疗费用支付、处方药使用及 Medicare 相关理赔数据。
- 覆盖范围：主要涉及美国 Medicare 项目，具体覆盖 Original Medicare、Medicare Advantage 和 Part D 等不同项目，取决于具体数据集。
- 时间范围：不同数据集的统计年份和更新频率不同，部分数据按月更新，部分按年度发布。
- 数据粒度：包括参保人群汇总统计、医疗服务提供者、医疗机构、地理区域及去标识化理赔记录等不同层级。
- 可用数据形式：包括 CSV、Excel、ZIP、PDF 及部分数据集支持的 API，具体以数据集页面为准。

### 主要数据主题

| 数据主题 | 主要内容 |
|---|---|
| Medicare Enrollment | Medicare 总参保人数、Original Medicare 和 Medicare Advantage 参保情况、新参保人数及地区分布 |
| Medicare Providers | 接受 Medicare 的医生、其他医疗服务提供者及医疗机构相关信息 |
| Medicare Use and Payment | Medicare Part A、Part B 医疗服务利用、医疗费用及项目支付情况 |
| Medicare Advantage | Medicare Advantage 参保、计划、服务利用及相关统计信息 |
| Medicare Part D | 处方药使用、处方数量、药品费用、处方医师及药品相关信息 |
| Medicare Claims | Medicare 相关公开理赔数据，包括符合公开发布条件的去标识化理赔信息 |
| Medicare Beneficiary Characteristics | Medicare 受益人的人口学特征、健康状况、医疗服务使用及相关调查统计 |

### 常见数据字段

不同 Medicare 数据集的字段结构并不统一，以下为部分数据集中可能出现的字段示例：

| 字段 | 含义 |
|---|---|
| 'NPI' | National Provider Identifier，医疗服务提供者国家识别编号 |
| 'Provider Name' | 医疗服务提供者名称 |
| 'Provider Type' | 医疗服务提供者类型 |
| 'State' | 所属州 |
| 'ZIP Code' | 邮政编码 |
| 'HCPCS Code' | 医疗服务项目及操作编码 |
| 'Service Count' | 医疗服务数量，具体定义依数据集而定 |
| 'Medicare Payment' | Medicare 支付金额 |
| 'Beneficiary Count' | Medicare 受益人数，具体统计口径依数据集而定 |
| 'Prescription Drug Name' | 处方药名称 |
| 'Total Drug Cost' | 处方药总费用 |
| 'Year' | 数据对应的统计年份 |

说明：以上字段为不同 Medicare 数据集中的示例，并非所有数据集均包含这些字段。使用前应查看对应数据集的数据字典和变量说明。

## 4. 数据获取方式

- 是否可以直接在线浏览：可以。
- 是否支持下载：支持，具体取决于数据集。
- 是否支持 API：部分结构化数据集支持 API 获取。
- 是否需要注册或申请：公开数据通常可以直接访问和下载；部分详细 Medicare 理赔研究数据需要通过指定渠道申请。

### 获取路径一：通过 CMS Data 查询 Medicare 数据

1. 进入 [CMS Data 官方网站](https://data.cms.gov/)。
2. 在搜索框中输入 Medicare 或具体数据主题，例如 Medicare Enrollment、Medicare Provider、Medicare Part D。
3. 根据研究需求选择对应的 Medicare 数据集。
4. 进入数据集详情页面，查看数据集介绍、统计年份、更新时间及数据字典。
5. 根据需要查看数据表或使用页面提供的下载功能。
6. 下载所需数据，并记录数据集名称、获取日期和统计年份。

### 获取路径二：通过 [CMS Program Statistics](https://data.cms.gov/collection/cms-program-statistics) 获取统计数据

1. 进入 [CMS Program Statistics](https://data.cms.gov/collection/cms-program-statistics)。
2. 根据研究需求选择以下类别：
   - Medicare Enrollment
   - Medicare Providers
   - Medicare Use and Payment
3. 选择相应的统计报告，例如 Medicare Total Enrollment、Original Medicare Enrollment 或 Medicare Part D。
4. 查看统计表及对应的方法说明。
5. 使用页面提供的下载功能获取报告文件。

注意：CMS Program Statistics 中的部分报告以统计表形式发布，并非所有报告都支持机器可读格式或 API 查询，应以具体页面说明为准。

### 获取路径三：通过 Provider Data Catalog 查询 Medicare 医疗服务提供者数据

1. 进入 [CMS Provider Data Catalog](https://data.cms.gov/provider-data/)。
2. 根据研究需求检索与 Medicare 相关的医疗服务提供者或医疗机构数据。
3. 选择相应数据集，查看数据说明和变量信息。
4. 下载数据文件，获取医疗服务提供者相关信息。
5. 核对数据集是否明确涉及 Medicare 项目，避免将其他非 Medicare 专项数据混入分析。

### 获取路径四：通过 Medicare Claims Public Use Files 获取公开理赔数据

1. 进入 [CMS Medicare Claims Public Use Files 相关说明](https://www.hhs.gov/guidance/document/basic-stand-alone-bsa-medicare-claims-public-use-files-pufs)。
2. 根据研究需求选择相应的 Medicare 理赔公开数据文件。
3. 查看对应的数据文件说明、变量定义和使用限制。
4. 下载符合公开使用条件的去标识化数据文件。
5. 根据数据说明进行后续数据整理和研究分析。

注意：公开理赔文件经过隐私保护处理，不等同于完整的 Medicare 患者理赔数据库。需要详细患者级理赔数据的研究，应了解 CMS 对研究数据申请的相关要求。

## 5. 适用研究场景

1. **医疗保险参保情况研究：** 利用 Medicare 参保统计数据，分析不同地区、年龄群体及不同保险计划的参保情况和变化趋势。
2. **医疗服务利用研究：** 利用 Medicare Part A、Part B 及 Medicare Advantage 相关数据，分析住院、门诊、医生服务及其他医疗服务的利用情况。
3. **医疗费用与支付研究：** 利用 Medicare 医疗服务支付数据，分析不同医疗服务项目、医疗机构及地区之间的费用差异。
4. **处方药使用研究：** 利用 Medicare Part D 相关数据，分析处方药使用情况、药品费用及不同地区的处方药利用差异。
5. **医疗服务资源分布研究：** 利用 Medicare 医疗服务提供者数据，分析不同地区接受 Medicare 的医疗服务提供者和医疗机构分布情况。
6. **医疗保障政策研究：** 利用 Medicare 参保、医疗服务利用及费用支付数据，研究 Medicare 相关医疗保障政策及其与医疗服务利用之间的关系。

## 6. 使用注意事项

- Medicare Data 涉及多个不同数据集，使用前应明确研究对象和数据所属项目，不能将所有 CMS 开放数据都视为 Medicare 数据。
- Medicare Part A、Part B、Part C 和 Part D 的保障范围不同，开展研究时应明确具体涉及的保险部分。
- Original Medicare 与 Medicare Advantage 在医疗服务支付方式、数据收集及统计口径方面存在差异，不宜未经处理直接合并比较。
- Medicare 参保人数、医疗服务利用人数和医疗服务提供者数量属于不同统计单位，应注意区分。
- 医疗服务收费金额、允许支付金额和 Medicare 实际支付金额并不相同，使用费用数据时应核对字段定义。
- Medicare Part D 相关处方药数据可能涉及处方数量、药品费用及处方医师等不同统计维度，不能直接等同于患者实际服药情况。
- 部分公开数据经过汇总或去标识化处理，不包含完整患者个人身份及全部诊疗记录。
- Medicare Claims Public Use Files 与完整 Medicare Claims 数据在数据粒度和变量完整性方面存在差异，不能将公开文件视为完整理赔数据库。
- 不同数据集的统计年份、更新频率和数据覆盖范围可能不同，开展时间趋势研究时应注意数据版本。
- NPI 是医疗服务提供者识别编号，不是患者个人识别编号。
- 使用数据时应查阅对应的数据字典、统计方法和数据使用说明，避免因统计口径不同产生错误解释。

## 7. 资源评价

- 优势：数据来源于美国联邦医疗保险管理机构 CMS，具有较高的官方权威性；涉及 Medicare 参保、医疗服务利用、费用支付、医疗服务提供者及处方药等多个方面；部分数据支持在线查询、文件下载及 API 获取，适合开展医疗保障和卫生服务研究。
- 局限：不同数据集的统计口径、覆盖范围和更新频率存在差异；部分公开数据以汇总统计或去标识化形式发布，无法提供完整患者级临床信息；Original Medicare、Medicare Advantage 和 Part D 等数据的覆盖范围不同，需要根据研究目的选择。
- 推荐使用人群：公共卫生研究人员、卫生服务研究人员、卫生政策研究人员、医疗管理人员及关注美国 Medicare 医疗保障项目的研究人员。

## 8. 知识维护记录

- 页面创建者：待填写
- 审核者：待安排
- 创建日期：待填写
- 最近核验日期：2026年11月30日
- 最近修改内容：根据页面范围核查意见，将资源范围限定为 Medicare 相关数据，调整基本信息、资源概述、数据主题及数据获取方式，删除非 Medicare 专项数据内容。
- 相关 Issue：[GitHub Issue #2](https://github.com/OvOlyh/PublicHealthData-CN/issues/2)]

## 9. 参考来源

- [CMS Data 官方数据门户](https://data.cms.gov/)
- [CMS Program Statistics（Medicare 统计数据）](https://data.cms.gov/collection/cms-program-statistics)
- [CMS Provider Data Catalog（医疗服务提供者数据）](https://data.cms.gov/provider-data/)
- [CMS Medicare Advantage / Part D Contract and Enrollment Data](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-advantagepart-d-contract-and-enrollment-data)
- [Medicare Part D Prescribers](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers)
- [CMS Medicare Claims Public Use Files（HHS 官方说明）](https://www.hhs.gov/guidance/document/basic-stand-alone-bsa-medicare-claims-public-use-files-pufs)
- [CMS Data API Documentation](https://data.cms.gov/api-docs)
- [CMS Data Available to Everyone](https://www.cms.gov/data-research/cms-data/data-available-everyone)