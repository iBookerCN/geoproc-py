## 第五章. 使用 OGR 过滤数据

*本章涵盖*

+   使用属性值高效选择特性

+   使用空间位置选择特性

+   从不同层连接属性表

在第三章中，你学习了如何遍历一个层中的所有特性，并使用每个特性的属性值来确定它是否有趣。然而，你有更简单的方法来丢弃不需要的特性，这就是过滤器的作用所在。使用过滤器，你可以轻松选择符合特定标准的特性，例如某一天的所有动物 GPS 位置或城市树木清单中的所有苹果树。过滤器还允许你通过空间范围限制特性，因此你可以将苹果树限制在特定的社区内，或将 GPS 位置限制在动物喂食站一公里范围内。以这种方式过滤数据可以轻松提取或处理你感兴趣的特性。我已使用这些技术从更大的数据集中提取城市边界等特性，或从道路数据集中提取高速公路和快速路，同时忽略较小的住宅道路。

你也可以使用 SQL 查询将来自不同层的属性表连接起来。例如，如果你有一个包含所有商店分店位置的层，并且每个特性都有一个表示商店所在城市的属性，那么你可以将这个层与包含城市的层连接起来。如果城市层包含每个城市的人口统计信息，那么这些数据将与商店数据相关联，你就可以轻松地比较不同商店之间的统计数据。


##### 定义

SQL 代表结构化查询语言，尽管你很少看到它以这种方式书写。如果你使用过关系型数据库，那么你可能已经使用过 SQL，即使你没有意识到。例如，如果你在 Microsoft Access 中构建了一个图形查询，它仍然在后台构建一个 SQL 查询，如果你切换到 SQL 视图，你就可以看到它。SQL 在其他数据库软件中（如 PostgreSQL）更为突出。


### 5.1. 属性过滤器

如果你需要通过一个或多个属性字段中的值来限制特性，那么你需要一个属性过滤器。要设置这样的过滤器，你需要提出一个类似于 SQL 语句中的`WHERE`子句的条件语句。你将一个属性字段的值与另一个值进行比较，然后返回所有比较结果为真的特性。标准的逻辑运算符，如`=`, `!=`, `<>`, `>`, `<`, `>=`, 和 `<=`，允许你使用以下之类的语句：

![](img/089fig01_alt.jpg)

您可能已经猜到了这些比较的作用；它们都测试的是相等或不相等。请注意，如果您正在比较字符串，您需要在字符串值周围加上引号，但它们可以是单引号或双引号。确保它们与您用于包围整个查询字符串的引号不同，否则您将提前结束字符串并得到语法错误。不要在数字周围使用引号，因为这会将它们转换为字符串值，您将不会得到预期的比较结果。您可能还注意到，您使用单个等号来测试相等，这与编程语言通常的做法不同。但这是 SQL 的做法，所以我们有什么理由争论呢？此外，如果您想测试某个值是否不等于另一个值，您可以使用 `!=` 或 `<>`。

您也可以使用 `AND` 或 `OR` 来组合语句：

```
'(Population > 25000) AND (Population < 50000)'
'(Population > 50000) OR (Place_type = "County Seat")'
```

第一个选择具有超过 25,000 但少于 50,000 人口的区域。第二个选择的是人口超过 50,000 或是县首府（或两者都是）的区域。

可以使用 `NOT` 来否定条件，`NULL` 用于在属性表中指示空或无数据值：

```
'(Population < 50000) OR NOT (Place_type = "County Seat")'
'County NOT NULL'
```

第一个示例选择的是人口少于 50,000 或不是县首府的区域。再次强调，如果一个区域满足上述一个或两个条件，它将被选中。第二个示例选择的是具有 `County` 属性值的区域。

如果您想检查一个值是否介于两个其他值之间，您可以使用 `BETWEEN` 而不是使用两个不同的比较并用 `AND` 连接。例如，以下两个语句是等价的，并且都选择人口在 25,000 到 50,000 之间的区域：

```
'Population BETWEEN 25000 AND 50000'
'(Population > 25000) AND (Population < 50000)'
```

您有一种简单的方法来检查一个值是否等于几个不同的值。再次强调，这两个选择功能 `Type_code` 的值是 4、3 或 7：

```
'Type_code IN (4, 3, 7)'
'(Type_code = 4) OR (Type_code = 3) OR (Type_code = 7)'
```

