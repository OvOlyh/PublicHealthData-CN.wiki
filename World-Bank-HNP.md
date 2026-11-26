<html>
<body>
<!--StartFragment--><h1><span>World Bank HNP</span></h1>

## 1. 基本信息

- 英文名称：Health, Nutrition and Population Statistics（HNP）
- 中文名称：世界银行卫生、营养与人口统计数据库
- 所属分类：卫生服务
- 来源机构：世界银行（World Bank）
- 资源类型：全球卫生、营养与人口统计数据平台
- 官方网站：[[World Bank HNP DataBank](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)]
- 主要服务对象：公共卫生研究人员、卫生政策制定者、人口学研究人员、学生及需要开展国际卫生统计分析的用户

## 2. 资源概述

World Bank HNP 是世界银行提供的卫生、营养与人口统计数据库，主要收录全球不同国家和地区的卫生、营养、人口及相关社会经济统计数据。

该数据库可通过国家、指标和年份等维度进行数据筛选与查询，适合分析不同国家和地区的人口变化、卫生发展水平、营养状况及医疗卫生相关指标，也可用于开展跨国卫生统计比较和长期趋势研究。

HNP 是综合性统计数据库，并非单一调查或患者级医疗数据库。其数据来自多个国际组织、国家统计机构及相关调查项目，不同指标的数据来源、统计方法、覆盖国家和可用年份可能存在差异，使用时应结合具体指标的元数据进行核查。

## 3. 数据内容与结构

- 主要数据主题：人口统计、出生与死亡、孕产妇及儿童健康、营养状况、生殖健康、传染病、免疫接种、卫生服务、卫生筹资及医疗资源等。
- 覆盖国家或地区：全球多个国家和地区，包括国家及部分地区汇总数据；具体覆盖范围随指标而异。
- 时间范围：不同指标的历史起始年份和最新年份不同。当前 DataBank 页面显示可选择 66 个年份，具体指标的实际可用年份需单独核查。
- 数据粒度：主要为国家或地区—年份层面的统计数据，部分指标可按性别、年龄及其他分类维度拆分；不是患者个体层面数据。
- 可用数据形式：DataBank 支持表格、图表和地图展示，并提供 Excel、CSV、Tabbed TXT 等下载格式；也可通过 World Bank Indicators API 获取结构化数据。

### 查询时常用字段

| 字段 | 含义 |
|---|---|
| `Country` | 国家或地区，用于确定统计对象 |
| `Series` | 统计指标，例如人口、死亡率及卫生相关指标 |
| `Year` | 数据对应的统计年份 |
| `Value` | 指标对应的统计数值 |
| `Indicator Code` | 指标代码，用于识别和调用具体指标 |
| `Unit` | 指标计量单位，具体以指标元数据为准 |
| `Source` / `Source Note` | 数据来源及相关说明，具体字段随数据接口而异 |

说明：DataBank 页面主要按照 Country、Series 和 Year 等维度组织数据；Value、Indicator Code、Unit 等字段主要用于理解数据内容及通过 API 获取指标时进行识别。不同获取方式下的字段名称和结构可能有所不同。

### 主要数据主题

| 数据主题 | 主要内容 |
|---|---|
| 人口统计（Population） | 总人口、人口增长、年龄结构及城乡人口等 |
| 出生与死亡（Birth and Mortality） | 出生率、死亡率、婴儿死亡率及儿童死亡率等 |
| 孕产妇与儿童健康（Maternal and Child Health） | 孕产妇健康、儿童健康及相关卫生服务指标 |
| 营养状况（Nutrition） | 儿童营养不良、生长发育及营养相关指标 |
| 生殖健康（Reproductive Health） | 生育率、避孕措施及生殖健康服务相关指标 |
| 传染病（Communicable Diseases） | 结核病、HIV/AIDS 及其他传染病相关指标 |
| 免疫接种（Immunization） | 儿童疫苗接种覆盖率等 |
| 卫生服务与资源（Health Services and Resources） | 医疗卫生服务、卫生人员及相关资源指标 |
| 卫生筹资（Health Expenditure and Financing） | 卫生支出及卫生筹资相关指标 |

注：以上为主要研究主题归类，并非 DataBank 页面固定的九个独立数据表。具体指标是否存在、数据覆盖范围及统计口径，应以实际检索结果为准。

## 4. 数据获取方式

- 是否可以直接在线浏览：可以。
- 是否支持下载或结构化获取：支持 Excel、CSV、Tabbed TXT 等格式下载，也可通过 World Bank Indicators API 获取结构化数据。
- 是否需要注册或申请：公开数据可直接浏览和下载；Indicators API 公开访问不需要 API Key。DataBank 保存个人自定义报告等功能可能需要登录。

**获取路径一：通过 DataBank 网页查询与下载**

1. 进入 [[World Bank HNP DataBank](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)]官方页面。
2. 在 Country 中选择需要研究的国家或地区。
3. 在 Series 中搜索并选择需要的卫生、营养或人口统计指标。
4. 在 Year 中选择需要的统计年份。
5. 根据研究需求调整表格布局，点击 Apply Changes 查看查询结果。
6. 点击 Download options，选择 Excel、CSV 或 Tabbed TXT 格式下载数据。
7. 如需记录指标定义和来源，可通过 Metadata 查看相关元数据信息。

