## 附录 A. 安装

为了完成本书的学习，你需要安装几个组件。最明显的是 Python 本身，但基本的 Python 发行版并没有包含捆绑的地理处理模块。一些第三方 Python 发行版确实包括这些库，或者至少包括其中的一些，如果你愿意，可以使用它们。尽管我没有使用它测试本书中的示例，但我使用 Anaconda Python（可在 Windows、OS X 和 Linux 上使用）成功教授了课程。[`www.continuum.io/downloads`](https://www.continuum.io/downloads)。我还知道另外三个例子，但尚未测试，它们是 OSGeo4W、Enthought Canopy 和 Python(x,y)。如果你想使用这些发行版之一，请确保首先检查包列表，以确保它包含你感兴趣的 Python 模块。这里提供的说明将指导你如何在不使用这些发行版的情况下获取 Python 和所需的模块，以及如何使用 Anaconda 获取它们。不幸的是，每个人的系统都是不同的，即使他们使用的是相同的操作系统，因此这些说明无法涵盖所有情况。

本书我们将使用的模块列表如下：

+   Python 本身：[www.python.org](http://www.python.org)

+   GDAL/OGR，用于读取和写入地理空间数据：[www.gdal.org](http://www.gdal.org)

+   NumPy，基本的 Python 数组处理模块：[www.numpy.org](http://www.numpy.org)

+   Matplotlib，用于图形化绘图：[www.matplotlib.org](http://www.matplotlib.org)

+   SciPy，科学计算模块：[www.scipy.org](http://www.scipy.org)

+   Pyproj，PROJ.4 地图投影库的 Python 包装器：[`code.google.com/p/pyproj/`](https://code.google.com/p/pyproj/)

+   Folium，使用 Python 制作 Leaflet.js 地图：[`github.com/python-visualization/folium`](https://github.com/python-visualization/folium)

+   Spectral Python，用于处理高光谱图像数据：[`www.spectralpython.net/`](http://www.spectralpython.net/)

+   scikit-learn，用于数据分析：[`scikit-learn.org/stable/`](http://scikit-learn.org/stable/)

+   Mapnik，用于制作美观的地图：[`mapnik.org/`](http://mapnik.org/)

Python 有两个主要版本，2.x 和 3.x，它们之间有一些显著的区别，所以它们并不完全可互换。然而，许多代码可以在两者上运行，我已经尽力编写本书中的示例，以便它们可以与任一版本一起使用。2.x 分支的最新版本是 2.7，这个分支将不再有重大发布。3.x 分支正在积极开发中，如果你没有特定的版本要求，我建议选择这个版本，因为正如 Python 网站所说，它是“语言的现实和未来。”然而，如果你需要使用尚未更新以与 Python 3.x 一起工作的第三方模块，你可能被迫使用较旧的 Python 版本。

例如，我同时使用 Python 2.7 和 3.3，但在工作中通常使用 2.7，因为大学广泛使用 ArcGIS 软件，它需要 Python 2.7。由于我的同事和学生几乎总是安装了 ArcGIS，即使他们没有意识到这一点，他们也已经安装了 Python 2.7。帮助他们安装与现有 Python 版本兼容的开源工具是有意义的，这样我就可以在同一个脚本中利用 GDAL 和 ArcGIS，如果我想的话，并且教他们这样做。

在一台计算机上安装多个 Python 版本是可能的，这样你就可以始终为不同的项目选择不同的版本。这也意味着你可以为 Python 的一个版本拥有不同的环境，这意味着你可以拥有不同的工作空间，每个工作空间都安装了不同的模块。这允许你为使用 Python 构建的不同应用程序有不同的配置。尽管本书不会涉及这一点，但如果你对此感兴趣，请参阅 [www.virtualenv.org](http://www.virtualenv.org)。

Python 附带了一个名为 pip 的命令行实用工具，如果你为 Python 安装了许多额外的模块，你会熟悉它，因为通常这是最简单的方法。pip 实用工具位于你的 Python 安装目录内的 scripts 文件夹中。由于这是一个命令行工具，你需要从终端窗口或命令提示符中使用它。要使用 pip 安装模块，你可以这样做：

```
pip install module_name
```

要查看默认 pip 存储库中的模块列表，请参阅 [`pypi.python.org/pypi`](https://pypi.python.org/pypi)。你可以从其他位置安装模块，但如果你使用的是 pip 的新版本，你可能会收到关于存储库不受信任的错误。错误信息将告诉你如何添加到命令中以覆盖此错误，但你应该只在信任你尝试下载模块的位置时这样做。（但你不应该从你不信任的来源下载任何东西，对吧？）有关使用 pip 的更多信息，请参阅 [`pypi.python.org/pypi/pip`](https://pypi.python.org/pypi/pip)。

在线有更多关于安装 GDAL 的信息，请参阅 [`trac.osgeo.org/gdal/wiki/DownloadingGdalBinaries`](http://trac.osgeo.org/gdal/wiki/DownloadingGdalBinaries)，但我在这里提供了一些信息。

### A.1. Anaconda

Anaconda ([`www.continuum.io/downloads`](https://www.continuum.io/downloads)) 包含 Python 和大量为科学计算设计的模块。其中一些是默认安装的，而许多其他模块可以使用 Anaconda 附带命令行工具进行安装。不幸的是，Anaconda 从版本 2.5 开始不再支持 GDAL，但您仍然可以下载包含 GDAL 的旧版本。这绝对是最简单的方法来设置环境，尽管本书中使用的并非所有模块都包含在内，并且并非 GDAL 中编译了所有可能的特性。当您从 [`repo.continuum.io/archive/index.html`](https://repo.continuum.io/archive/index.html) 下载并安装较旧的 Anaconda Python 版本时，您将自动拥有 Python、NumPy、SciPy、matplotlib 和 scikit-learn。GDAL/OGR 和 pyproj 是可选安装，您可以通过打开 Anaconda 命令提示符并输入以下命令来获取它们：

```
conda install gdal pyproj
```

关于使用 `conda` 工具安装和管理包的更多信息，请参阅 [`conda.pydata.org/docs/using/pkgs.html`](http://conda.pydata.org/docs/using/pkgs.html)。您也可以使用 `conda` 安装不属于 Anaconda 的包。要了解如何操作，请访问 [`pypi.anaconda.org/`](http://pypi.anaconda.org/) 并搜索您感兴趣的包。或者，您可以使用 pip，这正是我们将在这里安装 folium 和 spectral 的方法：

```
pip install folium spectral
```

查看您操作系统的信息，以获取如何获取 Mapnik 并将其设置为与 Python 一起工作的提示。截至本文撰写时，版本 2.2 是最新的，可以从 Mapnik 网站下载二进制文件，但这没关系，我正是使用这个版本进行示例的。

### A.2. 非捆绑安装

如果您不想使用 Anaconda 这样的预捆绑模块集，您可以单独安装所有内容。然而，每个系统都是不同的，都有自己的小特性，因此这些只是一般指南。

#### A.2.1. Linux

我无法提供有关所有 Linux 版本的信息，但以下 Ubuntu 指南可能足以让您开始。此示例使用标准的 Ubuntu 仓库，但这些软件包的最新构建可能可以从 [www.launchpad.net/~ubuntugis](http://www.launchpad.net/~ubuntugis) 获取。

您可以使用 apt-get 安装 GDAL 及其依赖项：

```
sudo apt-get install gdal-bin libgdal-dev python-gdal
```

安装大多数其他所需软件包的最简单方法也是使用 apt-get。我认为这应该就可以了：

```
sudo apt-get install gdal-bin libgdal-dev python-scipy \
python-matplotlib python-pyproj python-scikits-learn libmapnik2.2 \
     libmapnik2-dev mapnik-utils python-mapnik2 qgis
```

您可以使用 pip 安装 spectral python。如果您还没有用于安装 Python 模块的 pip 工具，您应该现在安装它：

```
sudo apt-get install python-pip
```

然后安装 Spectral Python：

```
sudo pip install spectral
```

#### A.2.2. Mac OS X

虽然我已经好几年没有使用 Mac 了，但在我拥有它的时候，我发现安装 GDAL 和其他几个地理空间包最简单的方法是利用 William Kyngesburye 维护的 KyngChaos Wiki 资源。这个网站包含预先构建的框架，旨在与 OS X（截至本文撰写时的 Lion、Mountain Lion 和 Mavericks）的新版本系统 Python 一起工作。它们不支持其他版本的 Python，包括你从[www.python.org](http://www.python.org)下载和安装的版本。

你可以通过从 KyngChaos Wiki 安装 GDAL 完整框架来获取 GDAL 的所有内容，包括一些 Python 模块。这包括 GDAL/OGR 所需的所有内容，但它不包括 Esri FileGDB 和 MrSID 文件格式的驱动程序等可选插件。如果你需要它们，它们可以在同一下载页面下方的 GDAL 部分下载。

GDAL 完整框架还包括 NumPy 模块，但它不包括本书中讨论的许多其他模块。如果你点击到 wiki 的 Python 模块部分([www.kyngchaos.com/software/python](http://www.kyngchaos.com/software/python))，你会看到 SciPy 和 matplotlib 等未在此处讨论的有用模块的下载。在此网站停留时，你还可以点击 QGIS 的链接([www.kyngchaos.com/software/qgis](http://www.kyngchaos.com/software/qgis))并安装它。

你现在应该能够从终端窗口使用 pip 安装剩余的 Python 包：

```
pip install folium spectral scikit-learn
```

剩下的包是 Mapnik。请参阅[`mapnik.org/pages/downloads.html`](http://mapnik.org/pages/downloads.html)获取预编译的二进制文件（尽管截至本文撰写时不是最新版本），然后参阅[`pypi.python.org/pypi/mapnik2`](https://pypi.python.org/pypi/mapnik2)了解如何获取正确的 Python 绑定集。如果我现在安装，Mapnik 的版本将是 2.2，我会这样安装 Python 绑定：

```
easy_install -U mapnik2==2.2.0
```

#### A.2.3. Windows

如果您使用的是 Windows，您首先需要一份 Python 的副本，因为与许多其他操作系统不同，Windows 并未预装 Python。在 Windows 上使一切正常工作的最简单方法是下载来自 [www.python.org](http://www.python.org) 的官方 Python 版本。那里有多个版本可供选择，但如我之前所说，除非您有其他要求，否则我建议使用最新版本。如果您现在很可能有一个 64 位操作系统，您可能希望获取 Python 的 64 位版本（请注意，然而，我不了解 Windows 上有 64 位版本的 Mapnik，所以如果您想在最后一章中使用它，您将需要一个 32 位版本）。32 位版本可以在 64 位操作系统上运行，但性能不会很好。64 位版本的 Python 一定不能在 32 位操作系统上运行。

假设您使用的是来自 [www.python.org](http://www.python.org) 的官方 Python 发行版，您可以从 Christoph Gohlke 的优秀资源 [www.lfd.uci.edu/~gohlke/pythonlibs](http://www.lfd.uci.edu/~gohlke/pythonlibs) 获取本书中使用的所有其他模块，除了 folium 和 mapnik，我建议这样做。Spectral Python 模块列在页面底部的“Misc”部分，称为“spectral”。当从他的网站下载包时，请确保下载与您安装的 Python 版本相对应的包。如果您安装了 64 位版本的 Python，请确保下载所有包的 64 位版本。对于 32 位版本也是如此。

您可以使用 pip 安装 folium：

```
pip install folium
```

要安装 Mapnik，从 [`mapnik.org/pages/downloads.html`](http://mapnik.org/pages/downloads.html) 下载并解压 Mapnik 的 zip 文件。截至本文撰写时，提供 Windows 二进制文件的最新版本是 2.2，但仅适用于 32 位（它不能与 64 位版本的 Python 一起使用）。解压存档后，假设您将文件提取到 C:\mapnik-v2.2.0，设置以下环境变量：

+   将 C:\mapnik-v2.2.0\bin 和 C:\mapnik-v2.2.0\lib 添加到 `PATH`

+   将 C:\mapnik-v2.2.0\python\2.7\site-packages 添加到 `PYTHONPATH`（如果尚未存在，则需要创建此环境变量）

安装 GDAL 的另一种选项是从 [`www.gisinternals.com/`](http://www.gisinternals.com/) 下载最新版本。如果您这样做，需要设置以下环境变量，假设安装文件夹是 C:\Program Files\GDAL（64 位版本的默认位置）：

+   将 C:\Program Files\GDAL 添加到 `PATH`

+   `GDAL_DATA` = C:\Program Files\GDAL\gdal-data

+   `GDAL_DRIVER_PATH` = C:\Program Files\GDAL\gdalplugins

+   `PROJ_LIB` = C:\Program Files\GDAL\projlib

我已经使用这种方法告诉 Anaconda 在哪里可以找到 GDAL，而不是使用 Anaconda 提供的 GDAL 版本，因为这个版本有更多预编译的选项。我也用它与不包含 GDAL 的新 Anaconda Python 套件一起使用。

### A.3\. 环境变量

因为这些 Python 模块需要外部库才能工作，你需要确保 Python 可以找到它们。这就是环境变量的作用所在。例如，GDAL 并非真正的 Python 程序，在 GDAL Python 绑定工作之前，你需要 GDAL 程序本身。Python GDAL 模块只是允许你通过 Python 使用真正的 GDAL 程序，但如果真正的 GDAL 库找不到，你将无法这样做。

我猜那些使用 apt-get 的 Linux 用户，所有东西都会放在正确的位置，所以你们不会有问题。我不太确定 OS X，尽管如果 Mapnik 出了问题，我也不会感到惊讶。Gohlke 网站的 Windows 软件包通常将所需的二进制文件放在与 Python 绑定相同的文件夹中，所以你可能不会有问题。但再次强调，Mapnik 仍然可能是个问题。

如果你确实遇到问题，以下是一些可能有助于解决问题的环境变量（如果你不知道如何设置环境变量，快速的网络搜索会告诉你如何为你的操作系统设置环境变量）：

+   **`PATH:`** 应包含 GDAL 和 Mapnik 的安装文件夹；例如：

    ```
    C:\mapnik-v2.2.0\bin;C:\mapnik-v2.2.0\lib;C:\Python33\Lib\site-packages\osgeo;C:\Program Files\<the rest of your PATH>
    ```

+   **`GDAL_DATA:`** 将此设置为 GDAL 安装目录中包含大量 .csv 和 .wkt 文件的文件夹。它通常被称为 data 或 gdal-data；例如：

    ```
    C:\Python33\Lib\site-packages\osgeo\data\gdal
    ```

+   **`GDAL_DRIVER_PATH:`** 如果你安装了一些可选的 GDAL 驱动程序，请将此设置为包含这些驱动程序的文件夹；例如：

    ```
    C:\Python33\Lib\site-packages\osgeo
    ```

+   **`PROJ_LIB:`** 这应该设置为 pyproj 安装目录中包含大量文件（大多数没有扩展名，其中一个将是“epsg”）的文件夹；例如：

    ```
    C:\Python33\Lib\site-packages\pyproj\data
    ```

+   **`PYTHONPATH:`** 这包括 Python 在查找模块时会搜索的文件夹。如果你将模块放在非标准位置，那么这些位置需要在这个变量中指定。例如，如果你在 Windows 上安装了 Mapnik，Python 模块不会移动到标准的 Python 位置，所以你需要将 Python 指向 Mapnik site-packages 子文件夹；例如：

    ```
    C:\mapnik-v2.2.0\python\2.7\site-packages
    ```

### A.4\. 源代码和数据

书中示例的源代码可以从 Manning 网站 [`www.manning.com/books/geoprocessing-with-python`](https://www.manning.com/books/geoprocessing-with-python) 和 GitHub [`github.com/cgarrard/osgeopy-code`](https://github.com/cgarrard/osgeopy-code) 获取。还有一个用于本书的定制 Python 模块，其中包含一些便利函数和一些用于查看数据的简单工具。这些包含在代码下载中的 ospybook-latest.zip 文件中。你可以使用 pip 如下安装它（假设它在我的 C:/temp 文件夹中）：

```
pip install c:/temp/ospybook-latest.zip
```

如果您下载了本书的源代码，您将拥有本模块的所有代码。使用 pip 将其放置在标准位置，以便 Python 可以找到它。您可以从[www.manning.com/books/geoprocessing-with-python](http://www.manning.com/books/geoprocessing-with-python)和[`app.box.com/osgeopy`](https://app.box.com/osgeopy)下载示例中使用的数据。

### A.5. 开发环境

Python 自带了一个交互式环境，您可以从终端窗口或命令提示符中使用它，但大多数人并不是特别喜爱这种方式（我经常用它来玩一些简短的代码片段）。Python 还自带了一个名为 IDLE 的图形界面。这包括一个交互式环境，类似于命令行，但具有语法高亮和代码补全功能，这意味着您可以开始输入，然后按 TAB 键来查看完成代码的选项列表，例如函数或变量名称。它还包含一个文本编辑器，您可以在其中编辑包含 Python 代码的文件，并在 IDLE 内部运行它们。

然而，如果您想要更好的体验，您有很多选择。以下两个例子，都恰好与 Anaconda Python 一起提供，分别是 IPython 和 Spyder。IPython 是一个交互式外壳，但比默认的 Python 交互式环境功能更强大。它具有语法高亮、Tab 补全、系统外壳访问、以“魔法命令”形式存在的别名、宏等功能。您可以在[`ipython.org/`](http://ipython.org/)了解 IPython 的相关信息。IPython 的另一个优点是其对笔记本的支持。您可以在笔记本中嵌入文本以及 Python 代码和输出，与他人共享或将其转换为 HTML 等其他格式。有关 Jupyter 笔记本的更多信息，请访问[`jupyter.org/`](http://jupyter.org/)。Anaconda 还安装了 Spyder，这是一个 Python 的交互式开发环境（IDE）。它使用 IPython，并将代码编辑器、交互式外壳、输出窗口、变量列表和其他信息集成在一个包中。更多信息请访问[`pythonhosted.org/spyder/`](https://pythonhosted.org/spyder/)。

我必须承认，我大多数时候使用的是文本编辑器而不是 IDE。这有其缺点，比如我没有一个链接在一起的代码编辑器和交互式外壳。例如，使用 Spyder，您可以从文件中运行脚本，脚本中设置的变量随后在交互式外壳中可用。这使得玩数据和探索数据变得非常容易。然而，缺乏集成也可能是一件好事，因为当我从文本编辑器运行脚本时，我的脚本总是从一个空白状态开始。不止一次，我看到学生因为不小心删除了设置变量的行而弄乱代码，但 IDE 记得变量，他们的代码仍然可以运行。嗯，直到他们重启 IDE，然后一切不再工作。

IDE 的另一个优点是它们使遍历和调试代码变得更加容易。Python 内置了一个名为 pdb 的调试器，但您可能会发现使用 IDE 更简单。调试器允许您在代码的行上设置断点，然后如果您运行脚本，它将一直运行直到遇到断点。您可以在那个点检查变量的当前值，也可以逐行执行代码并观察变量如何变化，或者查看代码是否按您预期的执行方式执行（换句话说，您可以检查您的逻辑）。所以如果您确实使用 IDE，明智的做法是阅读其调试器的帮助文档，或者只是编写一些代码，点击调试按钮，看看会发生什么。毕竟，玩耍是最好的学习方式。

在线有长长的 Python IDE 列表，可以在[`wiki.python.org/moin/IntegratedDevelopmentEnvironments`](https://wiki.python.org/moin/IntegratedDevelopmentEnvironments)找到。