这也适用于字符串：

```
'Place_type IN ("Populated Place", "County Seat")'
```

最后，您可以使用正常的逻辑运算符（*a* 小于 *c*）来比较字符串，或者您可以使用更复杂的、不区分大小写的字符串匹配，使用 `LIKE`。这允许您使用通配符来匹配字符串中的任何字符。下划线匹配任何单个字符，百分号匹配任意数量的字符。表 5.1 展示了示例，以下是使用方法：

```
'Name LIKE "%Seattle%"'
```

##### 表 5.1\. 使用 LIKE 运算符的匹配示例

| 模式 | 匹配 | 不匹配 |
| --- | --- | --- |
| _eattle | Seattle | Seattle WA |
| Seattle% | Seattle, Seattle WA | North Seattle |
| %Seattle% | Seattle, Seattle WA, North Seattle | Tacoma |
| Sea%le | Seattle | Seattle WA |
| Sea_le | Seatle (note misspelling) | Seattle |

如果你想了解更多关于 OGR 中可用的 SQL 语法，请查看[`www.gdal.org/ogr_sql.html`](http://www.gdal.org/ogr_sql.html)和[`www.gdal.org/ogr_sql_sqlite.html`](http://www.gdal.org/ogr_sql_sqlite.html)上的在线文档。但现在，让我们看看如何使用这些新获得的信息。如果你为测试而启动 Python 交互式窗口，这肯定会更有趣，因为你可以使用`VectorPlotter`类来交互式地绘制你的选择。配置交互式矢量绘图器后，打开全球数据文件夹，获取低分辨率国家图层：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global')
>>> lyr = ds.GetLayer('ne_50m_admin_0_countries')
```

然后绘制特征，但如果绘制输出图 5.1 需要几秒钟，请耐心等待，因为它有相当多的数据需要绘制。记住，设置`fill=False`告诉它只绘制国家轮廓。

##### 图 5.1\. 全球数据文件夹中的 ne_50m_admin_0_countries 形状文件图层，未应用过滤器

![图片](img/05fig01.jpg)

```
>>> vp.plot(lyr, fill=False)
```

现在通过打印前几个特征的名字来检查图层属性：

```
>>> pb.print_attributes(lyr, 4, ['name'], geom=False)
FID    name
0      Aruba
1      Afghanistan
2      Angola
3      Anguilla
4 of 241 features
```

注意特征 ID（FID）是有序的，以及该图层中有 241 个特征。现在使用属性过滤器找出其中有多少在亚洲。为此，将条件语句传递给`SetAttributeFilter`：

```
>>> lyr.SetAttributeFilter('continent = "Asia"')
0
>>> lyr.GetFeatureCount()
53
```

现在图层认为它只有 53 个特征。当你调用`SetAttributeFilter`时输出的零表示查询执行成功。现在你已经选择了亚洲国家，尝试用黄色绘制它们；你的结果应该像图 5.2 所示：

```
>>> vp.plot(lyr, 'y')
```

##### 图 5.2\. 已将选择亚洲国家的属性过滤器应用于图 5.1 中显示的国家图层，并将结果绘制在原始图之上。

![图片](img/05fig02.jpg)


##### 注意：印刷版书籍读者：彩色图形

本书中的许多图形最好以彩色查看。电子书版本显示彩色图形，因此阅读时应参考这些版本。要获取免费电子书（PDF、ePub 和 Kindle 格式），请访问[`www.manning.com/books/geoprocessing-with-python`](https://www.manning.com/books/geoprocessing-with-python)注册您的印刷版书籍。


你可以通过打印前几个特征的特征来更仔细地查看过滤器发生的情况：

```
>>> pb.print_attributes(lyr, 4, ['name'], geom=False)
FID    name
1      Afghanistan
7      United Arab Emirates
9      Armenia
17     Azerbaijan
4 of 53 features
```

哎。现在你丢失了一大批 FID。这是因为这些特征不在亚洲，所以在遍历图层时被忽略了。然而，通过特定的 FID 获取特征并不尊重过滤器，因为特征并没有真正被删除，因此 FID 值没有改变。你可以通过使用 FID 获取一个或两个特征来证明这一点：

```
>>> lyr.GetFeature(2).GetField('name')
'Angola'
```

您可以从这一点看出，即使安哥拉在遍历过滤图层时没有显示出来，它仍然存在。现在您应该很明显，使用特定的 FID 遍历过滤图层是一个坏主意，您不会得到期望的结果。相反，您需要使用`for`循环遍历图层。

如果您设置另一个属性过滤器，它不会创建当前过滤特性的子集。相反，新过滤器应用于整个图层。为了说明这一点，尝试应用一个新的过滤器，该过滤器选择南美洲的国家，并将它们用蓝色绘制出来，这会导致您在图 5.3 中看到的着色效果。

##### 图 5.3. 已将选择南美洲国家的属性过滤器应用于国家图层，并将结果绘制在图 5.2 中的先前数据之上。

![](img/05fig03.jpg)

```
>>> lyr.SetAttributeFilter('continent = "South America"')
>>> vp.plot(lyr, 'b')
```

然而，您可以将属性和空间过滤器一起使用来细化您的结果，您将在下一节中看到一个例子。要清除属性过滤器并恢复所有 241 个特性，只需将`None`传递给`SetAttributeFilter`：

```
>>> lyr.SetAttributeFilter(None)
>>> lyr.GetFeatureCount()
241
```

移除过滤器也会将当前特性重置到开始位置，就像您刚刚打开图层一样。

### 5.2. 空间过滤器

空间过滤器允许您通过空间范围而不是属性值来限制特征。这些过滤器可以用来选择另一个几何体内部的特性或边界框内的特性。例如，如果您有一个全球城市的数据集，没有属性表明这些城市所在的国界，但您还有一个具有相同空间参考系统的数据集，其中包含德国的国界，您可以使用空间过滤器来选择德国的城市。


**空间参考系统和空间过滤器**

用于空间过滤的几何体或坐标必须使用与您试图过滤的图层相同的空间参考系统。为什么是这样？假设您有一个使用通用横轴墨卡托（UTM）空间参考系统的图层。该图层中的坐标将是大数字，与我们所有人都熟悉的纬度和经度值大不相同。这意味着如果它们叠加在一起，它们就不会对齐，并且它们看起来似乎没有重叠的空间范围。例如，盐湖城首府的 UTM 东西坐标大约为 425045 和 4514422，但相应的经度和纬度是-111.888 和 40.777。这些坐标彼此之间非常不同，除非其中一个被转换到与另一个相同的空间参考系统，否则它们不会重叠。


尝试使用自然地球形状文件选择德国的城市。在交互式窗口中设置矢量绘图器后，打开数据源文件夹并获取国家图层。然后使用属性过滤器将国家限制为德国，并获取相应的要素和几何形状：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global')
>>> country_lyr = ds.GetLayer('ne_50m_admin_0_countries')
>>> vp.plot(country_lyr, fill=False)
>>> country_lyr.SetAttributeFilter('name = "Germany"')
>>> feat = country_lyr.GetNextFeature()
>>> germany = feat.geometry().Clone()
```

在这种情况下，可以假设属性过滤器将返回一个且仅有一个要素，因此使用 `GetNextFeature` 将获取过滤结果中的第一个且唯一的要素。然后获取几何形状并克隆它，这样即使要素从内存中移除后，也可以使用该几何形状。哦，并且你还在应用过滤器之前绘制了世界国家，这样在稍后就可以为城市提供上下文。现在打开人口地点图层，并将所有城市（见图 5.4）绘制为黄色点：

```
>>> city_lyr = ds.GetLayer('ne_50m_populated_places')
>>> city_lyr.GetFeatureCount()
1249
>>> vp.plot(city_lyr, 'y.')
```

##### 图 5.4\. 自然地球数据集中人口地点图层中的所有城市

![图片](img/05fig04.jpg)

`GetFeatureCount` 调用表明在完整图层中有 1,249 个城市要素。现在尝试通过传递之前获取的 `germany` 几何形状到 `SetSpatialFilter`，然后以大点形式绘制结果城市：

```
>>> city_lyr.SetSpatialFilter(germany)
>>> city_lyr.GetFeatureCount()
5
>>> vp.plot(city_lyr, 'bo')
```

现在图层声称只有五个要素，因此五个城市位于德国边界多边形内。你还可以从你的绘图中看到，圆圈位于正确的地理区域内。如果你想要放大查看德国，可以使用绘图窗口底部的“缩放至矩形”工具（图 5.5）。

##### 图 5.5\. 已将空间过滤器应用于人口地点图层，以限制要素仅限于德国边界内。这些过滤点以大点形式显示。

![图片](img/05fig05.jpg)


**克隆与否？**

几何对象有一个 `Clone` 函数，它创建对象的副本。你为什么想使用它？当你从一个要素获取几何形状时，该几何形状仍然与该要素相关联。如果该要素随后被删除（或变量被填充了不同的要素），那么该几何形状就不再可用。实际上，如果你尝试使用它，Python 将崩溃而不是输出错误。然而，通过克隆几何形状可以轻松解决这个问题。现在你可以存储不再与其它对象关联的要素或几何形状的副本，即使父对象消失，这些副本仍然存在。想看看这个动作吗？尝试在交互式窗口中这样做：

![图片](img/096fig01_alt.jpg)

在此示例中，`geom` 变量持有由存储在 `feat` 变量中的 `Feature` 对象拥有的 `Geometry` 对象，但 `geom_clone` 变量持有与该要素已断开关联的几何形状。在你用不同的要素填充 `feat` 变量后，你仍然可以使用 `geom_clone` 几何形状，但不能使用存储在 `geom` 变量中的对象，因为你不再有来自该要素的句柄。

```
Incidentally, this is related to why all of these examples would also cause Python to crash:
feat = ogr.Open(fn, 0).GetLayer(0).GetNextFeature()
# or
lyr = ogr.Open(fn, 0).GetLayer(0)
feat = lyr.GetNextFeature()
# or
ds = ogr.Open(fn, 0)
lyr = ds.GetLayer(0)
del ds
feat = lyr.GetNextFeature()
```

在每种情况下，数据源在你尝试使用图层之前就已经超出范围或被删除了。但是，图层与数据源相关联，一旦数据源消失，图层就变得不可用，就像如果其父特征消失，几何体变得不可用一样。如果你仍然需要访问图层，永远不要关闭你的数据源。


如承诺的那样，你现在可以结合空间和属性查询。通过找到人口超过 100 万的城市来进一步细化你的选择，并将它们绘制成图 5.6 中显示的方块：

```
>>> city_lyr.SetAttributeFilter('pop_min > 1000000')
>>> city_lyr.GetFeatureCount()
3
>>> vp.plot(city_lyr, 'rs')
```

##### 图 5.6\. 属性过滤器与空间过滤器相结合，以选择人口超过 100 万人的德国城市。选定的特征以方块而不是圆圈的形式显示。

![05fig06.jpg](img/05fig06.jpg)

从这些结果来看，有三个德国城市的人口超过 100 万。图 5.6 显示了放大后的德国输出图，你可以看到这些特征。但如果你决定想知道世界上有多少个城市的人口达到如此规模？你只需要通过将`None`传递给`SetSpatialFilter`来移除空间过滤器。请注意，属性过滤器仍然有效。现在就试试吧，用三角形绘制结果：

```
>>> city_lyr.SetSpatialFilter(None)
>>> city_lyr.GetFeatureCount()
246
>>> vp.plot(city_lyr, 'm^', markersize=8)
```

现在你已经知道了世界上最大城市的位置（图 5.7）。

##### 图 5.7\. 空间过滤器已被移除，但属性过滤器仍然有效，因此现在所有人口超过 100 万的世界城市都作为三角形绘制在所有城市原始点之上。

![05fig07.jpg](img/05fig07.jpg)

如果你想要在空间上过滤特征但没有可用的几何体，你还可以通过提供最小和最大的 x 和 y 坐标来使用矩形范围：

```
SetSpatialFilterRect(minx, miny, maxx, maxy)
```

你可以使用这个信息来选择图 5.8 中显示的框内的国家。再次，先绘制所有国家：

```
>>> vp.clear()
>>> country_lyr.SetAttributeFilter(None)
>>> vp.plot(country_lyr, fill=False)
```

##### 图 5.8\. 澳大利亚周围矩形的最大和最小 x 和 y 值可以用来设置全球国家图层上的空间范围。

![05fig08_alt.jpg](img/05fig08_alt.jpg)

现在输入图 5.8 中显示的边界坐标：

```
>>> country_lyr.SetSpatialFilterRect(110, -50, 160, 10)
>>> vp.plot(country_lyr, 'y')
```

现在你应该有一个看起来类似于图 5.9 的图表，澳大利亚及其周边的一些国家被阴影覆盖。

##### 图 5.9\. 使用图 5.8 中显示的矩形范围选定了阴影覆盖的国家。

![05fig09.jpg](img/05fig09.jpg)


##### 小贴士

要清除空间过滤器，无论是用几何体还是边界框创建的，都通过将`None`传递给`SetSpatialFilter`。你不能使用`SetSpatialFilterRect`来清除过滤器。


### 5.3\. 使用 SQL 创建临时图层

如果您熟悉 SQL 或愿意学习，您可以使用数据源上的 `ExecuteSQL` 函数创建更复杂的查询并做一些有趣的事情。此函数适用于数据源而不是层，因为它允许您在需要时使用多个层。它需要一个 SQL 查询，并可选择使用一个几何体作为空间过滤器。此外，您还可以指定不同的 SQL 方言，但关于这一点稍后讨论。以下是签名：

```
ExecuteSQL(statement, [spatialFilter], [dialect])
```

+   `statement` 是要使用的 SQL 语句。

+   `spatialFilter` 是一个可选的几何对象，用作结果上的空间过滤器。默认情况下没有过滤器。

+   `dialect` 是一个字符串，用于指定要使用的 SQL 方言。可用选项是 `OGRSQL` 和 `SQLite`。默认情况下，使用 OGR 方言，除非数据源有自己的 SQL 引擎（例如 SpatiaLite 数据库）。

这个函数与过滤函数不同，因为它返回一个包含结果集的新层，而不是仅从现有层中过滤出特征。让我们通过几个示例来了解这个技术，从一个简单的示例开始，该示例返回按人口降序排列的全球国家：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global')
>>> sql = '''SELECT ogr_geom_area as area, name, pop_est
...          FROM 'ne_50m_admin_0_countries' ORDER BY POP_EST DESC'''
>>> lyr = ds.ExecuteSQL(sql)

>>> pb.print_attributes(lyr, 3)
FID    Geometry        area                  name             pop_est
41     MULTIPOLYGON    950.9810937547769     China            1338612970.0
98     MULTIPOLYGON    278.3474038553223     India            1166079220.0
226    MULTIPOLYGON    1115.1781907153158    United States    313973000.0
3 of 241 features
```

如您从这些结果中看到的，世界上人口最多的三个国家按顺序是中国、印度和美国。查询返回每个国家的名称和人口属性，因为您在 SQL 语句中请求了它们。您还使用了特殊的 `ogr_geom_area` 字段来获取每个几何体的面积（表 5.2），FID 和几何体本身会自动返回。此示例使用默认的 OGR SQL 方言，因为 shapefiles 没有任何内置的 SQL 支持。

##### 表 5.2\. OGR SQL 方言中使用的特殊字段

| 字段 | 返回值 |
| --- | --- |
| FID | 特征 ID。 |
| OGR_GEOMETRY | OGR 几何类型常量（见 表 3.1）。这对于在一个层中支持多种几何类型的数据格式特别有用。 |
| OGR_GEOM_WKT | 特征几何的已知文本（WKT）表示形式。 |
| OGR_GEOM_AREA | 特征几何的面积。对于没有面积（例如，点或线）的几何体返回零。 |
| OGR_STYLE | 如果存在，则返回特征的样式字符串。很少应用程序使用此功能。 |

如果您正在查询具有自己的 SQL 支持的数据源，则将使用该原生 SQL 版本。例如，如果您有 SQLite 驱动程序，您可以使用 SQLite 版本的 SQL 从 natural_earth_50m.sqlite 数据库中获取相同的信息。此方言还允许您限制返回的特征数量，因此您可以限制结果集为人口最多的三个国家：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global\natural_earth_50m.sqlite')
>>> sql = '''SELECT geometry, area(geometry) AS area, name, pop_est
...          FROM countries ORDER BY pop_est DESC LIMIT 3'''
>>> lyr = ds.ExecuteSQL(sql)
>>> pb.print_attributes(lyr)
FID    Geometry        area                  name             pop_est
0      MULTIPOLYGON    950.9810937547769     China            1338612970.0
1      MULTIPOLYGON    278.3474038553223     India            1166079220.0
2      MULTIPOLYGON    1115.1781907153158    United States    313973000.0
3 of 3 features
```

这次你可以为整个图层打印属性，因为只返回了三个特征。你也应该注意，现在你使用的是`area`函数而不是特殊的字段名，如果你不使用`AS area`语法重命名它，那么它将被调用为`area(geometry)`。你还得特别请求几何形状，因为 SpatiaLite 引擎默认不返回几何形状。

你也可以使用`ExecuteSQL`将多个图层的属性连接起来。看看这段代码，看看你是否能弄清楚它在做什么：

![101fig01_alt.jpg](img/101fig01_alt.jpg)

首先，要注意的是你使用了 ne_50m_populated_places 和 ne_50m_admin_0_countries 形状文件，并将它们分别重命名为`pp`和`c`。你是通过在图层名称后直接放置别名来做到这一点的。当然，这不是必需的，但这确实使你的 SQL 语句变得更短，因为那些图层名称相当长。你还通过使用连接将这两个图层链接在一起，这允许你使用共享属性来链接表。在这里，你使用 LEFT JOIN 来保留左表（人口地点）中的所有记录，并且如果右表（国家）中存在匹配的记录，那么你也会从该记录中获取数据。但是它是如何确定匹配的呢？这就是`ON`子句发挥作用的地方。对于`pp`中的每个要素，它都会取`adm0_a3`属性值，并尝试在具有相同`adm0_a3`字段值的 countries 图层中找到一个要素。参见图 5.10 以了解插图。

##### 图 5.10。一个 SQL 查询的插图，该查询从人口地点表中选择 adm0cap 等于 1 的记录，然后根据两个表中的 adm0_a3 字段获取相关数据。

![05fig10_alt.jpg](img/05fig10_alt.jpg)

现在你已经知道了数据来自哪些表，回到 SQL 语句的开始部分，看看正在请求哪些属性字段。你从人口地点图层请求了`NAME`和`POP_MIN`字段，以及从国家图层请求了`NAME`和`POP_EST`字段。因为两个图层中的字段具有相同的名称，所以重命名它们是有意义的，这样你就可以知道是什么。最后，你使用`WHERE`子句将结果限制在代表首都的要素（adm0cap = 1）上。

如果你想要同时查看多个图层的相关数据，这个技术就很有用。如果没有这个，你可能需要分别查询城市人口和国家人口，但现在你可以在城市旁边看到国家的人口。要查看这一点，请查看此查询返回的图层：

```
pb.print_attributes(lyr, 3, geom=False)
FID    city            city_pop    country          country_pop
7      Vatican City    832         Vatican          832.0
48     San Marino      29000       San Marino       30324.0
51     Vaduz           5342        Liechtenstein    34761.0
3 of 200 features
```

我没有打印几何列，因为它不会舒适地适应页面，但因为这个使用了 OGR SQL 方言，几何体会被自动返回。但哪个：城市还是国家？是城市，因为这是连接中使用的主要表，并且只有当城市存在相应的国家信息时才会返回国家信息。如果你愿意，你可以绘制图层来证明这一点。

现在查看一个使用 SQLite 方言的类似示例，但仍然是 shapefile 数据源（当然，你也可以使用 SQLite 数据库，但我想要证明 SQLite 方言可以与其他数据源类型一起工作）。看看你是否能发现差异：

```
ds = ogr.Open(r'D:\osgeopy-data\global')
sql = '''SELECT pp.name AS city, pp.pop_min AS city_pop,
             c.name AS country, c.pop_est AS country_pop
         FROM ne_50m_populated_places pp
         LEFT JOIN ne_50m_admin_0_countries c
         ON pp.adm0_a3 = c.adm0_a3
         WHERE pp.adm0cap = 1 AND c.continent = "South America"'''
lyr = ds.ExecuteSQL(sql, dialect='SQLite')
pb.print_attributes(lyr, 3)
```

最明显的区别是`ExecuteSQL`函数中包含了`dialect`参数。但你还在 SQL 中添加了一项与 OGR 方言不兼容的内容。这次结果被限制在南美洲的城市，通过检查国家层中的大陆字段值。OGR 方言不支持在`WHERE`子句中使用连接表中的字段，因此允许的属性只能是来自人口地点层的属性。另外，因为在使用 SQLite 方言时，如果你想返回几何体，需要特别请求，所以这个特定的查询没有返回任何几何体。你可以通过指定`pp.geometry`以及其他字段来添加它们。

如果你使用的 OGR 版本是带有 SpatiaLite 支持（不仅仅是 SQLite）构建的，你还可以在 SQL 中操作几何体。警告：这可能会花费一些时间，具体取决于你尝试做什么。作为一个例子，如果你有 SpatiaLite 支持，尝试将加利福尼亚州的所有县合并成一个大的几何体。从绘制单个县开始，这样你就可以比较你的结果了：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\US')
>>> sql = 'SELECT * FROM countyp010 WHERE state = "CA"'
>>> lyr = ds.ExecuteSQL(sql)
>>> vp.plot(lyr, fill=False)
```

这将绘制出加利福尼亚州的县地图，如图图 5.11A 所示。现在尝试使用 SpatiaLite 的`st_union`函数将所有县的多边形合并成一个，如图图 5.11B 所示：

```
>>> sql = 'SELECT st_union(geometry) FROM countyp010 WHERE state = "CA"'
>>> lyr = ds.ExecuteSQL(sql, dialect='SQLite')
>>> vp.plot(lyr, 'w')
```

##### 图 5.11。部分 A（左侧）显示了加利福尼亚州各个县的单独绘制。另一方面，部分 B 显示了在县上运行 SpatiaLite `st_union`函数的结果。它们都被合并成了一个几何体。

![](img/05fig11_alt.jpg)

几何操作也适用于具有自己原生 SQL 风格和执行几何操作能力的数据源。SpatiaLite 和 PostGIS 是这一点的两个明显例子。例如，这是使用 PostGIS 数据源完成相同操作的方法：

```
conn_str = 'PG:host=localhost user=chrisg password=mypass dbname=geodata'
ds = ogr.Open(conn_str)
sql = "SELECT st_union(geom) FROM us.counties WHERE state = 'CA'"
lyr = ds.ExecuteSQL(sql)
vp.plot(lyr)
```

如果你想要执行此类操作但不是使用 PostGIS 或 SpatiaLite，不要担心，因为下一章你将学习如何在没有数据库的情况下完成它。

### 5.4. 利用过滤器

记得在第三章中，你将全球形状文件中的所有首都复制到一个新的形状文件中吗？你遍历形状文件中的每个要素，检查相应的属性，如果它是首都就复制该要素。如果想要选择的要素可以通过过滤器进行选择，整个过程可以变得容易得多。你还记得在第 4.2.4 节中引入的 `CopyLayer` 方法吗？作为提醒，它会将现有层复制到新的数据源中。你认为如何使用这个方法来执行类似于列表 3.3 中的代码，但更简单？思考一下这个问题，然后看看下一个例子：

```
ds = ogr.Open(r'D:\osgeopy-data\global', 1)
in_lyr = ds.GetLayer('ne_50m_populated_places')
in_lyr.SetAttributeFilter("FEATURECLA = 'Admin-0 capital'")
out_lyr = ds.CopyLayer(in_lyr, 'capital_cities2')
```

在这里，`CopyLayer` 的调用在 `ds` 数据源中复制了 `in_lyr`。在这种情况下，它恰好与原始层相同的数据源，但它可以是任何数据源。因为你已经在 `in_lyr` 上设置了属性过滤器，所以只有过滤后的要素被复制。这当然比逐个检查要简单得多。

如果你只想获取某些属性，可以使用通过 `ExecuteSQL` 创建的层。编写一个 SQL 查询以提取你想要的属性，并将结果复制到一个新的层中：

```
sql = """SELECT NAME, ADM0NAME FROM ne_50m_populated_places
         WHERE FEATURECLA = 'Admin-0 capital'"""
in_lyr2 = ds.ExecuteSQL(sql)
out_lyr2 = ds.CopyLayer(in_lyr2, 'capital_cities3')
```

到现在为止，你应该很明显，你可以通过尽可能利用过滤器和 `ExecuteSQL` 函数来简化你的生活。

### 5.5. 概述

+   属性过滤器可以用来根据属性值高效地选择特定的要素。

+   空间过滤器允许你通过使用边界多边形或边界框的坐标来根据要素的位置选择要素。设置空间过滤器时必须使用与要过滤的数据相同的空间参考系统。

+   空间和属性过滤器可以组合使用。

+   你可以使用 SQL 查询创建由多个层通过属性值连接而成的临时层。

+   一旦对象的所有者超出作用域，就不能再使用对象，所以如果你在失去要素句柄后还想使用几何体，确保你克隆了该几何体。如果你想访问层，始终保持数据源打开。如果你违反了这些规则之一，Python 将崩溃并燃烧。
