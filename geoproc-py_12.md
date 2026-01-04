## 第十三章. 数据可视化

*本章涵盖*

+   使用 matplotlib 快速绘制矢量数据

+   使用 matplotlib 绘制栅格数据

+   使用 Mapnik 创建地图

如你所注意到的，查看数据的能力是至关重要的。虽然你可以使用桌面 GIS 软件，如 QGIS，但有时在不需要在其他软件中打开的情况下看到你的数据会更好。这就是 `ospybook` 模块中 `VectorPlotter` 类背后的想法。其他时候你可能需要创建你数据的图像，比如快速且简单的图表来展示给同事，或者可能是一张更漂亮的地图，用于在线发布或提供给客户。这不是一本关于制图学的书（这很好，因为我在这方面有挑战），所以本章将展示以几种不同的方式显示数据的基本方法，但不会专注于使数据看起来漂亮的技术。你将了解如何使用 matplotlib 和 Mapnik 模块来绘制你的数据。如果你想得到一些漂亮的东西，你可能会选择 Mapnik，但 matplotlib 对于快速可视化来说非常出色。

### 13.1. Matplotlib

Matplotlib 是一个用于 Python 的一般用途绘图库，可以用于任何你能想到的图形。这个模块非常广泛，就像 NumPy 和 SciPy 一样，关于它已经写了很多本书。如果你对了解可以做什么有一个概述感兴趣，请查看 matplotlib 画廊中的示例，网址为 [`matplotlib.org/gallery.html`](http://matplotlib.org/gallery.html)。该画廊包含许多令人印象深刻的图表和图形示例，但我们更感兴趣的是空间数据，所以本节将专注于地理数据集的快速且粗略的绘图。实际上，`VectorPlotter` 类使用 matplotlib，你将学习该类如何绘制矢量数据的基本知识。

Matplotlib 有几个部分，但你与它交互最多以绘制数据的是 `pyplot`，这就是我们在这里要使用的。在导入时将其重命名为 `plt` 是一种惯例：

```
import matplotlib.pyplot as plt
```

你可以在交互式或非交互式模式下使用 `pyplot`。在 第三章 到 第七章 中，你从一个交互式控制台使用了一个 `VectorPlotter` 并立即看到了你图表的变化。这就是 matplotlib 在交互式模式下的工作方式。这种模式对于玩 matplotlib 和学习它是如何工作的来说非常方便。它也适用于交互式地探索数据。

默认情况下，绘图不是交互式的。这很有道理，因为对于没有用户输入就创建图形并保存到磁盘的脚本来说，交互性并不有帮助。然而，每条规则都有例外，你可能发现如果你在使用 `pylab` 模式下的 IPython 或是像 Spyder 这样的 IDE，那么交互模式默认是开启的。在交互模式下，图形会自动显示给用户，但如果你想在非交互模式下显示图形，那么你必须在将所有图形添加到你的图形中之后调用 `plt.show()` 方法。这将停止脚本的执行，直到用户关闭图形窗口。你可能想使用交互模式，以便用户可以看到图形的创建过程，但你可能不会有什么好运，因为当脚本结束时，图形窗口会消失。用户可能会在图形创建过程中看到部分图形，但如果脚本在图形完成时立即结束，那么用户可能永远没有机会看到最终产品。

如果你想要开启交互模式，无论是从脚本还是控制台，请使用以下命令：

```
plt.ion()
```

你可以使用 `plt.ioff()` 将交互模式关闭。

#### 13.1.1\. 绘制矢量数据

你可能会惊讶地发现绘制矢量数据并不那么困难。毕竟，数据由 x 和 y 坐标组成。首先，你将看到如何使用 `plot` 函数绘制点、线和多边形，然后你将学习如何绘制形状文件。一旦你能做到这一点，你将学习如何在甜甜圈多边形这种特殊情况下创建孔洞，以便在需要时其他数据可以显示出来。`plot` 函数有很多选项，其中大多数在这里将被忽略，但你可以在[`matplotlib.org/api/pyplot_api.html#matplotlib.pyplot.plot`](http://matplotlib.org/api/pyplot_api.html#matplotlib.pyplot.plot)找到的在线文档中了解它们。这个函数至少需要 x 和 y 坐标的列表。如果你只提供这些，那么将使用这些坐标和 matplotlib 颜色周期中的一个颜色绘制一条线。例如，以下代码绘制了 y = x² 的线，如图 13.1 所示：

```
import matplotlib.pyplot as plt

x = range(10)
y = [i * i for i in x]
plt.plot(x, y)
plt.show()
```

##### 图 13.1\. 一个简单的线图

![](img/13fig01.jpg)

你可以通过提供标记说明来指定颜色并将线条转换为一系列点，如下面的示例所示。在这种情况下，`'ro'` 表示应该绘制红色圆圈而不是默认的线条。`markersize` 参数使得点比默认情况下更大。（不要忘记调用 `plt.show()` 来绘制每个这些图形。）

```
plt.plot(x, y, 'ro', markersize=10)
```

此代码的结果显示在图 13.2 中。你也可以通过传递 x 和 y 值而不是值列表来绘制单个点。你可能认为坐标就足够了，但你必须提供一个标记符号，如 `'ro'`，否则它仍然试图画线。因为一个点不足以提供画线的足够信息，你最终会得到一个空白的图。

##### 图 13.2\. 一个简单的点图

![图片](img/13fig02.jpg)

因为多边形是闭合的线条，你可以用与画线相同的方式画一个空心多边形。确保第一组和最后一组坐标相同，这样多边形才是闭合的。例如，以下代码片段在每个列表的末尾添加一个 0，以便从图 13.1 绘制一条线回到原点。此外，使用名为 `lw` 的命名参数来改变线宽（`lw` 是 `linewidth` 的缩写，你也可以使用）。结果在图 13.3 中显示。

##### 图 13.3\. 一个简单的闭合线条图

![图片](img/13fig03.jpg)

```
x = list(range(10))
y = [i * i for i in x]
x.append(0)
y.append(0)
plt.plot(x, y, lw=5)
```

信不信由你，你现在几乎已经知道了制作简单矢量数据图所需的所有知识，前提是你记得在前面章节中学到的知识。要绘制图层中的特征，打开它，然后对于每个特征，获取几何坐标并像这里一样绘制它们。让我们用全球陆地形状文件来试一试。这个特定数据集很方便，因为所有的几何形状都是简单多边形，你不需要担心多边形。混合中有一个甜甜圈多边形，但现在你可以忽略它，并绘制外环。对于每个特征，从其几何形状中获取第一个环，然后从那里获取坐标。记住，坐标以一对列表的形式出现，所以 `zip` 函数很有用，因为你可以用它来创建两个单独的 x 和 y 坐标列表。以下列表演示了这种模式，并导致了一个类似于图 13.4A 的图。

##### 图 13.4\. 使用闭合线条绘制大陆的两种图。图 A 将轴设置为相等，比例正确，与使用默认轴限制的图 B 不同。

![图片](img/13fig04_alt.jpg)

##### 列表 13.1\. 绘制简单多边形

![图片](img/290fig01_alt.jpg)

列表中注意到的细节尚未提及。为了使你的空间图看起来正确，你需要将轴单位设置为相等。如果你取消注释这一行，你最终会得到一个更类似于图 13.4B 的图。默认情况下，数据会被拟合到可用空间中，以便数据填满整个空间。单个单位覆盖的距离在每个轴上可能不同。如果你仔细观察图的部分 B，你会看到水平轴的范围从 -200 到 200，但垂直轴的范围从 -100 到 100，尽管它们在纸上占用的空间相同。设置轴单位相等可以解决这个问题。

正如您所看到的，绘制简单的多边形并不困难。处理多边形和多边形环增加了代码的复杂性，但仍然是完全相同的过程。在多边形的情况下，您需要遍历多边形中的每个多边形，然后对于每个多边形（无论是否来自多边形），遍历环并绘制每一个。以下列表展示了为 countries 形状文件显示此过程，它为您提供了类似于图 13.5 的图表。

##### 图 13.5\. 使用封闭线绘制国家，但考虑到多边形和孔

![](img/13fig05.jpg)

##### 列表 13.2\. 绘制多边形

![](img/ch13ex02-0.jpg)

![](img/ch13ex02-1.jpg)

这个例子将事物分解成几个函数，以便更容易处理。`plot_polygon` 函数遍历多边形的环，并绘制每一个环。另一个函数 `plot_layer` 打开数据源，获取由可选的 `layer_index` 参数指定的层，并遍历所有要素，绘制它们的几何形状。如果几何形状是多边形，它将其传递给 `plot_polygon`，但如果它是多边形，它将每个多边形部分单独传递给 `plot_polygon`。这两个函数都允许您使用 `**kwargs` 传递由 matplotlib `plot` 函数使用的可选参数（见侧边栏）。

这些函数使绘制形状文件变得容易，因为您只需传递文件名和符号给 `plot_layer`，设置您的坐标轴为相等，然后显示图表。此列表还展示了如何关闭不需要的刻度标记，如果您不想它们与坐标轴一起绘制。


**在函数中使用 **kwargs**

与您使用单个星号将列表分解成单独的值，以便作为有序参数传递给函数的方式相同，您可以使用双星号将字典分解为命名参数。例如，如果函数可以接受各种可选参数，您可以创建一个包含您想要使用的参数的字典，其中参数名称作为键，然后将该字典传递给函数，而不是逐个传递每个参数。这种行为对于通过您的函数将参数传递给另一个函数非常有用。

例如，matplotlib 的 `plot` 函数接受大量可选参数，用于控制输出。使用列表 13.2 中的 `plot_polygon` 和 `plot_layer` 函数时，使用这些参数会很方便，但那些函数没有必要担心可选参数。它们只需要在需要时将它们传递给 `plot`。为此，将一个以 `**` 前缀开始的变量作为函数的最后一个参数添加。按照惯例，这个变量被称为 `kwargs`，但您可以称其为任何您想要的名称。然而，它必须是最后一个参数。然后您可以将其传递给其他函数，最终用户提供的参数会到达预期的函数。


你可能还想绘制除了多边形之外的线条和点，所以创建两个额外的简单函数来绘制这些几何类型，并在`plot_layer`中添加一些额外的条件语句。以下列表显示了额外的代码，以及图 13.6 的输出示例。

##### 图 13.6\. 使用基本线条和点绘制的国家、河流和城市

![](img/13fig06.jpg)

##### 列表 13.3\. 绘制线条和点

![](img/ch13ex03-0.jpg)

![](img/ch13ex03-1.jpg)

这个列表中没有新的概念，只有新的代码。你扩展了`plot_layer`函数，使其调用正确的线条、多线条、点和多点的函数。然后在列表的末尾，你使用更新的函数再次绘制国家轮廓，但你还添加了主要河流和大型城市。你还利用`**kwargs`传递城市点的标记大小，这样它们就不会绘制得太大以至于隐藏图中的其他特征。

到目前为止，你在绘图时将多边形当作闭合线条处理。如果你想用颜色填充它们怎么办？你可以通过将你的`plot_polygon`函数更改为使用 matplotlib 的`fill`函数而不是`plot`来实现这一点，如下所示：

```
def plot_polygon(poly, symbol='w', **kwargs):
    """Plots a polygon using the given symbol."""
    for i in range(poly.GetGeometryCount()):
        x, y = zip(*poly.GetGeometryRef(i).GetPoints())
        plt.fill(x, y, symbol, **kwargs)
```

现在的`symbol`参数应该是一个用于填充的颜色，所以使用`y`代表黄色会导致图 13.7 中的大陆被填充。

##### 图 13.7\. 图 13.6 的重复，但闭合线条被填充了颜色

![](img/13fig07.jpg)

这种方法的唯一问题是，如果多边形内部有孔，它们将被错误地绘制，因为孔将被使用相同的填充颜色绘制。你可以通过只使用填充颜色绘制第一个环，而使用白色绘制后续的环来修复这个问题，但这不会创建一个孔，因为下面的东西不会显示出来。如果你需要真正的孔，你可以使用 matplotlib 的`PathPatch`，但这比你之前所做的工作要复杂一些。要绘制一个多边形，你不仅需要顶点坐标，还需要一组代码来表示是否绘制线条或将笔移动到该位置。你使用这些信息来创建一个`Path`，然后从该`Path`创建一个`PathPatch`。`PathPatch`是你要添加填充颜色的对象。一旦有了这个，你还需要将其添加到图中。例如，以下代码绘制了图 13.8 中显示的实心红色三角形：

```
import matplotlib.pyplot as  plt
from matplotlib.path import Path
import matplotlib.patches as patches
coords = [(0, 0), (0.5, 1), (1, 0), (0, 0)]
codes = [Path.MOVETO, Path.LINETO, Path.LINETO, Path.LINETO]

path = Path(coords, codes)
patch = patches.PathPatch(path, facecolor='red')
plt.axes().add_patch(patch)
plt.show()
```

##### 图 13.8\. 简单的补丁多边形

![](img/13fig08.jpg)

第一段代码是`MOVETO`，意味着笔应该移动到第一组坐标而不绘制任何东西。如果你已经绘制了其他东西，并且不想将前一个路径的最后一个点与当前路径的第一个点连接起来，这很有意义。`LINETO`代码对应于你的其余坐标，意味着点将被连接。一旦创建了路径，就可以使用它来创建补丁，补丁可以被填充。需要将补丁添加到图的绘制区域，这被称为*坐标轴*（它反过来包含 x 轴和 y 轴）。

在补丁上打孔时，创建路径与之前相同，但使用`MOVETO`代码移动到孔的第一组坐标，然后以与外环相反的方向添加顶点，以指示应创建一个孔。如果外环的坐标是顺时针顺序，则孔的坐标必须是逆时针顺序。例如，你可以这样在你的早期三角形中打孔：

![图片](img/295fig01_alt.jpg)

一旦你有了两个列表或 NumPy 数组中的所有坐标和代码，你就可以像之前一样使用它们来创建一个带有孔的补丁，如图 13.8 中所示。以下列表将此过程应用于空间数据，以绘制如图 13.9 所示的世界国家图。

##### 图 13.9：用补丁而不是线条绘制的国家

![图片](img/13fig09.jpg)

##### 列表 13.4：将世界国家绘制为补丁

![图片](img/ch13ex04-0.jpg)

![图片](img/ch13ex04-1.jpg)

此列表包含一些有用的函数。第一个函数`order_coords`检查坐标是否按请求的顺序排列，如果不按顺序则重新排列它们。函数中的大部分代码实现了一个确定顺序的算法。一旦确定了顺序，它就会与请求的顺序进行比较，如果它们不同，则反转坐标。

此外，一个名为`make_codes`的简单函数创建了一个适当长度的`LINETO`代码列表，第一个被更改为`MOVETO`，以便可以开始新的路径。

最后一个函数将多边形作为补丁绘制。此函数首先创建一个顺时针顺序的外环坐标列表，以及相应的代码列表。然后它遍历可能存在的任何内环，并为每个内环创建一个逆时针顺序的坐标列表和代码列表。然后它将内环的坐标和代码追加到主列表的末尾。一旦处理完所有环，它就创建一个补丁并将其添加到图中。

代码的主体部分简单地遍历形状文件中的特征，并对每个多边形调用`plot_polygon_patch`函数，包括多边形内的多边形。在绘制图之前，不要忘记将坐标轴设置为`equal`，否则 x 轴和 y 轴可能只会从 0 到 1，你最终会看到一个空白的图。

##### 动画

你可以通过动画化你的图表来获得更多的乐趣。要了解如何实现，你将动画化第七章中章节 7 中一只信天翁的移动。让我们首先根据 GPS 数据配置图表的范围：

```
ds = ogr.Open(r'D:\osgeopy-data\Galapagos')
gps_lyr = ds.GetLayerByName('albatross_lambert')
extent = gps_lyr.GetExtent()
fig = plt.figure()
plt.axis('equal')
plt.xlim(extent[0] - 1000, extent[1] + 1000)
plt.ylim(extent[2] - 1000, extent[3] + 1000)
plt.gca().get_xaxis().set_ticks([])
plt.gca().get_yaxis().set_ticks([])
```

你获取 GPS 数据层的范围，然后使用它来设置图表的 x 和 y 限制，除了在每个方向上添加 1,000 米以在你要显示的数据周围添加一些缓冲区。你还关闭了刻度标记。你可能想在图表中添加陆地，因为 GPS 位置没有上下文的话并不太有趣。你可以使用你的`plot_polygon`函数来做这件事：

```
land_lyr = ds.GetLayerByName('land_lambert')
row = next(land_lyr)
geom = row.geometry()
for i in range(geom.GetGeometryCount()):
    plot_polygon(geom.GetGeometryRef(i))
```

现在，你已经准备好添加动画数据了，但你需要将其存储在某个地方，以便动画例程可以访问它。你有多种方法可以设置它，但在这个例子中，你将把 x,y 坐标对存储在一个列表中，相应的时间戳存储在另一个列表中：

```
timestamps, coordinates = [], []
gps_lyr.SetAttributeFilter("tag_id = '2131-2131'")
for row in gps_lyr:
    timestamps.append(row.GetField('timestamp'))
    coordinates.append((row.geometry().GetX(), row.geometry().GetY()))
```

你遍历带有标签`'2131-2131'`的动物的所有特征，将时间戳添加到一个列表中，并将包含坐标的元组添加到另一个列表中。你将使用坐标来动画化一个点，并使用时间戳来显示当前时间。你需要初始化点和时间戳注释，让我们来做这件事：

```
point = plt.plot(None, None, 'o')[0]
label = plt.gca().annotate('', (0.25, 0.95), xycoords='axes fraction')
label.set_animated(True)
```

在这里，你通过没有坐标的绘图来初始化点。`plot`函数返回一个对象列表，但在这个例子中，列表中只有一个项目，因为你只绘制了一个点。你从列表中获取那个点图形并将其存储在`point`变量中。然后你在当前轴上创建一个空的注释对象（`gca`是“get current axes”的缩写）。将可选的`xycoords`参数设置为`'axes fraction'`允许你使用百分比而不是像素或地图坐标来指定注释的位置。注释将位于轴的四分之一处（0.25）并且靠近顶部（0.95）。你还告诉注释它将被动画化，这将使文本变化更加平滑。

现在，你需要编写一个简单的函数，告诉动画将要改变哪些项目，即你的点和标签。如果你在这个函数中不将点坐标设置为`None`，那么在动画中始终有一个点位于第一个位置，即使另一个点正在移动。

```
def init():
    point.set_data(None, None)
    return point, label
```

你还需要编写最后一个函数，该函数用于移动点并更改标签。这个函数的第一个参数是一个计数器，它自动传递给它，指定当前正在处理的动画迭代次数。其余的参数由你决定。它需要接受将要改变的对象以及任何需要改变它们的数据。就像`init`函数一样，这个函数必须返回改变的对象。

```
def update(i, point, label, timestamps, coordinates):
    label.set_text(timestamps[i])
    point.set_data(coordinates[i][0], coordinates[i][1])
    return point, label
```

该函数使用计数变量`i`从列表中提取正确的时间戳和坐标。它将标签的文本更改为时间戳，并将点的坐标设置为从 shapefile 中保存的值。然后它返回点和标签，因为它们已经改变。

接下来，让我们使用 matplotlib 中的`FuncAnimation`函数运行动画。该函数需要两个参数：动画将运行的 matplotlib 图形对象以及告诉动画如何进行的函数。`frames`参数是计数变量，它可以是值列表，或者在本例中，是您希望动画运行次数的数量。`init_func`参数是您编写的初始化函数。如果您不提供此参数，则动画的第一个结果将被用于初始化，并且在整个动画过程中保持不变。如果您的动画函数需要除计数器之外的其他参数，您需要使用`FuncAnimation`的`fargs`参数提供它们。如果`blit`为`True`，则只重新绘制图表中已更改的部分，这将加快速度。`interval`参数是帧之间的毫秒数，而`repeat`参数告诉它是否重复动画或运行一次后停止。

```
import matplotlib.animation as animation
a = animation.FuncAnimation(
    fig, update, frames=len(timestamps), init_func=init,
    fargs=(point, label, timestamps, coordinates),
    interval=25, blit=True, repeat=False)
plt.show()
```

如果动画可以嵌入到论文中那就太好了，但这是不可能的，所以您需要自己运行代码来看到它的实际效果。您应该注意，在这段代码中没有任何东西会强制使经过的时间保持恒定速度。如果两个连续的 GPS 定位点相隔三天，它们将被视为相隔仅一小时的两个点。解决这个问题的一种方法是将时间戳四舍五入到最近的整点，并确保`timestamps`和`coordinates`列表中每小时都有条目。如果没有对应特定时间的坐标，则在列表中放入一个无效值。当您更新动画时，只有当坐标有效时才更新点的位置。下面是一个四舍五入时间戳的函数：

```
from datetime import datetime, timedelta
def round_timestamp(ts, minutes=60):
    ts += timedelta(minutes=minutes/2.0)
    ts -= timedelta(
        minutes=ts.minute % minutes, seconds=ts.second,
        microseconds=ts.microsecond)
    return ts
```

如果您为`minutes`参数使用默认值 60，函数将四舍五入到最近的整点。在这种情况下，它将 30 分钟加到时间戳上，所以如果原始时间是 11:27:14.01，新时间是 11:57:14.01。然后它计算时间戳分钟值除以您想要四舍五入的分钟数的余数。在这种情况下，这个值是 57，因为 57 不能整除 60，整个值就是余数。然后，将时间戳的秒数和微秒数加到这个值上，所以您有 57:14.01，然后从这个值中减去结果。现在时间戳是 11:00 整，这是最接近 11:27:14.01 的整点。

现在您可以使用四舍五入时间戳了，让我们用数据集的第一组值初始化`timestamps`和`coordinates`列表：

```
gps_lyr.SetAttributeFilter("tag_id = '2131-2131'")
time_format = '%Y-%m-%d %H:%M:%S.%f'
row = next(gps_lyr)
timestamp = datetime.strptime(row.GetField('timestamp'), time_format)
timestamp = round_timestamp(timestamp)
timestamps = [timestamp]
coordinates = [(row.geometry().GetX(), row.geometry().GetY())]
```

现在，你可以遍历其余的功能并填写你的列表。获取每一行的戳记并与其在 `timestamps` 列表中的最后一个进行比较。继续向列表中添加新的戳记，直到最后一个等于特征中的戳记，同时，你也可以将一个虚假的坐标集添加到该列表中。当列表中的最后一个戳记等于行的戳记时，循环将停止，这样你就可以用特征的坐标覆盖最后一个虚假坐标集，它们将与正确的戳记匹配。

```
hour = timedelta(hours=1)
for row in gps_lyr:
    timestamp = datetime.strptime(row.GetField('timestamp'), time_format)
    timestamp = round_timestamp(timestamp)
    while timestamps[-1] < timestamp:
        timestamps.append(timestamps[-1] + hour)
        coordinates.append((None, None))
    coordinates[-1] = (row.geometry().GetX(), row.geometry().GetY())
```

你唯一需要做的另一件事就是修改你的 `update` 函数，使其只有在存在有效坐标时才移动点。如果你不这样做，当没有特定时间的坐标时，点将会消失，因为它们会被设置为 `None`。

```
def update(i, point, label, timestamps, coordinates):
    label.set_text(timestamps[i])
    if coordinates[i][0] is not None:
        point.set_data(coordinates[i][0], coordinates[i][1])
    return point, label
```

现在，你可以像以前一样运行动画，但时间增量将是恒定的，这更有意义。

如果你安装了适当的软件，你还可以将动画保存为视频文件。例如，我安装了 FFmpeg ([www.ffmpeg.org](http://www.ffmpeg.org))，所以只要 `ffmpeg` 在我的 PATH 环境变量中，我就可以像这样保存动画：

```
a.save('d:/temp/albatross.mp4', 'ffmpeg')
```

如果你没有保存软件但仍然想查看结果，Galapagos 数据文件夹中有一个保存的版本。

#### 13.1.2\. 绘制栅格数据

你还可以使用 matplotlib 来绘制栅格数据。制作一个简单的栅格图非常容易，因为你不需要担心坐标，而且恰好有一个用于显示包含在 NumPy 数组中的数据的函数。让我们从一个小的图像开始，使用默认的颜色渐变来绘制它，如图 图 13.10A 所示。

##### 图 13.10\. 圣海伦斯山的同一数字高程模型的两个图。图 A 使用默认的颜色渐变（从蓝色渐变到红色），而图 B 使用灰度颜色渐变。

![](img/13fig10_alt.jpg)

```
ds = gdal.Open(r'D:\osgeopy-data\Washington\dem\sthelens_utm.tif')
data = ds.GetRasterBand(1).ReadAsArray()
plt.imshow(data)
plt.show()
```

如你所见，你所要做的就是像以前一样读取栅格数据到一个 NumPy 数组中，然后将该数组传递给 `imshow` 函数，你就有了一个图表。你可能不喜欢默认的颜色渐变，但你可能找到一个你喜欢的内置渐变。如果没有，你可以创建自己的渐变，尽管你在这里不会学习如何做到这一点。要使用颜色图，将颜色图名称传递给 `imshow` 作为 `cmap` 参数，就像这样 (图 13.10B)：

```
plt.imshow(data, cmap='gray')
```


##### 小贴士

到目前为止，你可以看到 matplotlib 颜色图列表在 [`wiki.scipy.org/Cookbook/Matplotlib/Show_colormaps`](http://wiki.scipy.org/Cookbook/Matplotlib/Show_colormaps)。


如果你想绘制一个大图像，你不应该读取整个波段并尝试绘制它。使用金字塔层之一会更好，因为它们占用的内存更少，绘制速度也更快。您需要选择适当的概述级别，以便在不降低性能的情况下获得所需的分辨率。以下是一个从图像中检索概述数据的函数，尽管它没有检查用户是否请求了有效的概述级别。

##### 列表 13.5\. 获取概述数据的函数

```
def get_overview_data(fn, band_index=1, level=-1):
    """Returns an array containing data from an overview.

    fn         - path to raster file
    band_index - band number to get overview for
    level      - overview level, where 1 is the highest resolution;
                 the coarsest can be retrieved with -1
    """
    ds = gdal.Open(fn)
    band = ds.GetRasterBand(band_index)

    if level > 0:
        ov_band = band.GetOverview(level)
    else:
        num_ov = band.GetOverviewCount()
        ov_band = band.GetOverview(num_ov + level)
    return ov_band.ReadAsArray()
```

该函数要求用户提供栅格文件的路径，以及可选的波段号和概述级别。如果未提供可选参数，它将返回第一波段的最低级概述。尝试使用此函数绘制 Landsat 波段的最低分辨率概述：

![](img/302fig01_alt.jpg)

如图 13.11A 所示，这导致图像非常暗，在这种情况下，至少很难区分任何东西。如果你没有屏蔽掉等于 0 的像素，它甚至可能看起来更糟。如果没有这一步，你会看到一个矩形，其中所有不属于卫星图像的外围像素都被绘制为黑色。

##### 图 13.11\. 同一 Landsat 波段的两个绘图。绘图 A 使用默认设置，但绘图 B 使用拉伸数据以获得更好的对比度。

![](img/13fig11_alt.jpg)

由于图 13.11A 中的对比度不足，现在是拉伸数据以使其看起来更好的完美时机。一种常见的*标准差拉伸*方法，它保留均值一个或多个标准差（通常为两个）内的像素值，并将该范围之外的所有值设置为包含的最小或最大值，如图图 13.12 所示。然后，为了绘图，将值拉伸到 0 和 1 之间，因为这是 matplotlib 所希望的。

##### 图 13.12\. 数据极端值裁剪的说明，然后所有数据值都在 0 和 1 之间拉伸

![](img/13fig12_alt.jpg)

要实现这一点，找出所需的均值所需的标准差的最小和最大截断值，然后将它们分别作为`vmin`和`vmax`参数传递给`imshow`。数据将自动为您拉伸，但您需要提供这些裁剪值，如下所示：

```
mean = np.mean(data)
std_range = np.std(data) * 2
plt.imshow(data, cmap='gray', vmin=mean-std_range, vmax=mean+std_range)
```

图 13.11B 以这种方式拉伸，显然比未拉伸版本的数据可视化更好。

您还可以将三个波段作为红色、绿色和蓝色绘制，并可选地添加第四个 alpha 波段。在这种情况下，您需要将波段堆叠成一个三维数组，并将其传递给`imshow`。与单个波段不同，在这种情况下，使用掩码数组过滤掉边缘的零不起作用，所以目前你只能忍受黑色边缘。以下代码片段使用三个波段创建类似于 13.13A 的图像：

```
os.chdir(r'D:\osgeopy-data\Landsat\Washington')
red_fn = 'p047r027_7t20000730_z10_nn30.tif'
green_fn = 'p047r027_7t20000730_z10_nn20.tif'
blue_fn = 'p047r027_7t20000730_z10_nn10.tif'
red_data = get_overview_data(red_fn)
green_data = get_overview_data(green_fn)
blue_data = get_overview_data(blue_fn)
data = np.dstack((red_data, green_data, blue_data))
plt.imshow(data)
```

再次强调，那张图片太暗，无法使用。不幸的是，如果你在绘制多个波段，扩展数据会稍微复杂一些，因为使用 `vmin` 和 `vmax` 的自动缩放只适用于单个波段。你需要自己规范化数据。以下函数对包含在 NumPy 数组中的数据进行标准差扩展，然后将在 0 到 1 之间缩放结果。

##### 列表 13.6\. 扩展和缩放数据的功能

```
def stretch_data(data, num_stddev):
    """Returns the data with a standard deviation stretch applied.

    data       - array containing data to stretch
    num_stddev - number of standard deviations to use
    """
    mean = np.mean(data)
    std_range = np.std(data) * 2
    new_min = max(mean - std_range, np.min(data))
    new_max = min(mean + std_range, np.max(data))
    clipped_data = np.clip(data, new_min, new_max)
    return clipped_data / (new_max - new_min)
```

与基于所需标准差数量的均值找到适当的距离不同，这个函数确保使用的值不小于最小值或大于最大数据值。例如，如果你有从 0 到 255 范围的 8 位数据，平均值是 43，标准差是 24，那么从均值减去两个标准差后，下限将是 -5。然而，可能的最小值是 0，你不想使用不可能的值来规范化你的数据，这就是为什么函数会检查以确保边界不会超出潜在值的范围。确定边界后，它们将与 `np.clip` 函数一起使用，该函数将所有小于 `new_min` 的值替换为 `new_min`，并将所有大于 `new_max` 的值替换为 `new_max`，就像在图 13.12 中展示的那样。然后，结果数据从 0 到 1 缩放。现在你可以使用这个函数适当地缩放每个波段。

由于你自己在缩放这些数据，你可以利用 alpha 通道来去除边缘的黑色。对于这张特定的图像，你可以假设如果所有三个波段都包含 0，那么像素是边缘。alpha 波段也应该包含 0，这意味着它是完全透明的。其他像素在 alpha 波段中应该有 1，这样它们将以全不透明度绘制。将这个 alpha 波段添加到你的三维堆栈中，如下面的代码片段所示，当你绘制它时，结果将类似于图 13.13B。

##### 图 13.13\. 同一张三波段 Landsat 图像的两个绘图。绘图 A 使用默认设置，但绘图 B 使用扩展数据，对比度明显更好。

![图片](img/13fig13_alt.jpg)

```
red_data = stretch_data(get_overview_data(red_fn), 2)
green_data = stretch_data(get_overview_data(green_fn), 2)
blue_data = stretch_data(get_overview_data(blue_fn), 2)
alpha = np.where(red_data + green_data + blue_data > 0, 1, 0)
data = np.dstack((red_data, green_data, blue_data, alpha))
plt.imshow(data)
```

#### 13.1.3\. 绘制 3D 数据

您甚至可以绘制三维数据，例如数字高程模型。为此，您需要一个包含高程数据的数组，以及两个相同大小的数组，包含每个像素的 x 和 y 坐标。后两个数组可以通过将包含可能 x 和 y 值的数组传递给`np.meshgrid`来创建，这会产生类似于图 13.14 中所示的数据。x 数组中的每个像素包含一个值，指示它在哪一行，而 y 数组中的每个像素指示列。如果您的像素是正方形且您不需要在图表中包含地理参考信息，您可以使用`arange`获取传递给`meshgrid`的输入列表，因此获取二维 x 和 y 数组就像这样：

```
x, y = np.meshgrid(np.arange(band.XSize), np.arange(band.YSize))
```

##### 图 13.14. meshgrid 输出的说明。部分 A 显示了数组中每个单元格的 x,y 坐标对。输出是两个数组，其中一个包含 x 坐标（部分 B）和另一个包含 y 坐标（部分 C）。

![图片](img/13fig14_alt.jpg)

在其他情况下，您可以使用地理变换来计算所需信息，以便 x 和 y 数组包含真实世界的坐标而不是图 13.14 中那样的像素坐标。以下列表显示了使用圣海伦斯山的 DEM 执行此操作的步骤，然后它以 3D 形式绘制数据以获得图 13.15A。

##### 图 13.15. 圣海伦斯山的 3D 图。图 A 使用默认设置，而图 B 则改变了高程和方位角，以及移除了坐标轴。

![图片](img/13fig15_alt.jpg)

##### 列表 13.7. 使用`meshgrid`获取地图坐标

![图片](img/306fig01_alt.jpg)

列表的第一个部分将概述数据读入内存，并使用地理变换来计算 DEM 的边界坐标。然后，这些坐标与`meshgrid`结合使用，以创建绘图所需的 x 和 y 数组。

要创建此图，您首先创建一个 matplotlib 图对象，然后获取其坐标轴对象。您告诉坐标轴使用 3D，然后调用其`plot_surface`方法以创建图表。此函数需要 x 和 y 数组以及包含高程的数组。您使用名为 gist_earth 的调色板而不是默认调色板，并使用`lw=0`将线宽设置为 0。如果您不更改线宽，则每个单元格周围都会有轮廓，这在这种情况下看起来不好。顺便说一下，对于您之前的图表，已经自动创建了图和坐标轴，但您不必担心它们。在这里，您需要，因为您需要一个坐标轴句柄来指定 3D 并绘制表面。

如果您想改变观察 3D 图像的视角呢？嗯，您可以将高度设置为 0 到 90 之间，其中 0 是地面水平，90 是直视下方，您还可以将图表旋转 0 到 360 度。图 图 13.15B 是通过将高度设置为 55，旋转图表 60 度，并关闭轴来获得的。为此，在调用 `plt.show()` 之前添加这两行代码：

```
ax.view_init(elev=55, azim=60)
plt.axis('off')
```

您可以通过创建动画使这个过程更加有趣。这比之前的 Albatross 动画简单，因为您只需为每次迭代更改旋转因子。尝试在调用 `plt.show` 之前添加此代码：

```
import matplotlib.animation as animation

def animate(i):
    ax.view_init(elev=65, azim=i)

anim = animation.FuncAnimation(
    fig, animate, frames=range(0, 360, 10), interval=100)
```

`animate` 函数改变了观察点，即从哪个角度观察图表。调用 `FuncAnimation` 设置了 `animate` 函数被调用 36 次，每次对应 `frames` 中的一个值。这将导致图表每次旋转 10 度。尽管间隔参数指定了每帧之间有 100 毫秒，但如果您的计算机无法这么快地绘制它，速度会慢一些。这个保存的版本在尼泊尔数据文件夹中。

### 13.2\. Mapnik

您迄今为止制作的图表非常适合可视化数据，但您可能会需要制作看起来更美观或更像真实地图的东西。使用 Python，一个很好的方法是使用 Mapnik，这是一个流行的制图库。实际上，您可能已经看到了使用 Mapnik 创建的地图，却不知道。Mapnik 是为制作网络应用程序的瓦片地图而设计的，据我所知，在 Mapnik 图像上放置如北箭头这样的制图符号并不容易。您可以使用其他图形模块如 Cairo 来实现，但这超出了本介绍的范畴。本节将带您了解使用此模块绘制矢量和栅格数据的基本方法，但如果您想了解更多信息，请访问 mapnik.org。

在我们开始绘制任何东西之前，让我们快速看一下 Mapnik 地图的最小要求，如图 图 13.16 所示。地图有一个或多个图层，以及一个或多个样式。样式指定了数据应该如何绘制。每个样式至少需要一个规则，每个规则至少需要一个符号。规则还可以有过滤器，以便它们只应用于数据的一个子集。每个图层需要一个数据源和至少一个样式。图层样式不是新的样式对象；它们引用属于地图的某个样式。您将在接下来的几个示例中看到这一切是如何工作的。

##### 图 13.16\. Mapnik 地图的基本组织结构图。每个地图至少包含一个图层和一个样式。每个图层需要引用至少一种样式。

![13fig16_alt.jpg](img/13fig16_alt.jpg)

#### 13.2.1\. 绘制矢量数据

您还记得前面章节中的新奥尔良数据吗？如果不记得，您很快就会想起，因为您将在接下来的几个示例中使用它。下面的列表首先从美国人口普查局的 TIGER 水层开始绘制。

##### 列表 13.8\. 创建一个简单的 Mapnik 地图

![](img/308fig01_alt.jpg)

第一步是创建一个 Mapnik 地图对象，但您将其命名为 `m` 而不是 `map`，因为 `map` 是 Python 中的一个保留字。在创建地图时，您需要提供一个大小，因此这个地图将宽度为 800 像素，高度为 600 像素。您可以可选地提供一个空间参考，形式为 Proj.4 字符串或 EPSG 代码；如果您不提供此信息，则默认为 WGS84 纬度/经度。由于新奥尔良的大部分数据使用 NAD83 纬度/经度，因此您决定在这里使用它。您还设置了一个边界框，形式为 `(min_x, min_y, max_x, max_y)`。如果您不设置边界框，最终将得到一个空地图。

要向地图中添加一个图层，您需要创建一个图层对象并为其提供一个数据源。存在多种数据源类型，用于不同的数据格式，例如 shapefiles、Geo-JSON 和 PostGIS。在这里，您创建一个 shapefile 数据源并将其添加到您命名为 `'Tiger'` 的图层中。

向地图中添加一个图层还不够。如果您想绘制图层，您还需要提供有关如何符号化的信息。您首先通过从指定浅蓝色的 RGB 值创建一个 Mapnik 颜色对象 (`water_color`) 来开始这个过程，然后使用它来创建一个用于绘制水层的多边形符号化器。使用此符号化器绘制的多边形将被填充为 RGB 值定义的蓝色。

一旦您有了符号化器，您就创建一个符号化样式。一个样式至少需要一个规则来定义如何绘制某个东西。这个特定的样式很简单，只包含一个规则，而这个规则又只包含您的多边形符号化器。然后您将样式添加到地图中，以便图层可以使用它。请注意，在将样式添加到地图的同时，您还提供了样式的名称；这在以后很重要。

您希望 Tiger 图层使用您创建的样式，因此您将样式也添加到图层中，确保使用与添加到地图时相同的样式名称。样式必须同时添加到图层和地图中，否则它将不起作用。此外，样式必须在将图层添加到地图之前添加到图层中，这就是您接下来要做的。

最后，在所有内容都添加到适当的位置后，您需要将地图保存到文件中。如果一切顺利，您将得到一个如图 13.17 所示的图像 图 13.17。

##### 图 13.17\. 使用单个图层和样式规则绘制水文数据的简单图表

![](img/13fig17.jpg)

尽管那个图很漂亮，但你想要的不仅仅是水体，所以现在也尝试添加沼泽地。这些数据来自一个包含开放水域、冰川、沼泽、干湖、运河和其他特征的国家级水文数据集。实际上，包括这个数据集中的运河和湖泊会使你的地图看起来更好一些，所以你也会包括它们。接下来的列表显示了如何添加这个新的图层，并使用更复杂的样式添加到地图上。这段代码会在保存地图为图像文件之前添加。

##### 列表 13.9\. 在样式中使用多个规则

![](img/310fig01_alt.jpg)

创建这个图层并将其及其样式添加到地图上的方法与之前相同，但这次样式更复杂。首先，你为这个样式添加两个规则而不是一个。让我们看看第一个，称为 `water_rule`。你使用一个过滤器将这个规则应用于那些`"Feature"`属性列等于 `'Canal'` 或 `'Lake'` 的要素。Mapnik 中的过滤器表达式与你已经使用的 OGR 过滤器表达式类似，但属性名必须用方括号括起来。你为这个规则使用了与 `tiger` 数据相同的用水体多边形符号化器。

在创建第二个规则之前，你构建了新的符号化器，使用绿色颜色。这次你使用十六进制表示法定义颜色以证明你可以这样做，但如果你想的话也可以再次使用 RGB。然后使用这个颜色创建另一个多边形填充符号，以及一个宽度为 2 像素的线符号。这个线符号化器将用于用与填充相同颜色的线条勾勒多边形。你在这里使用轮廓的原因是因为数据集在形状之间有细微的间隙，没有轮廓填充的话这些间隙是明显的。

现在你已经有了你的符号化器，你为这个图层创建 marsh 规则。首先，你使用一个过滤器使这个规则仅适用于那些`"Feature"`属性列等于字符串 `'Swamp or Marsh'` 的要素。然后你添加了之前创建的绿色填充和轮廓符号。

在创建规则之后，你创建一个新的样式并将两个规则都添加到其中。然后你将样式添加到地图和图层中，并将图层添加到地图中。渲染这个地图到文件后，你最终得到一个如图 图 13.18 所示的图形。

##### 图 13.18\. 添加了另一个图层，这次使用两个规则来指定同一数据集中的沼泽和开放水域以不同的方式绘制

![](img/13fig18.jpg)

如果你比较图 13.17 和 13.18，你可能会想知道所有的小水体都到哪里去了。层是按照你添加到地图中的顺序绘制的，所以湿地是在那些小水体之上绘制的。因此，你需要考虑哪些层不应该被覆盖，并据此进行规划。要得到像图 13.19 这样的图形，请将添加层的代码移至脚本末尾，然后反转层的添加顺序，如下所示：

```
m.layers.append(atlas_lyr)
m.layers.append(tiger_lyr)
```

##### 图 13.19。与图 13.18 相同的数据，但层的顺序已反转

![](img/13fig19.jpg)

然而，你的地图仍然不完整，因为你还想添加一些道路和纽奥良的城市边界。下面的列表显示了添加这些内容的代码。

##### 列表 13.10。添加道路和城市轮廓

![](img/ch13ex10-0.jpg)

![](img/ch13ex10-1.jpg)

在这个例子中只添加了几个新内容。第一个是，在创建道路层时指定空间参考。这是必要的，因为这个特定的 shapefile 使用 WGS84 而不是 NAD83。你可以使用 Proj.4 字符串，就像你使用地图空间参考信息那样，但你选择使用 EPSG 代码。注意，你为道路样式使用了两个规则，这样你可以绘制比次要和三级道路稍粗的主干道路。

第二个新概念是，你也可以使用 HTML 命名颜色创建颜色对象。这是你用来创建城市轮廓黑色线条的技术。但你还希望城市轮廓是虚线而不是实线，因此你编辑线条的描边属性使其变为虚线。`add_dash`的第一个参数是虚线的像素长度，第二个参数是虚线之间的间隙长度。

将所有这些代码添加到脚本中的结果是图 13.20 所示。

##### 图 13.20。为了绘制道路和城市轮廓而添加的线条样式

![](img/13fig20.jpg)

#### 13.2.2. 将信息存储为 XML

如果你经常使用某些样式或层，你可以将相关信息存储在可以从你的脚本中加载的 XML 文件中。你也可以这样存储整个地图，这意味着你可以使用 XML 创建地图，然后使用 Mapnik 渲染它。如果你想看看这些文件的样子，请将此行代码添加到脚本末尾：

```
mapnik.save_map(m, 'nola_map.xml')
```

要将此 XML 文件描述的地图渲染为图像，请编写一个导入 Mapnik 的脚本，然后加载 XML 并保存输出如下：

```
m = mapnik.Map(400, 300)
m.zoom_to_box(mapnik.Box2d(-90.3, 29.7, -89.5, 30.3))
mapnik.load_map(m, r'd:\temp\nola.xml')
mapnik.render_to_file(m, r'd:\temp\nola.png')
```

这基本上就是整个脚本。你仍然需要创建一个具有所需大小和边界框的地图对象，但层和样式是从 XML 文件中提取的。

然而，你不必仅使用 XML 中包含的信息，因此你可以使用这种技术来存储常用的层或样式。例如，如果你经常使用国家地图的水文数据集，你可以将其信息存储在一个 XML 文件中，并在你的脚本中加载它。将有关地图层的代码从早期的脚本中提取出来，并使用它来创建一个新的脚本，该脚本保存必要的 XML。以下列表显示了你需要的内容。

##### 列表 13.11\. 创建 XML 描述国家地图水文层

```
import mapnik

m = mapnik.Map(0, 0)

water_rule = mapnik.Rule()
water_rule.filter = mapnik.Expression(
    "[Feature]='Canal' or [Feature]='Lake'")
water_rule.symbols.append(
    mapnik.PolygonSymbolizer(mapnik.Color(165, 191, 221)))

marsh_rule = mapnik.Rule()
marsh_rule.filter = mapnik.Expression("[Feature]='Swamp or Marsh'")
marsh_color = mapnik.Color('#66AA66')
marsh_rule.symbols.append(mapnik.PolygonSymbolizer(marsh_color))
marsh_rule.symbols.append(mapnik.LineSymbolizer(marsh_color, 2))

atlas_style = mapnik.Style()
atlas_style.rules.append(water_rule)
atlas_style.rules.append(marsh_rule)
m.append_style('atlas', atlas_style)

lyr = mapnik.Layer('National Atlas Hydro',
                   "+proj=longlat +ellps=GRS80 +datum=NAD83 +no_defs")
lyr.datasource = mapnik.Shapefile(file=r'D:\osgeopy-data\US\wtrbdyp010')
lyr.styles.append('atlas')
m.layers.append(lyr)

mapnik.save_map(m, r'd:\temp\national_atlas_hydro.xml')
```

此脚本创建用于国家地图层的样式，包括特定于该层属性表的过滤器。它还创建了层并将样式附加到它上。SRS 也添加到层中，因为加载此文件的脚本可能不会使用与该特定层相同的 SRS。样式和层都添加到一个虚拟地图对象中，用于保存信息。地图的大小无关紧要，因为这将由加载 XML 的脚本确定。

生成的 XML 看起来如下列表。

##### 列表 13.12\. 描述国家地图水文层的 XML

```
<?xml version="1.0" encoding="utf-8"?>
<Map srs="+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs">
    <Style name="atlas">
        <Rule>
            <Filter>
                (([Feature]=&apos;Canal&apos;) or
                 ([Feature]=&apos;Lake&apos;))
            </Filter>
            <PolygonSymbolizer fill="rgb(165,191,221)"/>
        </Rule>
        <Rule>
            <Filter>([Feature]=&apos;Swamp or Marsh&apos;)</Filter>
            <PolygonSymbolizer fill="rgb(102,170,102)"/>
            <LineSymbolizer stroke="rgb(102,170,102)" stroke-width="2"/>
        </Rule>
    </Style>
    <Layer name="National Atlas Hydro"
           srs="+proj=longlat +ellps=GRS80 +datum=NAD83 +no_defs">
        <StyleName>atlas</StyleName>
        <Datasource>
            <Parameter name="file">D:\osgeopy-data\US\wtrbdyp010</Parameter>
            <Parameter name="type">shape</Parameter>
        </Datasource>
    </Layer>
</Map>
```

如你所见，XML 很简单，所以你可能甚至想从一开始就使用这种方式定义你的层，而不是编写代码。无论如何，一旦你有了这个文件，你可以删除 列表 13.9 中创建地图层和样式的所有代码（那超过 20 行），然后替换为

```
m.layers.append(atlas_lyr)
```

使用以下内容：

```
mapnik.load_map(m, r'd:\temp\national_atlas_hydro.xml')
```

显然，如果你在多个地图中使用相同的层，这种技术将简化你的生活，值得研究。

#### 13.2.3\. 绘制栅格数据

现在你已经了解了使用 Mapnik 绘制矢量数据的基础，是时候创建一个使用栅格数据的简单图形了。以下列表创建了一个显示圣海伦斯山地形图的图像。

##### 列表 13.13\. 绘制栅格

![](img/316fig01_alt.jpg)

大多数这个例子应该看起来很熟悉，因为它与矢量示例类似。主要区别在于你使用 GDAL 数据源而不是 shapefile，并且使用了一个没有选项的简单栅格符号化器。然而，与 shapefile 示例不同的是，即使它与地图的 SRS 匹配，你也必须指定栅格数据源的 SRS。除此之外，创建规则、样式和层的流程仍然是相同的。输出图形看起来像图 13.21。

##### 图 13.21\. 地形图的栅格图

![](img/13fig21.jpg)

尽管如此，这张图片可能需要一点帮助。使类似这样的东西更具美学吸引力的一种常见技术是将它叠加在 *高程阴影* 数据集上，以赋予它深度。高程阴影是通过假设光源的高度和角度，并根据数字高程模型确定阴影落在哪里来创建的（图 13.22）。下一个列表显示了如何将来自圣海伦斯山 DEM 的高程阴影放在这个拓扑图下面，以得到类似 13.23 的图像。

##### 图 13.22\. 左侧为圣海伦斯山的数字高程模型，右侧为由 DEM 衍生的高程阴影

![图片](img/13fig22.jpg)

##### 列表 13.14\. 使用高程阴影

![图片](img/ch13ex14-0.jpg)

![图片](img/ch13ex14-1.jpg)

在这个例子中，高程层是按照之前添加拓扑层的方式添加的，但这次您对拓扑层的符号化器进行了一项更改。因为您希望拓扑层半透明，以便让高程层显示出来，所以您将不透明度属性更改为 0.6。值为 1.0（默认值）使图层完全不透明，因此高程层几乎可以忽略不计。值为 0 完全透明，因此您只能看到高程层。您可以调整这个值，看看您最喜欢哪种透明度级别，但图 13.23 展示了 0.6 值的效果。

##### 图 13.23\. 部分透明的拓扑栅格图，其下方的阴影层提供阴影

![图片](img/13fig23.jpg)

### 13.3\. 概述

+   matplotlib 模块是 Python 的一个通用绘图模块，适用于快速可视化数据。

+   您可以使用 matplotlib 交互模式立即看到某个效果。

+   如果您想要比使用 matplotlib 更容易获得的更漂亮的地图和图像，请使用 Mapnik 模块。

+   您可以将 Mapnik 样式和图层存储在 XML 文件中，以便它们易于重复使用。
