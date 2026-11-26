## 1. 基本信息

- 英文名称：Global Burden of Disease Study（GBD）
- 中文名称：全球疾病负担研究
- 所属分类：疾病与健康
- 来源机构：美国华盛顿大学健康测量与评估研究中心（Institute for Health Metrics and Evaluation，IHME）
- 资源类型：全球疾病、伤害与危险因素负担的模型估计研究及数据工具体系
- 官方网站：[GBD](https://www.healthdata.org/research-analysis/gbd)
- 主要服务对象：流行病学与公共卫生研究人员、政策制定者、卫生规划人员及相关专业学生

## 2. 资源概述

GBD 用于量化不同地区、时期和人群中的健康损失，帮助研究者比较疾病、伤害及危险因素的影响。它不仅报告死亡，还通过早死和伤残等综合指标反映疾病负担。

GBD 不是一项单独调查，也不是患者病例库。其核心结果由多来源数据和统计模型估计得到，使用时必须记录 GBD 轮次、查询维度和不确定性区间。本文按2026年11月23日可查的 **GBD 2023** 资源编写。

## 3. 数据内容与结构

根据 GBD 2023 Results 官方说明，当前工具可选择：

- 292 种死亡原因、375 种疾病和伤害、88 种危险因素；
- 204 个国家和地区，并包括 660 个次国家级位置的估计；
- 1990—2023 年结果；
- 按指标、病因或危险因素、地区、年龄、性别、年份等维度筛选。

### 主要指标

| 类别 | 示例 |
|---|---|
| 死亡与健康寿命 | 死亡数、全因死亡率、预期寿命、健康预期寿命（HALE） |
| 疾病负担 | 早死损失寿命年（YLLs）、伤残损失健康生命年（YLDs）、伤残调整寿命年（DALYs） |
| 发病与患病 | 发病率、患病率 |
| 危险因素 | 人群归因分值、危险因素归因死亡或 DALYs、汇总暴露值（SEV） |
| 人口与其他 | 人口、生育、生命表、特定死因死亡概率等 |

- 数据粒度：一行通常对应某种 Measure、Metric、Cause/Risk、Location、Age、Sex、Year 组合的估计结果，不是个体层面记录。
- 可用数据形式：网页数据表、折线图及可下载 CSV；GHDx 另提供部分数据集、附录表、代码本和输入数据来源元数据。
- 不确定性：下载结果通常应关注 `val`、`upper`、`lower`，不能只保留点估计。

## 4. 数据获取方式

- 是否可以直接在线浏览：GBD 介绍页、国家概况等可直接浏览；GBD Results 的搜索与下载功能需要登录。
- 是否支持下载：支持 CSV 下载，也可通过 GHDx 获取部分公开数据集和附录文件。
- 是否需要注册或申请：GBD Results 官方说明要求用户创建账户并登录后搜索和下载；具体 GHDx 文件的获取条件以各自页面为准。
- 使用限制：非商业用户须遵守 IHME 免费非商业用户协议；商业使用需联系 IHME 获取许可。

### GBD Results 推荐路径

1. 打开 [GBD Results](https://vizhub.healthdata.org/gbd-results/)，注册或登录 IHME 账户。
2. 在左侧依次选择 **GBD Estimate、Measure、Metric、Cause/Risk、Location、Age、Sex、Year**。
3. 先使用较窄的条件点击 **Search**，确认网页表格中的维度和结果符合预期。
4. 点击 **Share** 保存可复现查询链接。
5. 点击 **Download**，建议选择 **Both**，同时保留 ID 与名称；提交后通过邮件和状态页获取文件。
6. 下载后保存 ZIP/CSV 与查询条件。官方指南说明生成的数据文件链接保留 7 天，逾期可能需要重新申请。

### GBD 实测记录

用 GBD 完成一个最小问题：**查询中国1990年与2023年糖尿病的年龄标准化 DALY 率，并下载 CSV。**
具体步骤见此[[GBD 实测记录]]，交叉审核时可根据步骤复现。

## 5. 适用研究场景

1. 比较中国 1990 年与 2023 年糖尿病的年龄标准化 DALY 率，描述疾病负担变化，并同时报告不确定性区间。
2. 比较不同国家、性别或年龄组的某种疾病负担，或分析某个可干预危险因素对特定疾病负担的归因贡献。

## 6. 使用注意事项

- **先写版本**：GBD 2021 与 GBD 2023 的估计可能不同，不应混写成同一时间序列。
- **区分数据性质**：GBD 结果是模型估计，不是各国直接报告病例数的简单汇总。
- **区分 Measure 与 Metric**：DALYs 是 Measure；Number、Rate、Percent 是 Metric。把“DALY 数”与“DALY 率”混用会导致错误结论。
- **区分年龄口径**：All ages 与 Age-standardized 不可直接比较；跨国比较通常还需说明采用何种率及其单位。
- **保留不确定性**：网页表格可能显示四舍五入后的数值，官方指南指出完整统计精度通常需通过下载文件获得。
- **控制查询规模**：不要一次选择全部地区、全部病因、全部年龄和全部年份；官方建议先窄后宽，大规模查询可拆分。
- **规范引用与使用**：非商业下载数据可依 IHME 协议使用、共享、修改或在其基础上继续开发；网页文字、图表和可视化截图的许可与数据下载条款并不完全相同，应分别核查。

## 7. 资源评价

- 优势：疾病负担指标体系完整，维度丰富，适合跨国、跨时期和人群比较；提供不确定性区间及可复现查询。
- 局限：方法学和指标口径有学习门槛；结果依赖模型和输入数据；账户、邮件下载及大查询拆分会增加获取成本。
- 推荐使用人群：需要开展疾病负担、危险因素归因和全球健康比较的研究者与高年级学生。

### 相关资源与选用建议

若只需要某一单项国际健康指标，可先查[[WHO-GHO]]；若只需要美国死亡证明统计的在线汇总查询，可查看[[CDC-WONDER]]。三者不能在不核对口径的情况下直接拼接。

## 8. 知识维护记录

- 页面创建者：Isma
- 审核者：待安排
- 创建日期：2026年11月23日
- 最近核验日期：2026年11月24日
- 最近修改内容：按 GBD 2023 官方资源页、Results 说明和用户指南完成初稿。
- 相关 Issue：待填写

## 9. 参考来源

- [GBD 官方介绍](https://www.healthdata.org/research-analysis/gbd)
- [GBD 2023 Data Resources](https://ghdx.healthdata.org/gbd-2023)
- [GBD Results 官方说明](https://www.healthdata.org/data-tools-practices/interactive-visuals/gbd-results)
- [GBD Results 查询工具](https://vizhub.healthdata.org/gbd-results/)
- [GBD Results Tool User Guide 2023](https://www.healthdata.org/sites/default/files/2025-10/GBD_Results_Tool_User_Guide_2023.pdf)
- [IHME Terms and Conditions](https://www.healthdata.org/about/terms-and-conditions)
- [Awesome Healthcare Datasets：Public Health Data](https://github.com/geniusrise/awesome-healthcare-datasets#public-health-data)