**获取路径二：通过 World Bank Indicators API 获取数据**

1. 进入 [[World Bank Indicators API 官方文档](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)]。
2. 根据研究需求确定国家代码、指标代码及年份范围。
3. 按照 API V2 的调用规则构建查询地址。
4. 通过浏览器或 Python 等工具发送请求，获取相应指标数据。
5. 根据需要选择 JSON 或 XML 等返回格式，并保存查询条件和数据结果。

API 查询地址示例：

`https://api.worldbank.org/v2/country/国家代码/indicator/指标代码?format=json`

其中，国家代码和指标代码需要根据实际查询内容替换。

官方 API 文档：[[Indicators API Documentation](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)]

## 5. 适用研究场景

1. **国际人口与健康水平比较：** 比较中国、美国、日本等国家的人口增长率、出生率、死亡率及预期寿命等指标，分析不同国家的人口与健康发展差异。
2. **孕产妇与儿童健康研究：** 利用孕产妇死亡率、婴儿死亡率、儿童死亡率及疫苗接种覆盖率等指标，分析不同国家妇幼健康状况。
3. **营养与健康研究：** 利用儿童营养不良、生长发育及其他营养相关指标，研究不同地区的营养健康差异。
4. **卫生服务与资源研究：** 结合卫生人员、医疗服务及卫生资源相关指标，分析不同国家的卫生服务发展水平。
5. **卫生筹资与政策研究：** 利用卫生支出及卫生筹资相关指标，比较不同国家卫生投入和卫生发展情况。

## 6. 使用注意事项

- 不同指标的统计定义、计算方法、分母和计量单位可能不同，使用前应查阅具体指标的定义及元数据信息。
- 数据来源可能包括国家统计机构、国际组织及专项调查，不同来源的数据收集方法和统计口径可能存在差异。
- 不同指标的国家覆盖范围和时间跨度并不一致，不能将数据库整体的国家和年份范围直接视为每个指标的覆盖范围。
- 缺失值、未报告值或不可用数据不能直接视为零，应区分缺失、未报告及实际零值。
- 部分指标可能经过估算、调整或数据修订，使用时应注意指标来源、估算方法及更新时间。
- 对跨国和跨年数据进行比较时，应尽量保持指标代码、统计单位、人口范围及时间口径一致。
- DataBank 中的自定义国家组和自定义指标具有一定灵活性，但自定义汇总结果取决于所选择的计算规则和权重，不应直接视为世界银行官方发布的统计指标。
- 使用 API 获取数据时，应使用 V2 接口，并保留查询地址、指标代码、国家范围、年份范围及数据获取日期，以便后续复现。
- 使用数据开展研究或发表成果时，应注明世界银行及具体数据集来源，并遵守相关数据使用和引用要求。

## 7. 资源评价

- 优势：覆盖国家和地区较广，涉及人口、卫生、营养及卫生服务等多个领域；支持按照国家、指标和年份筛选数据；提供 Excel、CSV 等下载方式及 API 接口，便于开展跨国比较和长期趋势分析。
- 局限：不同指标的数据来源、统计口径、覆盖年份和完整性存在差异；部分指标依赖国家报告或专项调查，数据更新可能存在滞后；主要提供国家或地区层面的汇总统计数据，不能替代患者个体层面的临床数据库。
- 推荐使用人群：公共卫生研究人员、人口学研究人员、卫生政策研究人员、学生及需要开展全球卫生与人口统计分析的数据使用者。

### 相关资源与选用建议

若研究重点是全球健康指标、疾病与死亡情况，可进一步查看 [[WHO GHO](https://github.com/OvOlyh/PublicHealthData-CN/wiki/WHO-GHO)]；若研究重点是不同国家卫生系统、卫生支出及医疗服务利用情况，可查看 [[OECD Health](https://www.oecd.org/en/data/datasets/oecd-health-statistics.html)]。

## 8. 知识维护记录

- 页面创建者：待填写
- 审核者：待安排
- 创建日期：2026年11月26日
- 最近核验日期：2026年11月26日
- 最近修改内容：完成 World Bank HNP 官方数据库、数据下载方式及 API 文档核查，整理数据内容与使用说明。
- 相关 Issue：待填写

## 9. 参考来源

- [[World Bank Health, Nutrition and Population Statistics DataBank](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)]
- [[World Bank Open Data](https://data.worldbank.org/)]
- [[World Bank DataBank FAQ](https://databank.worldbank.org/FAQ/Html/DataBank-FAQ.html)]
- [[How do I download data in DataBank?](https://datahelpdesk.worldbank.org/knowledgebase/articles/193477-how-do-i-download-data-in-databank)]
- [[World Bank Indicators API Documentation](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)]
- [[World Bank API Basic Call Structures](https://datahelpdesk.worldbank.org/knowledgebase/articles/898581)]
- [[World Bank Data Compilation Methodologies](https://datahelpdesk.worldbank.org/knowledgebase/articles/906531)]