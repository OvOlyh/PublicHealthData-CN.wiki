### 实践目标

完成一个最小问题：**获取中国男女合计的出生预期寿命时间序列，并保存结构化结果。**

### 第一步：直接打开已核验的指标页

1. 进入下面的链接：

   https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy-at-birth-(years)

2. 查看 **Data** 和 **Metadata**，记录：
   - 页面显示的指标英文名称；
   - 指标定义与单位；
   - 可用的拆分维度，例如性别；
   - 页面实际提供的浏览或下载方式。
3. 截图保存为 `WHO-01-指标检索.png` 和 `WHO-02-指标元数据.png`。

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

### 第四步：保存和检查结果

1. 在 JSON 页面截图，保存为 `WHO-03-API筛选结果.png`。
2. 用浏览器“另存为”保存 JSON，文件名建议 `WHO-CHN-预期寿命-2000-2023.json`。
3. 检查首条和末条记录，确认字段包括 `SpatialDim`、`TimeDim`、`Dim1`、`NumericValue`、`Low`、`High`。
4. 把地址中的 `CHN` 改为 `USA` 再查询一次，观察国家筛选是否生效。这一步只是验证，不必把美国数据纳入最终条目。
5. 将实际查询 URL、日期、记录数和保存文件名填入下面的记录模板。


### 实践记录：

```text
操作者：Isma
实测日期：2026.11.26
官方入口：https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy
查询对象：中国男女合计的出生预期寿命时间序列
筛选条件：WHOSIS_000001 指定指标; CNA 中国; SEX_BTSX 男女合计; TimeDim 按年份排序
实际结果：2026年11月26日初次核验时，返回**24**条记录，首年为**2000**、末年为**2023**。
下载或导出文件：WHO-CHN-预期寿命-2000-2023.json
字段核验：字段包括 `SpatialDim`、`TimeDim`、`Dim1`、`NumericValue`、`Low`、`High`
截图或证据编号：WHO-01-指标检索.png; WHO-02-指标元数据.png; WHO-03-API筛选结果.png
遇到的问题及处理：直接用关键词检索无法检索到，可能是由于关键词面太窄，所以转为了直接用核验过的指标页
```