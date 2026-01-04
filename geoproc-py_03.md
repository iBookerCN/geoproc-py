## 第四章\. 使用不同的矢量文件格式

*本章涵盖*

+   选择矢量数据文件格式

+   使用各种矢量数据格式

+   检查数据源允许的编辑操作

如前一章所述，存在许多不同的矢量文件格式，它们并不总是可以互换的，至少在实用意义上是这样。某些格式比其他格式更适合某些用途。在本章中，您将了解这些差异以及它们的优缺点。

在格式方面，另一个考虑因素是使用 OGR 可以做什么和不能做什么。一般来说，处理一种类型与处理另一种类型相同，但有时打开数据源的方式可能不同。更大的问题是每个驱动程序的功能差异。例如，某些格式可以读取但不能写入，而其他格式可以创建但无法编辑现有数据。您还将学习如何确定您可以使用数据集做什么和不能做什么。

### 4.1\. 矢量文件格式

到目前为止，您只使用过 shapefiles，但还有许多其他矢量文件格式可供选择。您可能只会经常使用其中的一小部分，但您需要了解可用的选项。一些格式具有开放规范，并被许多不同的软件程序支持，而其他一些则使用较少。某些格式支持比其他格式更多的功能。大多数这些格式允许用户之间轻松传输，就像您可以将电子表格文件给其他人一样。然而，一些格式使用数据库服务器，这允许许多用户从中央位置访问和编辑相同的数据集，但有时会使数据从一个地方移动到另一个地方变得更加困难。

#### 4.1.1\. 基于文件的格式，如 shapefiles 和 geoJSON

我称之为*基于文件的格式*由一个或多个位于磁盘驱动器上的文件组成，可以轻松地从一处转移到另一处，例如从您的硬盘驱动器转移到另一台计算机或外部驱动器。其中一些是关系数据库，但设计得可以轻松移动（想想微软 Access 的关系数据库），因此在本讨论中被认为是基于文件的。其中一些格式具有开放标准，因此任何人都可以创建软件来使用它们，而其他一些则是专有的，并且仅限于较小的软件数量。开放格式的例子包括 GeoJSON、KML、GML、shapefiles 和 SpatiaLite。

空间数据也可以存储在 Excel 表格中，逗号分隔或制表符分隔的文件中，或其他类似格式，尽管这在只需要 x 和 y 坐标的点数据时最为常见。然而，大多数空间数据都是使用专门为 GIS 数据设计的格式存储的。这些格式中有几个是纯文本格式，这意味着您可以在任何文本编辑器中打开它们并查看它们，而其他一些则是二进制文件，需要能够理解它们的软件。

如前所述，纯文本文件的一个优点是你可以用文本编辑器打开它们并检查其内容。如果你愿意，甚至可以手动编辑它们，而不是使用 GIS 软件。列表 4.1 展示了一个 GeoJSON 文件的示例，其中包含瑞士的两个城市，日内瓦和洛桑，两者都表示为点。

##### 列表 4.1\. 一个包含两个特征的 GeoJSON 文件示例

```
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": { "NAME": "Geneva", "PLACE": "city" },
      "geometry": {
        "type": "Point",
        "coordinates": [ 6.1465886, 46.2017589 ]
      }

    },
    {
      "type": "Feature",
      "properties": { "NAME": "Lausanne", "PLACE": "city" },
      "geometry": {
        "type": "Point",
        "coordinates": [ 6.6327025, 46.5218269 ]
      }
    },
  ]
}
```

