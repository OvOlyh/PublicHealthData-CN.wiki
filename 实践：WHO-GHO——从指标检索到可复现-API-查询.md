### 实践目标

完成一个最小问题：**获取中国男女合计的出生预期寿命时间序列，并保存结构化结果。**

### 第一步：直接打开已核验的指标页，不使用站内搜索

1. 将下面的完整地址复制到浏览器地址栏：

   https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy-at-birth-(years)

2. 确认页面标题为 **Life expectancy at birth (years)**。页面顶部的 **Visualisations、Data、Metadata、Related indicators** 是不同内容区域，不是搜索按钮。
3. 查看 **Data** 和 **Metadata**，记录：
   - 页面显示的指标英文名称；
   - 指标定义与单位；
   - 可用的拆分维度，例如性别；
   - 页面实际提供的浏览或下载方式。
4. 截图保存为 `WHO-01-指标检索.png` 和 `WHO-02-指标元数据.png`。
5. 本步骤不要求在指标页面找到 `WHOSIS_000001`。该指标代码在下一步通过 WHO 官方 OData 文档的 Example 4 核对。

如果你希望从目录手动查找，可打开 https://www.who.int/data/gho/data/indicators/indicators-index ，按 `Ctrl+F` 搜索较短的 `Life expectancy`。不要使用 WHO 全站搜索框检索完整短语，也不要因为搜索不到 `Life expectancy at birth` 就判断该指标不存在；当前目录中的相关条目名称与具体指标页标题并不完全相同。若目录仍无法定位，直接使用上面的已核验指标页即可。

### 第二步：阅读官方 API 示例

1. 打开 https://www.who.int/data/gho/info/gho-odata-api 。
2. 找到官方 Example 4，确认 `WHOSIS_000001` 对应出生预期寿命。
3. 再查看筛选和排序相关示例，理解：
   - `/api/WHOSIS_000001`：指定指标；
   - `$filter`：设置国家、性别等筛选条件；
   - `$select`：只保留需要的字段；
   - `$orderby=TimeDim`：按时间排序；
   - `$format=json`：要求返回 JSON。

### 第三步：在浏览器执行一条已核验的查询

把下面整行复制到浏览器地址栏。这里 `%24` 表示 `$`，`%27` 表示单引号，`%20` 表示空格，不需要手动解码。

```text
https://ghoapi.azureedge.net/api/WHOSIS_000001?%24filter=SpatialDim%20eq%20%27CHN%27%20and%20Dim1%20eq%20%27SEX_BTSX%27&%24select=SpatialDim,TimeDim,Dim1,NumericValue,Low,High&%24orderby=TimeDim&%24format=json
```

这条查询的含义是：

| 条件 | 含义 |
|---|---|
| `SpatialDim eq 'CHN'` | 国家为中国 |
| `Dim1 eq 'SEX_BTSX'` | 性别为男女合计 |
| `$select=...` | 只返回地区、年份、性别、点估计和区间 |
| `$orderby=TimeDim` | 按年份排序 |
| `$format=json` | 返回 JSON |

2026年11月23日辅助核验时，它返回 **24 条记录**，首年为 **2000**、末年为 **2023**。你的页面如果返回不同结果，不要强行改成这个数；记录你的实际日期、返回条数和页面内容，并检查 WHO 是否更新了接口或数据版本。

### 第四步：保存和检查结果

1. 在 JSON 页面截图，保存为 `WHO-03-API筛选结果.png`。
2. 用浏览器“另存为”保存 JSON，文件名建议 `WHO-CHN-预期寿命-2000-2023.json`。
3. 检查首条和末条记录，确认字段包括 `SpatialDim`、`TimeDim`、`Dim1`、`NumericValue`、`Low`、`High`。
4. 把地址中的 `CHN` 改为 `USA` 再查询一次，观察国家筛选是否生效。这一步只是验证，不必把美国数据纳入最终条目。
5. 将实际查询 URL、日期、记录数和保存文件名填入下面的记录模板。


### 实践记录：

```text
操作者：
实测日期：
官方入口：
查询对象：
筛选条件：
实际结果：
下载或导出文件：
字段核验：
截图或证据编号：
遇到的问题及处理：
```