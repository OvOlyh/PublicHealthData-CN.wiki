<html>
<body>
<!--StartFragment--><h1><span>Medicare Data</span></h1>

## 1. 基本信息

- 英文名称：Centers for Medicare & Medicaid Services Data（CMS Data）
- 中文名称：美国医疗保险和医疗补助服务中心开放数据
- 所属分类：卫生服务
- 来源机构：美国医疗保险和医疗补助服务中心（Centers for Medicare & Medicaid Services，CMS）
- 资源类型：美国医疗保障、医疗服务利用及医疗卫生资源开放数据平台
- 官方网站：[CMS Data](https://data.cms.gov/)
- 医疗服务提供者数据平台：[Provider Data Catalog](https://data.cms.gov/provider-data/)
- 官方开发者平台：[CMS Developer Tools](https://developer.cms.gov/)
- 主要服务对象：公共卫生研究人员、卫生政策制定者、卫生服务研究人员、医疗管理人员及需要开展美国医疗保障数据分析的用户

## 2. 资源概述

Medicare Data 主要指美国医疗保险和医疗补助服务中心（CMS）发布的 Medicare 相关公开数据资源。CMS 是美国联邦卫生与公众服务部（HHS）下属机构，负责管理 Medicare、Medicaid 等医疗保障项目。

CMS Data 是其主要开放数据平台，提供与 Medicare Fee-for-Service、特殊医疗保障项目及健康保险市场相关的数据。数据内容涉及医疗服务提供者、医疗服务项目、医疗服务利用、费用支付及医疗保障相关信息。

此外，CMS 还提供独立的 Provider Data Catalog，主要收录 Medicare 认证医疗机构及医疗服务提供者的相关数据，包括医院、护理院、医师和家庭医疗服务机构等。

需要注意，CMS Data 并不是单一的 Medicare 数据库，而是由多个数据集组成的开放数据平台。不同数据集的研究对象、统计层级、数据年份及字段结构可能不同。部分数据为去标识化公开数据或汇总统计数据，不能将其视为完整的 Medicare 参保人个体电子病历。

## 3. 数据内容与结构

- 主要数据主题：Medicare 参保及相关项目、医疗服务提供者、医疗服务利用、医疗费用与支付、处方药、医疗机构质量及医疗保障相关数据等。
- 覆盖范围：主要涉及美国 Medicare 项目及 CMS 管理的其他相关医疗保障项目，具体覆盖人群和地区因数据集而异。
- 时间范围：不同数据集的统计年份和更新频率不同，部分数据按月、季度或年度更新，具体以数据集发布信息为准。
- 数据粒度：包括医疗服务提供者、医疗机构、地理区域及汇总统计等不同层级；部分公开数据经过隐私保护处理。
- 可用数据形式：支持在线查询、交互式数据展示、文件下载及 API 获取，具体格式取决于数据集。

### 主要数据主题

| 数据主题 | 主要内容 |
|---|---|
| Medicare Fee-for-Service | Medicare 按服务付费项目相关数据，包括医疗服务提供者、服务项目及相关统计信息 |
| 医疗服务提供者（Providers） | 医师、非医师执业人员、医院及其他 Medicare 相关医疗服务提供者信息 |
| 医疗服务利用（Utilization） | 医疗服务项目、诊疗次数、服务数量及不同地区的医疗服务利用情况 |
| 医疗费用与支付（Payments） | 医疗服务收费、Medicare 支付金额及相关费用统计 |
| 处方药（Prescription Drugs） | Medicare Part D 处方药相关数据，包括处方医师及药品使用情况 |
| 医疗机构质量（Quality of Care） | Medicare 认证医院、护理院及其他医疗机构的质量评价指标 |
| 医疗保障项目（CMS Programs） | Medicare 及 CMS 管理的其他医疗保障项目相关数据 |
| 健康保险市场（Health Insurance Marketplace） | 符合条件的医疗保险计划及相关保险市场信息 |

### 常见数据字段

CMS Data 并不存在适用于所有数据集的统一字段结构，具体字段应以各数据集的数据字典为准。部分常见字段包括：

| 字段 | 含义 |
|---|---|
| `NPI` | `National Provider Identifier`，医疗服务提供者国家识别编号 |
| `Provider Name` | 医疗服务提供者名称 |
| `Provider Type` | 医疗服务提供者类型 |
| `State` | 所属州 |
| `ZIP Code` | 邮政编码 |
| `HCPCS Code` | 医疗服务项目及操作编码 |
| `Service Count` | 医疗服务数量，具体定义依数据集而定 |
| `Medicare Payment` | `Medicare` 支付金额，具体统计口径依数据集而定 |
| `Submitted Charges` | 医疗服务提供者提交的收费金额 |
| `Year` | 数据对应的统计年份 |

说明：以上为不同 CMS 数据集中可能出现的字段示例，并非所有数据集均包含这些字段。部分数据集还可能包含服务类别、医疗机构类型、患者数量及其他统计变量。

## 4. 数据获取方式

- 是否可以直接在线浏览：可以。
- 是否支持下载或结构化获取：支持数据文件下载及 API 获取，具体格式和接口因数据集而异。
- 是否需要注册或申请：公开数据通常可以直接访问和下载；API 的具体访问要求以对应数据集的接口说明为准。

**获取路径一：通过 [CMS Data](https://data.cms.gov/) 网页查询与下载**

1. 进入 [CMS Data](https://data.cms.gov/) 官方网站。
2. 在首页搜索框中输入关键词，例如 Medicare、Utilization、Payment 或 Provider。
3. 根据研究需求选择对应的数据集。
4. 进入数据集详情页面，查看数据集介绍、更新时间、数据字典及相关说明。
5. 点击数据表查看具体字段和数据内容。
6. 使用页面提供的下载功能获取数据文件，具体可用格式以数据集页面为准。
7. 下载后核对数据字典、统计口径和数据年份，确保符合研究需求。

**获取路径二：通过 Provider Data Catalog 查询**

1. 进入 [CMS Provider Data Catalog](https://data.cms.gov/provider-data/)。
2. 根据研究主题选择相应类别，例如 Hospitals、Nursing Homes 或 Physicians。
3. 检索需要的医疗机构或医疗服务提供者数据集。
4. 进入数据集详情页面，查看数据表、数据字典及 API 文档。
5. 根据需要下载 CSV 文件或使用对应 API 获取数据。

**获取路径三：通过 CMS Data API 获取数据**

1. 进入 [CMS Data API 官方文档](https://data.cms.gov/api-docs)。
2. 在 CMS Data 中检索需要的数据集，进入对应的数据集详情页面。
3. 点击 Access API，获取该数据集的唯一标识符（Dataset ID）。
4. 根据 API 文档构建数据请求地址。
5. 通过浏览器、Python 或其他编程工具发送请求，获取 JSON 格式的数据。
6. 根据数据集规模设置分页参数，保存数据并核对字段信息。

API 地址示例：

`https://data.cms.gov/data-api/v1/dataset/{dataset_id}/data`

其中，`{dataset_id}` 需要替换为实际数据集的唯一标识符。

例如，可以通过 `size` 和 `offset` 参数控制返回记录数量和分页位置。

官方 API 文档：[CMS Data API Documentation](https://data.cms.gov/api-docs)

## 5. 适用研究场景

1. **医疗服务利用研究：** 利用 Medicare 相关医疗服务利用数据，分析不同地区、医疗服务提供者及服务项目的利用情况，研究美国医疗服务供给与需求差异。
2. **医疗费用与支付研究：** 利用医疗服务收费和 Medicare 支付数据，比较不同医疗服务项目、医疗机构及服务提供者的费用差异。
3. **医疗服务提供者研究：** 利用 NPI、医疗服务提供者类型及地理位置等信息，分析美国医疗卫生资源分布和服务供给情况。
4. **医疗机构质量评价：** 利用 Provider Data Catalog 中医院、护理院及其他医疗机构的质量指标，比较不同医疗机构的服务质量。
5. **处方药使用研究：** 利用 Medicare Part D 相关数据，分析处方药使用、药品类别及处方医师相关情况。
6. **医疗保障政策研究：** 结合 Medicare 相关数据，研究医疗保障项目、医疗服务利用及支付政策之间的关系。

## 6. 使用注意事项

- CMS Data 包含多个不同类型的数据集，使用前应明确研究对象和具体数据集，不能将不同数据集直接视为同一数据来源。
- 不同数据集的统计单位可能不同，包括医疗服务提供者、医疗机构、地理区域及汇总统计数据，分析前应明确观察单位。
- Medicare Fee-for-Service 数据不能直接代表 Medicare Advantage 等其他医疗保障模式的全部服务利用情况。
- 医疗服务收费金额与 Medicare 实际支付金额并不相同，应根据具体字段定义区分 Submitted Charges、Allowed Amount 和 Medicare Payment。
- 部分数据经过隐私保护处理，例如对涉及较少受益人的统计信息进行抑制，因此公开数据可能无法提供完整的个体层面信息。
- 不同数据集的更新时间和统计年份可能存在差异，开展纵向比较时应注意数据版本和时间口径。
- NPI 是医疗服务提供者识别编号，不是患者个人识别编号，不能将其作为患者身份标识。
- 不同数据集的医疗服务编码和统计定义可能不同，使用 HCPCS 等编码时应核对对应的编码说明。
- CMS 公开数据不能直接替代 Medicare Claims 等完整医疗保险理赔数据，不能仅凭公开数据开展需要完整患者诊疗记录的临床研究。
- 使用 API 获取数据时，应记录数据集 ID、查询参数、获取日期和数据版本，以便后续复现。
- 开展研究或发表成果时，应注明 CMS 及具体数据集来源，并按照相关数据使用说明进行引用。

## 7. 资源评价

- 优势：数据来源于美国官方医疗保障管理机构，具有较高的权威性；涵盖医疗服务提供者、医疗服务利用、费用支付及医疗机构质量等多个方面；支持在线查询、数据下载及 API 获取，适合开展医疗服务和卫生政策相关研究。
- 局限：不同数据集的统计口径、覆盖范围和数据更新频率存在差异；部分公开数据经过隐私保护或汇总处理，缺乏完整患者级临床信息；Medicare 数据主要反映特定医疗保障项目，不能直接代表美国全部人口的医疗服务情况。
- 推荐使用人群：公共卫生研究人员、卫生服务研究人员、卫生政策研究人员、医疗管理人员及需要开展美国医疗保障与医疗服务利用研究的数据使用者。

### 相关资源与选用建议

若研究重点是国际卫生支出、医疗资源及卫生服务利用的跨国比较，可进一步查看 [OECD Health](https://github.com/OvOlyh/PublicHealthData-CN/wiki/OECD-Health)；若研究重点是全球人口、卫生筹资及卫生发展指标，可查看 [World Bank HNP](https://github.com/OvOlyh/PublicHealthData-CN/wiki/World-Bank-HNP)。

## 8. 知识维护记录

- 页面创建者：淡水鱼
- 审核者：OctopusKiss
- 创建日期：2026年11月26日
- 最近核验日期：2026年11月30日
- 最近修改内容：完成 CMS 官方开放数据门户、Provider Data Catalog 及 API 文档核查，整理数据主题、获取方式和使用说明。
- 相关 Issue：见[Issue](https://github.com/OvOlyh/PublicHealthData-CN/issues/2)

## 9. 参考来源

- [CMS Data 官方数据门户](https://data.cms.gov/)
- [CMS Data About 页面](https://data.cms.gov/about)
- [CMS Data API 官方文档](https://data.cms.gov/api-docs)
- [CMS Developer Tools - Data.CMS.gov](https://developer.cms.gov/data-cms)
- [CMS Provider Data Catalog](https://data.cms.gov/provider-data/)
- [Provider Data Catalog - About](https://data.cms.gov/provider-data/about)
- [CMS Data Available to Everyone](https://www.cms.gov/data-research/cms-data/data-available-everyone)
- [CMS Data FAQ](https://data.cms.gov/sites/default/files/2026-09/7959b87b-b862-40c2-9d8c-a1b12ec6c0a0/API%20FAQ%201_7.pdf)