如果你没有完全理解这个示例，那没关系。这里的重点是你可以用文本编辑器打开和编辑文件，而不是使用 GIS 软件。例如，你可以轻松地纠正城市名称的拼写或调整一个点的坐标。在此话题上，值得一提的是，小型的 GeoJSON 文件在上传到 GitHub 时会自动渲染为交互式地图。这里展示的示例保存为 gist，在 [`gist.github.com/cgarrard/8049400`](https://gist.github.com/cgarrard/8049400)。如果你有 GitHub 账户，你可以将这个 gist 复制到自己的账户，进行修改，并立即看到结果。

如 GeoJSON、KML 和 GML 这样的纯文本格式，对于传输少量数据和网络应用来说很受欢迎，但它们在数据分析方面并不适用。一方面，这三种格式都允许在同一个数据集中存在不同的几何类型，而 GIS 软件并不真正欣赏这一点。例如，流行的 shapefile 格式的数据包含所有点、所有线或所有多边形，但不混合。因此，shapefile 可以包含道路（线）或城市边界（多边形），但不能两者兼有。另一方面，GeoJSON 文件可以在同一个数据集中包含所有三种几何类型的组合，例如前面提到的道路和城市边界，这些内容原本需要存在于两个不同的 shapefile 中。因为你只需要下载和处理一个文件，所以这是一个将数据传递给网络浏览器以便在地图上渲染的绝佳解决方案。然而，大多数 GIS 软件只期望有点、只有线或只有多边形，如果数据混合，则无法正确读取数据。如果你需要将数据加载到 GIS 软件，即使允许，也不要将多个几何类型组合到一个数据集中。

在进行数据分析时，纯文本格式可能存在一个更严重的问题，那就是它们没有像许多二进制格式那样的索引能力。索引用于快速搜索和访问数据。属性索引允许在特征属性字段中的值上进行搜索，例如，搜索具有超过 10 万人口的某个数据集中的所有城市。空间索引存储数据集中特征的空间位置信息，以便搜索可以限制在特定地理区域内的特征，例如，当你在更大规模的水文监测站数据集上叠加一个小流域多边形时。空间索引可以快速找到位于流域边界内的监测站。如果不存在适当的属性或空间索引，这两个操作（寻找大城市和寻找水文监测站）在大数据集中将会很慢。此外，空间索引可以帮助数据集更快地绘制，因为它们有助于找到位于视口内的特征。例如，如果你正在查看亚洲城市，并放大到日本，空间索引有助于更快地找到日本城市，同时忽略中国西部的城市。

在小数据集中，这些问题并不重要，但在大数据集中，它们却极为重要。某些格式有解决这些问题的方法。例如，尽管 KML 格式没有真正的空间索引，但它确实允许将数据集拆分为不同空间位置的不同文件。这允许在用户在地图上缩放和平移时加载更小的数据集，从而提高了渲染速度。

几种矢量数据格式在底层使用熟悉的基于桌面或个人关系型数据库软件。这是 Esri 个人地理数据库和 GeoMedia .mdb 文件的情况，它们使用 Microsoft Access 数据库来存储数据。另一个基于现有数据库格式的矢量格式示例是 SpatiaLite，它是 SQLite 数据库管理系统的一个空间扩展。这些矢量数据格式可以利用数据库软件中内置的功能，例如索引。底层数据库还对存储数据施加了更严格的规则。例如，数据集中的所有地理特征必须具有相同的几何类型和相同的属性字段集合。与非空间数据库可以包含多个表的方式类似，空间数据库可以包含多个数据集。尽管单个数据集限制为单个几何类型，但单个数据库文件可以包含多个数据集，每个数据集具有不同的几何类型和属性字段。这对于将相关数据集放在一起以及将它们从磁盘移动到磁盘来说很方便。图 4.1 显示了包含具有不同几何形状的多个数据集的单个 SpatiaLite 数据库文件的示意图。

##### 图 4.1\. 一个包含多个不同几何类型的 SpatiaLite 数据库示例。所有这些各种数据集都包含在一个易于携带的文件中。

![](img/04fig01.jpg)

其他矢量格式由多个文件组成，例如一直很受欢迎的 shapefile。这些数据集将几何形状、属性值和索引存储在单独的文件中。如果你将 shapefile 从一个位置移动到另一个位置，你需要确保移动所有必需的文件。其他需要多个文件的格式类型通过使用包含必要文件的专用文件夹来简化这个过程。与 shapefile 一样，你不需要了解任何关于单个文件的信息，但你不应该更改文件夹中的任何内容。使用这种系统的格式示例包括 Esri 网格和文件地理数据库。

这里没有提到许多其他矢量数据格式，但你现在应该对格式类型及其优缺点有所了解。

#### 4.1.2\. 多用户数据库格式，如 PostGIS

你已经看到，基于文件的格式有很多形状和大小，包括桌面关系数据库模型，如 SpatiaLite。这些格式的局限性之一是它们不允许多个人同时编辑，有时甚至使用特定的数据集。这就是多用户客户端-服务器数据库架构发挥作用的地方，因为数据存储在多个客户端可以通过网络访问的数据库中。用户从服务器访问数据，而不是在本地磁盘上打开文件。虽然这当然不是为每个人准备的，但它是一个从中央位置向许多用户提供数据的绝佳选择。如果数据经常更新或被许多不同的用户使用，这尤其有用，因为所有用户将立即能够访问更新后的数据。它还允许多个人同时编辑数据集，这在基于文件的格式中通常是不可能的。此外，在许多情况下，这些数据库系统的索引和查询能力在访问数据时提供了更快的性能。

空间数据最流行的客户端-服务器数据库解决方案包括带有 PostGIS 空间扩展的 PostgreSQL、ArcSDE、SQL Server 以及 Oracle Spatial 和 Graph。如果你想在你的电脑上托管数据，你需要投资这样的系统。我最喜欢的是 PostGIS ([www.postgis.net](http://www.postgis.net))，因为它开源，提供了一个功能丰富的环境，包含许多针对空间数据特定的函数、运算符和索引。即使有大量数据，你仍然可以获得良好的性能。虽然你不能压缩 PostGIS 数据集并通过电子邮件发送给同事，但它附带了一些导入和导出几种流行文件格式的小工具，并且运行查询并将数据导出到便携格式非常直接。PostGIS 不仅存储数据，你还可以用它进行许多类型的分析，而无需其他 GIS 软件。PostGIS 还支持栅格数据。

如果你不太熟悉关系数据库，那么设置这些系统之一并学习如何使用它可能需要付出努力。但如果你需要为多个用户提供同时访问数据的能力，那么它非常强大，值得在脑细胞上的投资。

### 4.2\. 处理更多数据格式

到目前为止，我们只处理了众多数据格式中的一种。尽管格式不同，基本原理没有变化。一旦打开数据源，读取数据基本上是相同的。但为了好玩，让我们看看支持多个层的几种格式，因为我们还没有这样做过。到目前为止，我们只使用数据源中的第一个和唯一一层，但如果存在多个层，你需要知道你感兴趣的那个层的名称或索引。通常，我会使用 ogrinfo 来获取这些信息，但鉴于这是一本关于 Python 的书，让我们编写一个简单的函数，该函数打开数据源，遍历层，并打印它们的名称和索引：

```
def print_layers(fn):
    ds = ogr.Open(fn, 0)
    if ds is None:
        raise OSError('Could not open {}'.format(fn))
    for i in range(ds.GetLayerCount()):
        lyr = ds.GetLayer(i)
        print('{0}: {1}'.format(i, lyr.GetName()))
```

这个函数接受数据源文件名作为参数，它首先执行的操作是打开文件。然后它使用`GetLayerCount`来找出数据源包含多少层，并循环多次。每次循环中，它使用`i`变量来获取对应迭代索引的层。然后它打印出层的名称及其索引。这个函数包含在 ospybook 模块中，你将在下面的示例中使用它来检查其他数据源。

#### 4.2.1\. SpatiaLite

让我们从 SpatiaLite 数据库开始。这种类型的数据源可以包含许多不同的层，所有层都有独特（并且希望是描述性的）名称。为了查看这一点，请在数据下载中的 natural_earth_50m.sqlite 文件中列出层：

```
>>> import ospybook as pb
>>> pb.print_layers(r'D:\osgeopy-data\global\natural_earth_50m.sqlite')
0: countries
1: populated_places
```

如你所见，数据集有两个层。你将如何获取 populated_places 层的句柄？嗯，你可以使用索引或层名，所以 `ds.GetLayer(1)` 和 `ds.GetLayer('populated_places')` 都可以行得通。然而，使用名称而不是索引可能更好，因为索引可能会在数据源中添加其他层时发生变化。为了证明这一点，尝试绘制层，这将显示代表世界各地城市的点，如图 4.2 所示。

##### 图 4.2\. natural_earth_50m.sqlite 中的 populated_places 层

![图片](img/04fig02.jpg)

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global\natural_earth_50m.sqlite')
>>> lyr = ds.GetLayer('populated_places')
>>> vp = VectorPlotter(True)
>>> vp.plot(lyr, 'bo')
```


**Ogrinfo**

GDAL 包含几个极其有用的命令行工具，实际上，你已经看到了如何使用 ogrinfo 来找出你的 OGR 版本支持的矢量数据格式。你也可以使用 ogrinfo 来获取有关特定数据源和层的详细信息。如果你传递一个数据源名称，它将打印出该数据源中包含的层列表：

```
D:\osgeopy-data\global>ogrinfo natural_earth_50m.sqlite
INFO: Open of `natural_earth_50m.sqlite'
      using driver `SQLite' successful.
1: countries (Multi Polygon)
2: populated_places (Point)
```

你还可以使用 ogrinfo 来查看层的元数据，甚至所有属性数据。以下示例将仅显示自然地球 SQLite 数据库中 countries 层的摘要（`-so`）。这包括范围、空间参考以及属性字段及其数据类型列表。第二个示例将显示层中第一个特征的全部属性值。

```
ogrinfo -so natural_earth_50m.sqlite countries
```

要显示具有 FID 为 1 的特征的全部属性值，你可以这样做，其中 `–q` 表示 *不打印元数据*，而 `–geom=NO` 表示 *不打印几何形状的文本表示*（这将非常长）。

```
ogrinfo -fid 1 -q -geom=NO natural_earth_50m.sqlite countries
```

有关 ogrinfo 的完整文档，请参阅 [`www.gdal.org/ogrinfo.html`](http://www.gdal.org/ogrinfo.html)。


#### 4.2.2\. PostGIS

那么，连接到数据库服务器，如 PostgreSQL 的 PostGIS 空间扩展呢？请注意一些额外的考虑因素，这些因素你不需要在本地文件中担心。你需要知道要使用的连接字符串，这涉及到主机、端口、数据库名称、用户名和密码。你还需要有权限连接到相关的数据库和表。如果你不是管理自己的数据库服务器，那么你可能需要与数据库管理员交谈，以设置所有这些。以下示例连接到由运行在我本地机器上的 PostgreSQL 实例提供服务的地理数据库。除非你费心安装 PostgreSQL 和 PostGIS，并设置数据库，否则它不会对你起作用。

```
>>> pb.print_layers('PG:user=chris password=mypass dbname=geodata')
0: us.counties
1: global.countries
2: global.populated_places
3: time_zones
```

你在这里看到四个层，但它们被分成三个不同的组，或称为模式。时区层位于默认模式中，县位于 *us* 模式，其余两个位于 *global* 模式。数据库的每个用户都可以访问不同的模式，甚至一个模式内的不同层，具体取决于数据库管理员如何设置安全设置。

如您所见，您可以使用 OGR 访问 PostGIS 数据库，但您可以使用 PostGIS 数据库做很多事情，这些内容本书并未涵盖。如果您想了解更多关于它的信息，可以看看由 Manning 出版的*PostGIS in Action*。

#### 4.2.3. 作为数据源的文件夹（shapefiles 和 CSV）

在某些情况下，OGR 会将整个文件夹视为数据源。两个例子是 shapefile 和逗号分隔的文本文件(.csv)驱动程序，它们可以用来打开单个文件或整个文件夹作为数据源。如果您使用文件夹，那么文件夹中的每个文件都被视为一个图层。如果一个文件夹包含多种文件类型，则使用 shapefile 驱动程序。例如，尝试列出 US 文件夹中的图层：

```
>>> pb.print_layers(r'D:\osgeopy-data\US')
0: citiesx020 (Point)
1: cities_48 (Point)
2: countyp010 (Polygon)
3: roadtrl020 (LineString)
4: statep010 (Polygon)
5: states_48 (Polygon)
6: volcanx020 (Point)
```

将此列表与文件夹内容进行比较，您会发现它列出了每个形状文件，但没有列出其他文件。然而，CSV 驱动程序比较挑剔，它希望文件夹中的所有文件都是 CSV 文件。尽管它不能与 US 文件夹一起工作，但它与 csv 子文件夹配合得很好。这意味着您不能打开一个包含大量其他文件的文件夹中的 CSV 文件吗？幸运的是，不是这样。您只需将 CSV 文件本身视为只有一个图层的单一数据源。您也可以通过提供.shp 文件名来用形状文件做同样的事情。

#### 4.2.4. Esri 文件地理数据库

在场的 Esri 用户可能期望在文件地理数据库中看到特征数据集被像 PostGIS 中的模式一样处理。如果是这样，您可能会失望，因为您看到的所有都是特征类名称。图 4.3 显示了在 ArcCatalog 中自然地球文件地理数据库的外观，但大比例尺特征数据集的名称并未包含在 OGR 使用的图层名称中。

##### 图 4.3. 在 ArcCatalog 中看到的 natural_earth 文件地理数据库

![](img/04fig03.jpg)

```
>>> pb.print_layers(r'D:\osgeopy-data\global\natural_earth.gdb')
0: countries_10m
1: populated_places_10m
2: countries_110m
3: populated_places_110m
```

幸运的是，您不需要特征数据集的名称来访问图层；特征类名称就足够了：

```
>>> ds = ogr.Open(r'D:\osgeopy-data\global\natural_earth.gdb')
>>> lyr = ds.GetLayer('countries_10m')
```

文件地理数据库有两个不同的驱动程序。您可以在 OGR 网站上了解更多关于它们之间的区别，但一个巨大的区别是，只读的 OpenFileGDB 驱动程序默认编译进 OGR，而读写 FileGDB 驱动程序则不是，因为它需要来自 Esri 的第三方库。如果有人给了您一个需要修改的文件地理数据库，但您没有访问 FileGDB 驱动程序的权限，您仍然可以使用 OpenFileGDB 驱动程序打开地理数据库并将数据复制到您可以编辑的格式。这可能不是最佳选择，但至少您有这个选项。例如，您可以将自然地球地理数据库中的 countries_110m 要素类复制到如下形状文件：

```
gdb_ds = ogr.Open(r'D:\osgeopy-data\global\natural_earth.gdb')
gdb_lyr = gdb_ds.GetLayerByName('countries_110m')
shp_ds = ogr.Open(r'D:\Temp', 1)
shp_ds.CopyLayer(gdb_lyr, 'countries_110m')
del shp_ds, gdb_ds
```

你之前还没有见过 `CopyLayer` 方法。这允许你轻松地将整个图层的所有内容复制到新的数据源或相同的数据源，但具有不同的图层名称。要使用它，你需要获取你想要复制的图层以及你想要保存副本的数据源。然后在对获取副本的数据源调用 `CopyLayer`，并传递原始图层和为新图层创建的名称。

如果你已经安装了 Esri FileGDB 驱动程序，你可以创建新的文件地理数据库，甚至特征数据集，尽管 OGR 不会显示特征数据集的名称。列表 4.2 展示了一个将数据源中的所有图层导入文件地理数据库中的特征数据集的功能，但请注意，这仅在你有 FileGDB 驱动程序的情况下有效。如果你在没有安装该驱动程序的情况下尝试使用此功能，你会收到一个错误消息，显示 AttributeError: ‘NoneType’ 对象没有属性 ‘CreateDataSource’。

##### 列表 4.2. 导入图层到文件地理数据库的功能

![075fig01_alt.jpg](img/075fig01_alt.jpg)

此函数需要三个参数：原始数据源的路径、文件地理数据库的路径以及要复制图层的特征数据集的名称。在打开原始数据源后，它会检查文件地理数据库是否存在。如果存在，则地理数据库将用于写入。如果不存在，则创建它。特征数据集使用图层创建选项指定，因此创建了一个包含单个 `FEATURE_DATASET` 选项的列表。之后，将遍历原始数据源中的所有图层，并将它们复制到地理数据库中，同时保持相同的图层名称（尽管如果地理数据库中发生命名冲突，它们将被重命名）。如果没有提供 `FEATURE_DATASET` 图层创建选项，则图层将被添加到文件地理数据库中，但将位于顶级而不是特征数据集中。

现在你有了这个函数，你可以将文件夹中的所有 shapefile 复制到地理数据库中，如下所示：

```
layers_to_feature_dataset(
    r'D:\osgeopy-data\global', r'D:\Temp\osgeopy-data.gdb', 'global')
```

如果你想要将特征类保存到地理数据库的顶级而不是特征数据集中，你可以修改此函数，使其在 `dataset_name` 参数为 `None` 或空字符串时不将选项列表传递给 `CopyLayer`。

#### 4.2.5. 网络特征服务

你还可以访问在线服务，例如 *Web Feature Services* (WFS)。让我们尝试使用由美国国家海洋和大气管理局 (NOAA) 托管的 WFS，该服务提供危险天气警报和咨询。首先获取可用图层的列表：

```
>>> url = 'WFS:http://gis.srh.noaa.gov/arcgis/services/watchWarn/' + \
...       'MapServer/WFSServer'
>>> pb.print_layers(url)
0: watchWarn:WatchesWarnings (MultiPolygon)
1: watchWarn:CurrentWarnings (MultiPolygon)
```

你可以像处理其他数据源中的图层一样遍历这些图层，但所有数据都是立即获取的，所以如果列表中有许多特征，可能会有相当大的延迟。看起来第二个图层只包含警告，比监视更严重，所以它应该有更少的数据。让我们找出第一个特征代表的是哪种类型的警告。我发现如果尝试使用 FID 与`GetFeature`一起使用，事情会崩溃，但你可以使用`GetNextFeature`来完成它：

```
>>> ds = ogr.Open(url)
>>> lyr = ds.GetLayer(1)
>>> feat = lyr.GetNextFeature()
>>> print(feat.GetField('prod_type'))
Tornado Warning
```

如果你只想获取前几个特征，我可以推荐一种更简单、更快的方法。只需在你的 URL 上添加一个`MAXFEATURES`参数，如下所示：

```
>>> url += '?MAXFEATURES=1'
>>> ds = ogr.Open(url)
>>> lyr = ds.GetLayer(1)
>>> lyr.GetFeatureCount()
1
```

你也可以使用 WFS 中的几何形状。图 4.4 展示了当我使用 VectorPlotter 在州上绘制 watchWarn:WatchesWarnings 层时的结果。

##### 图 4.4\. 来自 NOAA 网络特征服务的 WatchesWarnings 层。如果你绘制它，你的结果会有所不同，因为这个图层显示实时数据。

![图片](img/04fig04.jpg)

让我们做一些不同的事情——从 WFS 中保存实时数据，并使用它通过 Folium 构建一个简单的网络地图，Folium 是一个创建 Leaflet 地图的 Python 模块。如果你不知道 Leaflet 是什么，没关系，因为你不需要了解任何关于网络地图的知识来完成这个示例。不过，你首先需要安装 Folium。在我的 Windows 电脑上，我打开了一个命令提示符，并使用 pip 安装了 Folium 和 Jinja2（Folium 工作所需的另一个模块），如下所示：

```
C:\Python33\Scripts\pip install Jinja2
C:\Python33\Scripts\pip install folium
```

如果你不太熟悉通过 pip 安装 Python 模块，请参阅附录 A 中的安装说明。现在让我们看看示例脚本，它将代码分解成函数，以便代码可以轻松重用。列表 4.3 包含一个从 WFS 检索流量计数据并将其保存为 GeoJSON 的函数；一个创建显示这些流量计的网络地图的函数；一个获取几何形状的函数，以便地图聚焦于单个州而不是整个国家；以及几个辅助函数，用于格式化 WFS 请求和地图的数据。

##### 列表 4.3\. 从 WFS 数据创建网络地图

![图片](img/ch04ex03-0.jpg)

![图片](img/ch04ex03-1.jpg)

你可能可以理解`get_state_geom`函数的作用及其工作方式，因为你之前已经见过同样的过程。它接受一个州名作为参数，在图层中找到相应的特征，并返回克隆的几何形状。文件名是硬编码的，因为你假设这个州边界文件的位置不会改变。

两个辅助函数也很简单。`get_center`函数接受一个几何形状，获取其质心，然后以[y, x]列表的形式返回坐标。这个顺序可能看起来很奇怪，但这是 Folium 希望它们在地图中的顺序。

`get_bbox` 函数接受一个几何形状，并以 min_x,min_y,max_x,max_y 的格式返回其边界坐标作为字符串。这是 WFS 用于空间子集结果的格式，也是你如何将测量结果限制在州边界框内的方法。此函数利用字符串格式化规则重新排列 `GetEnvelope` 的结果，它返回一个几何形状的边界框（图 4.5）作为一个 [min_x, max_x, min_y, max_y] 列表。

##### 图 4.5。这条线是俄克拉荷马州的边界框。

![04fig05.jpg](img/04fig05.jpg)

现在我们来看一下稍微复杂一点的 `save_state_gauges` 函数。在这里，你将 WFS 的 URL 硬编码为返回高级水文预测服务观察到的河流水位数据的 URL。你还创建了一个包含要传递给 WFS 的参数的字典。正如你所知，`typeNames` 参数是要检索数据的层的名称。`version` 是要使用的 WFS 版本，而 `srsName` 指定你希望数据返回的坐标系。你可以在 WFS 的能力输出中看到此选项，你可以在服务 URL 的末尾附加 ?request=GetCapabilities 并在网页浏览器中访问它。例如，[`gis.srh.noaa.gov/arcgis/services/ahps_gauges/MapServer/WFSServer?request=GetCapabilities`](http://gis.srh.noaa.gov/arcgis/services/ahps_gauges/MapServer/WFSServer?request=GetCapabilities) 的部分输出如下：

```
<wfs:FeatureType>
    <wfs:Name>ahps_gauges:Observed_River_Stages</wfs:Name>
    <wfs:Title>Observed_River_Stages</wfs:Title>
    <wfs:DefaultSRS>urn:ogc:def:crs:EPSG:6.9:4269</wfs:DefaultSRS>
    <wfs:OtherSRS>urn:ogc:def:crs:EPSG:6.9:4326</wfs:OtherSRS>
    <snip>
</wfs:FeatureType>
```

从这里你可以看到默认的坐标参考系统 (`DefaultSRS`) 是 EPSG 4269，这恰好是使用 NAD83 基准的未投影数据。如果你现在还不明白，不用担心，因为你在第八章中会学到所有关于它的知识。你现在需要知道的是，网络地图库通常希望使用 WGS84 坐标，这对应于 EPSG 4326。幸运的是，这在能力输出中列为 `OtherSRS` 选项，所以你将其插入到参数字典中：

```
parms = {
    'version': '1.1.0',
    'typeNames': 'ahps_gauges:Observed_River_Stages',
    'srsName': 'urn:ogc:def:crs:EPSG:6.9:4326',
}
if bbox:
    parms['bbox'] = bbox
```

如果用户向该函数提供了 `bbox` 参数，你也需要将其插入到你的字典中。如果向 WFS 提供了 `bbox` 参数，它将返回该框内的要素，而不是返回所有要素。请记住，你的 `get_bbox` 函数根据几何形状的边界框创建一个正确格式的字符串。

创建这个字典并不是绝对必要的，因为你可以用与之前示例相同的方式构建你的查询字符串，但我认为使用字典可以使看到传递的参数更容易。使用 `urlencode` 函数很容易从字典中创建查询字符串，它会为你格式化一切。在 Python 2 中，这个函数位于 urllib 模块中，但在 Python 3 中位于 urllib.parse，这就是为什么你有一个 try/except 块中的下一步。你尝试使用 Python 2 函数创建查询字符串，但如果因为脚本是用 Python 3 运行的而失败，那么你就用 Python 3 的方式来做：

```
try:
    request = 'WFS:{0}?{1}'.format(url, urllib.urlencode(parms))
except:
    request = 'WFS:{0}?{1}'.format(url, urllib.parse.urlencode(parms))
```

在创建你的查询字符串之后，你使用它来打开与 WFS 的连接并获取层。不过，这次你想要将输出保存到本地文件中，所以你创建了一个空的 GeoJSON 数据源。数据源有一个 `CopyLayer` 函数，可以将现有的层复制到数据源中；这个现有的层可以完全来自另一个数据源。你使用这个函数将 WFS 中的数据复制到你的新 GeoJSON 文件中：

```
json_ds.CopyLayer(wfs_lyr, '')
```

`CopyLayer` 的第二个参数是新层的名称，但 GeoJSON 层没有名称，所以你传递一个空字符串。你也可以传递一个真实的层名称，但这并不会带来太多好处。当你的函数在创建层之后返回，数据源就会超出作用域，因此文件会自动关闭，这就是为什么你不需要在函数内部关闭它们的原因。

你最后编写的函数被称作 `make_map`。它需要一个状态名称以及输出 GeoJSON 和 HTML 文件的文件名。它还可以接受其他命名参数，这些参数会被传递给 Folium，这使得你可以在不担心它们的情况下传递可选的 Folium 参数：

```
def make_map(state_name, json_fn, html_fn, **kwargs):
    """Make a folium map."""
    geom = get_state_geom(state_name)
    save_state_gauges(json_fn, get_bbox(geom))
    fmap = folium.Map(location=get_center(geom), **kwargs)
    fmap.geo_json(geo_path=json_fn)
    fmap.create_map(path=html_fn)
```

基本轮廓在 图 4.6 中显示，但这个函数首先做的事情是获取感兴趣州份的几何形状。然后它获取几何形状的 `bbox` 并将其传递，包括输出 GeoJSON 文件名，到保存 WFS 数据到文件的函数。然后它创建一个以几何形状为中心的 Folium 地图，并使用用户可能传递的任何命名参数。记住，`**` 会将字典展开成键/值对，所以所有的参数都被当作是名为 `kwargs` 的展开字典来处理。你可以在 [`folium.readthedocs.org/en/latest/`](http://folium.readthedocs.org/en/latest/) 中阅读有关可选参数的信息。这个地图默认使用 OpenStreetMap 瓦片作为底图，但你也可以更改这一点。

##### 图 4.6\. `make_map` 函数中的任务

![04fig06_alt.jpg](img/04fig06_alt.jpg)

在创建基本地图之后，GeoJSON 文件的内容会被添加，并且地图会被保存到用户提供的 HTML 文件名中。剩下的就是使用它了。

```
os.chdir(r'D:\Dropbox\Public\webmaps')
make_map('Oklahoma', 'ok.json', 'ok.html',
         zoom_start=7)
```

我使用了一个 Dropbox 文件夹，这样我就可以通过 Dropbox 公共链接功能在网络上查看输出。如果你不使用网络服务器，直接从本地驱动器查看输出可能不会有太多运气。如果你没有可用的类似 Dropbox 的服务，请查看侧边栏了解如何在本地机器上启动简单的 Python 网络服务器。我想制作一个俄克拉荷马州的地图，我还将一个可选参数 `zoom_start` 传递给了 Folium。默认情况下，Folium 地图以 10 级缩放开始，这太近了，无法看到整个州。在这个例子中，7 级起始缩放效果会更好。


**Python SimpleHTTPServer**

Python 随带了一个简单的网络服务器，你可以用它来测试一些事情，尽管你可能不应该用它来生产网站。使用它的最简单方法是打开一个终端窗口或命令提示符，切换到包含你想要提供服务的文件的目录，然后从命令行调用服务器。

对于 Python 2：

```
D:\>cd dropbox\public\webmaps
D:\Dropbox\Public\webmaps>c:\python27\python -m SimpleHTTPServer
```

对于 Python 3：

```
D:\>cd dropbox\public\webmaps
D:\Dropbox\Public\webmaps>c:\python33\python -m http.server
```

这将在本地端口 8000 上启动一个网络服务器，因此你可以在网页浏览器中通过 http://localhost:8000/ 访问它。如果你启动服务器所在的文件夹中有一个名为 index.html 的文件（在这个例子中是 d:\dropbox\public\webmaps），那么该页面将自动显示。否则，将显示文件夹中的文件列表，你可以点击其中一个来查看它。俄克拉荷马州示例的 URL 将是 http://localhost:8000/ok.html。


运行脚本后，你可以获取 ok.html 的 Dropbox 公共链接并在网页浏览器中查看它。如果一切顺利，它看起来就像 图 4.7 一样。

##### 图 4.7\. 使用 GeoJSON 文件制作的简单 Folium 地图

![04fig07.jpg]

图 4.7 中的地图显示了流量计的位置，但除此之外，它并不太有用。更小的标记会更好，如果你点击标记，弹出窗口会提供计数值。不幸的是，我相信没有直接通过添加 GeoJSON 文件到地图上来实现这一功能的方法，但这并不难手动完成。让我们添加一个函数来制作自定义标记，以及几个辅助函数，然后更改 `make_map` 函数，使其使用这些而不是直接将 GeoJSON 添加到地图中。

##### 列表 4.4\. Folium 地图的自定义标记

![图片](img/ch04ex04-0.jpg)

![图片](img/ch04ex04-1.jpg)

在这里你首先需要设置要使用的颜色。这些来自该地图服务的在线图例，该图例可在 [`gis.srh.noaa.gov/arcgis/rest/services/ahps_gauges/MapServer/0`](http://gis.srh.noaa.gov/arcgis/rest/services/ahps_gauges/MapServer/0) 找到。`colors` 字典中的键是 `Status` 属性字段中的可能值，而值是描述颜色的十六进制字符串。

`get_popup` 函数通过将特征的属性字典展开，并将值插入到模板字符串中相应的占位符来创建一个 HTML 字符串。例如，`Location` 字段中的值将被插入到模板字符串中的“{location}”位置。

标记是在 `add_markers` 函数中创建的，该函数遍历 GeoJSON 图层并为图层中的每个点创建一个标记。这使用了 Folium 的 `circle_marker` 函数，它希望第一个参数是一个 [y, x] 列表。这是标记将在地图上放置的位置。你根据该位置的洪水状态使用了不同的颜色，并为标记添加了一个弹出窗口。`radius` 参数是标记的像素半径。你的标记比默认的要大一些。

最后的步骤是将 `make_map` 函数更改为调用 `add_markers` 而不是 `geo_json`，然后创建一个新的地图。这次你使用 Stamen Toner 瓦片而不是 OpenStreetMap，主要是因为这样标记更容易看到。你的输出应该看起来像 图 4.8，如果你点击一个标记，你会看到一个包含相关信息的弹出窗口。

##### 图 4.8\. 通过手动构建带弹出窗口的彩色标记创建的更美观的地图

![图片](img/04fig08_alt.jpg)

虽然这不是本书的主题，但我希望你喜欢这次对网络地图的短暂探索。如果你对这个主题一无所知，并且像我一样，你现在又有一个“要学习”的项目。

### 4.3\. 测试格式功能

如前所述，并非所有操作都适用于所有数据格式和驱动程序。除了尝试并祈祷你的代码不会崩溃之外，你如何找出你的数据允许什么操作？幸运的是，如果询问，驱动程序、数据源和图层都愿意传达这些信息。表 4.1 展示了你可以检查每种数据类型的哪些功能。

##### 表 4.1\. 用于测试功能的常量

| 驱动程序功能 | OGR 常量 |
| --- | --- |
| 创建新数据源 | ODrCCreateDataSource |
| 删除现有数据源 | ODrCDeleteDataSource |
| **数据源功能** | **OGR 常量** |
| 创建新图层 | ODsCCreateLayer |
| 删除现有图层 | ODsCDeleteLayer |
| **图层功能** | **OGR 常量** |
| 使用 GetFeature 读取随机特征 | OLCRandomRead |
| 添加新特征 | OLCSequentialWrite |
| 更新现有特征 | OLCRandomWrite |
| 支持高效的空间过滤 | OLCFastSpatialFilter |
| 具有高效的 GetFeatureCount 实现 | OLCFastFeatureCount |
| 具有高效的 GetExtent 实现 | OLCFastGetExtent |
| 创建新字段 | OLCCreateField |
| 删除现有字段 | OLCDeleteField |
| 在属性表中重新排序字段 | OLCReorderFields |
| 修改现有字段的属性 | OLCAlterFieldDefn |
| 支持事务 | OLCTransactions |
| 删除现有要素 | OLCDeleteFeature |
| 具有高效的 SetNextByIndex 实现 | OLCFastSetNextByIndex |
| 字符串字段的值保证是 UTF-8 编码 | OLCStringsAsUTF8 |
| 支持在获取要素数据时忽略字段，这可以加快数据访问速度 | OLCIgnoreFields |

要检查某个特定功能，你只需在驱动程序、数据源或层上调用`TestCapability`函数，并将表 4.1 中的一个常量作为参数传递。如果该操作允许，函数将返回`True`，如果不允许，则返回`False`。尝试使用此方法确定是否可以将新的 shapefiles 添加到文件夹中：

![图片](img/085fig01_alt.jpg)

如你或许能猜到的，当文件夹以写入方式打开时，你可以创建新层，但在只读方式打开时则不行。你如何使用这个信息来确保你不尝试做会导致错误的事情？你可以在尝试任何编辑之前修改你的代码以添加检查：

![图片](img/086fig01_alt.jpg)

如果不允许添加字段到层，这个片段将引发错误并停止继续。如果你需要，你可以捕获并处理这个错误，或者让它退出。如果你不想处理错误，事先检查的最大原因是在开始编辑之前确保所有编辑都是可能的。

例如，如果一个层支持编辑字段但不支持删除要素，而你想要同时进行这两项操作？如果你在删除要素之前编辑了字段，那么部分更改（字段编辑）将在你的代码尝试删除要素时崩溃之前发生。显然，如果你想要所有或没有更改，这是一个问题。如果你不介意部分更改，那么你可能不需要担心这个问题，但你可以通过事先检查功能并在你不被允许进行所有更改时停止操作来避免这个问题。

另一个选项是，如果你认为部分编辑是可以接受的，但仍然想要处理错误而不是让脚本崩溃，可以使用 OGR 异常。你不需要添加任何代码来测试功能，但你需要记得在脚本早期添加`ogr.Use-Exceptions()`。使用这种方法，尝试删除要素的尝试仍然会失败，但它会抛出一个你可以捕获的`RuntimeError`。

ospybook 模块中的一个函数`print_capabilities`会打印出驱动程序、数据源或层支持的功能。这是如何在 Python 交互式窗口中使用它的方法：

```
>>> driver = ogr.GetDriverByName('ESRI Shapefile')
>>> pb.print_capabilities(driver)
*** Driver Capabilities ***
ODrCCreateDataSource: True
ODrCDeleteDataSource: True
```

因为这个函数只打印出信息，所以你不能在代码中使用它来确定基于可用功能采取什么行动。不过，你可以在交互式窗口中使用它来确定对象上允许执行哪些操作。

### 4.4. 摘要

+   你选择使用的矢量文件格式可能取决于应用。你可能选择 GeoJSON 来制作网络地图，但使用 shapefiles 或 PostGIS 进行数据分析。

+   可能最受欢迎的数据传输格式是 shapefile，因为它简单，规范是公开的，并且已经存在很长时间了。

+   基于数据库的格式，如 SpatiaLite、PostGIS 和 Esri 地理数据库，通常比其他矢量格式更高效，并支持更多功能。

+   尽管打开各种数据源类型的语法不同，但一旦数据源打开，无论数据源如何，你都可以以相同的方式访问图层和功能。

+   数据源中的多个图层可能彼此不同。例如，它们可以具有不同的几何类型、属性字段、空间范围和空间参考系统。

+   你可以使用`TestCapability`来确定在你的数据集中允许哪些编辑。
