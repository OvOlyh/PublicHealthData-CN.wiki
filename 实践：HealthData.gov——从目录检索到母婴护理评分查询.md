# 实践：HealthData.gov——从目录检索到母婴护理评分查询

### 实践目标

完成一个最小问题：**通过 HealthData.gov 找到数据来源，获取美国各地区 2024 年医院母婴护理 mPINC 平均评分，并检查缺失值。**

### 第一步：在 HealthData.gov 检索数据集

1. 打开 [HealthData.gov 开放数据目录](https://healthdata.gov/browse)。
2. 搜索 `Nutrition Physical Activity Obesity Policy Environmental Data`。
3. 打开 [Nutrition, Physical Activity, and Obesity - Policy and Environmental Data](https://healthdata.gov/CDC/Nutrition-Physical-Activity-and-Obesity-Policy-and/8p3t-sevr) 详情页。
4. 记录数据集名称、发布机构 CDC，以及指向 CDC 原始数据的链接。
5. 将目录检索结果截图保存为 `HDG-01-目录检索.png`。

### 第二步：核对原始数据与指标

1. 打开 [CDC 原始数据页](https://chronicdata.cdc.gov/Nutrition-Physical-Activity-and-Obesity/Nutrition-Physical-Activity-and-Obesity-Policy-and/k8w5-7ju6)。
2. 找到问题 **Average Maternity Practices in Infant Nutrition and Care (mPINC) score among hospitals**，确认其问题代码为 `Q009`。
3. 查看年份、地区和数值字段，记录 `yearstart`、`locationabbr`、`locationdesc`、`question`、`data_value`。
4. 将原始数据页及字段信息截图保存为 `HDG-02-原始数据与字段.png`。

mPINC 评分范围为 **0—100**；较高分数表示医院支持适宜婴儿喂养的护理实践和政策表现较好。[CDC 评分说明](https://www.cdc.gov/breastfeeding-data/mpinc/scoring.html)

### 第三步：在浏览器执行筛选查询

将下面整行复制到浏览器地址栏：

```text
https://chronicdata.cdc.gov/resource/k8w5-7ju6.json?%24select=yearstart%2Clocationabbr%2Clocationdesc%2Cquestion%2Cdata_value&%24where=yearstart%3D%272024%27%20AND%20questionid%3D%27Q009%27&%24order=locationabbr
```

| 条件 | 含义 |
| --- | --- |
| `k8w5-7ju6` | 指定 CDC 原始数据集 |
| `yearstart='2024'` | 筛选 2024 年记录 |
| `questionid='Q009'` | 筛选医院 mPINC 平均评分 |
| `$select=...` | 只保留需要的字段 |
| `$order=locationabbr` | 按地区缩写排序 |

`%24` 表示 `$`，`%27` 表示单引号；直接复制完整链接即可，无须手动解码。[Socrata 接口使用说明](https://dev.socrata.com/consumers/getting-started.html)

### 第四步：保存和检查结果

1. 将 JSON 查询页面截图保存为 `HDG-03-筛选结果.png`。
2. 用浏览器“另存为”保存 JSON，文件名建议为 `HDG-mPINC-2024.json`。
3. 检查返回记录数，并分别统计有 `data_value` 和没有 `data_value` 的记录。
4. 核对 `US` 是否为全国汇总记录，避免将它当作一个州。
5. 将实际保存的文件名和截图编号填入实践记录。

### 实践记录

```markdown
操作者：OctopusKiss
实测日期：2026.11.27
目录入口：https://healthdata.gov/browse
HealthData.gov 数据集：https://healthdata.gov/CDC/Nutrition-Physical-Activity-and-Obesity-Policy-and/8p3t-sevr
原始数据页：https://chronicdata.cdc.gov/Nutrition-Physical-Activity-and-Obesity/Nutrition-Physical-Activity-and-Obesity-Policy-and/k8w5-7ju6
查询对象：美国各地区 2024 年医院母婴护理 mPINC 平均评分
筛选条件：yearstart='2024'；questionid='Q009'；按 locationabbr 排序
实际结果：2026 年 11 月 27 日核验时返回 55 条记录，其中 52 条含 data_value；DC、GU、VI 的数值缺失；US 全国汇总评分为 82。
下载或导出文件：HDG-mPINC-2024.json〔保存后确认〕
字段核验：yearstart、locationabbr、locationdesc、question、data_value
截图或证据编号：HDG-01-目录检索.png；HDG-02-原始数据与字段.png；HDG-03-筛选结果.png
遇到的问题及处理：HealthData.gov 提供目录和来源链接，实际结构化查询在 CDC 原始数据接口完成。结果包含全国汇总和州以外地区，且部分记录缺少评分，因此分别记录总行数与有数值的行数。
```

### 使用注意事项

CDC 说明，**2024 年 mPINC 报告反映医院 2023 年日历年或财政年度的数据**。这里的 `2024` 是报告年份，不能直接解释为所有护理实践都发生在 2024 年。[CDC mPINC 全国报告](https://www.cdc.gov/breastfeeding-data/mpinc/national-report.html)