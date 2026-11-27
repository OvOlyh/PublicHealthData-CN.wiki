# HealthData.gov（美国健康数据开放平台）

## 1. 基本信息

- 英文名称：HealthData.gov
- 中文名称：美国健康数据开放平台
- 所属机构：美国卫生与公众服务部（HHS）
- 资源类型：健康与公共服务领域的综合开放数据门户
- 官方网站：https://healthdata.gov/
- 主要服务对象：研究人员、开发者、政策制定者及公众

## 2. 资源简介

HealthData.gov 提供健康与公共服务领域的数据、工具和资源，支持科学研究、网页及移动应用开发、数据可视化和政策决策。

平台汇集多来源数据的介绍、元数据和访问链接。它不是一项独立调查，也不是单个数据集；各数据集的发布机构、覆盖范围和获取条件需要分别查看。

## 3. 数据内容与结构

- 主要数据主题：公共卫生、营养、身体活动、肥胖、疾病监测及医疗服务等。
- 覆盖范围：涉及美国全国、州及其他地区，具体范围以各数据集为准。
- 时间范围：各数据集分别设置，没有统一的起止年份。
- 资源形式：目录包含数据集、外部数据集、图表及文档等。
- 元数据信息：具体条目可提供内容简介、发布机构、更新时间、访问级别、许可和数据获取链接等信息，完整程度因条目而异。

## 4. 数据获取方式

1. 进入 Open Data Catalog（开放数据目录）。
2. 输入关键词，例如 Nutrition。
3. 按资源类型、类别和标签等条件筛选。
4. 打开具体条目，阅读介绍和获取条件。
5. 根据访问链接下载文件，或进入原始发布平台查看数据。

### 可复现示例：查询2024年各地区医院母婴护理评分

以下请求筛选年份`2024`和问题代码`Q009`，只返回年份、地区、问题和评分，并按地区缩写排序：

```text
https://chronicdata.cdc.gov/resource/k8w5-7ju6.json?%24select=yearstart%2Clocationabbr%2Clocationdesc%2Cquestion%2Cdata_value&%24where=yearstart%3D%272024%27%20AND%20questionid%3D%27Q009%27&%24order=locationabbr
```

2026年11月26日核验时，该请求返回 **55 条地区记录**，其中 **52 条含评分数值**。`DC`、`GU`、`VI` 三条记录没有 `data_value`；全国汇总记录 `US` 的评分为 **82**。查询结果包含州以外的地区及全国汇总，因此不能把 55 条记录称为“55 个州的评分”。

### [实践：HealthData.gov——从目录检索到母婴护理评分查询](https://github.com/OvOlyh/PublicHealthData-CN/wiki/%E5%AE%9E%E8%B7%B5%EF%BC%9AHealthData.gov%E2%80%94%E2%80%94%E4%BB%8E%E7%9B%AE%E5%BD%95%E6%A3%80%E7%B4%A2%E5%88%B0%E6%AF%8D%E5%A9%B4%E6%8A%A4%E7%90%86%E8%AF%84%E5%88%86%E6%9F%A5%E8%AF%A2
)

## 5. 适用研究场景

1. 检索营养、身体活动与肥胖相关资源，查找可用于比较不同地区政策及环境支持情况的数据。
2. 检索疾病监测或医疗服务数据，为公共卫生趋势分析及数据可视化寻找资料。

## 6. 使用注意事项

- 区分平台管理机构与具体数据集的发布机构。
- 核对数据定义、单位、地区、年份、缺失值及配套说明。
- 区分数据覆盖年份、数据更新时间、元数据更新时间和目录采集时间。
- 实践CDC原始页面显示，数据最近更新为2026年8月20日，元数据最近更新为2026年9月23日；这些日期不代表数据覆盖至2026年。
- 目录与原始发布平台的信息可能存在差异，发现问题时应记录，并回查发布方说明。

## 7. 资源评价

- 优势：提供多来源健康数据的统一检索入口，可通过关键词和筛选条件寻找资源，并追溯原始发布页面。
- 局限：不同数据集的结构、更新频率和获取方式不统一，目录与来源页面的元数据可能不一致。
- 推荐使用人群：需要寻找健康与公共服务数据的学生、研究人员、开发者及政策分析人员。

### 相关资源与选用建议

本资源适合先检索数据，再追溯发布机构及具体获取条件。若已有全球儿童健康指标需求，可查看 [UNICEF Data](https://github.com/OvOlyh/PublicHealthData-CN/wiki/UNICEF%E2%80%90Data)；若需美国健康与营养调查数据，可查看 [NHANES](NHANES)。

## 8. 知识维护记录

- 页面创建者：OctopusKiss
- 审核者：Isma
- 创建日期：2026年11月18日
- 最近核验日期：2026年11月18日
- 修改内容：完成平台介绍，记录关键词检索、原始页面核对及 CSV 下载实践，发现并记录许可标注差异。
- 相关 Issue：暂无。

## 9. 参考来源

- [HealthData.gov 官方网站](https://healthdata.gov/)
- [示例数据集在 HealthData.gov 的详情页](https://healthdata.gov/CDC/Nutrition-Physical-Activity-and-Obesity-Policy-and/8p3t-sevr/about_data)
- [示例数据集的 CDC 原始页面](https://chronicdata.cdc.gov/Nutrition-Physical-Activity-and-Obesity/Nutrition-Physical-Activity-and-Obesity-Policy-and/k8w5-7ju6)
- 本次下载文件：Nutrition,_Physical_Activity,_and_Obesity_-_Policy_and_Environmental_Data_20261118.csv

[返回人群健康专题导航](https://github.com/OvOlyh/PublicHealthData-CN/wiki/Population%E2%80%90Health%E2%80%90Data)