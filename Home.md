# **Matplotlib**
> matplotlib是一个基于Python的绘图库，它完整地支持2D绘图以及有限支持三维绘图，它被广泛用于Python科学计算界。该绘图库致力于能适应广泛的用户需求。它可以根据你所选的用户接口工具来嵌入绘图库，目前它支持包括GTK+、Qt、Tk、FLTK、wxWidgets与Cocoa等所有主要桌面操作系统，matplotlib 能支持交互式绘图。在Python 的交互式shell 中，我们可以使用简单的、过程式的命令交互式地调用matplotlib 来生成图形，与使用Mathematica、IDL 或者MATLAB 绘图非常相似。matplotlib也可以嵌入到无报文头的Web服务器中，以提供基于光栅（如PNG格式）与矢量（如Postscript、PDF以及纸面效果很好的SVG 格式）这两种格式的图形硬拷贝。

## 1. 硬件锁问题
我们其中一位开发者（John Hunter）与他的研究癫痫症的同事们试图在不借助专有软件的情况下进行脑皮层电图（ECoG）分析，于是便有了最初的matplotlib。John Hunter 当时所在的实验室只有一份电图分析软件的许可证，但有各式各样的工作人员，如研究生、医科学生、博士后、实习生、以及研究员，他们轮流共享该专有软件的硬件电子锁。生物医学界广泛使用MATLAB 进行数据分析与可视化，所以Hunter 着手使用基于MATLAB 的matplotlib 来代替专有软件，这样很多研究员都可以使用并且对其进行扩展。但是MATLAB 天生将数据当作浮点数的数组来处理。然而在实际情况中，癫痫手术患者的医疗记录具有多种数据形式（CT、MRI、ECoG 与EEG 等），并且存储在不同的服务器上。MATLAB 作为数据管理系统勉强能应付这样的复杂性。由于感到MATLAB 不适合于这项任务，Hunter 开始编写一个新的建立在用户接口工具GTK+（当时是Linux下的主流桌面视窗系统）之上的Python 应用程序。
<br>
所以 matplotlib这一GTK+应用程序最初便被开发成EEG/ECoG可视化工具。这样的用例决定了它最初的软件架构。matplotlib最初的设计也服务于另一个目的：代替命令驱动的交互式图形生成（这一点 MATLAB做得很好）工具。MATLAB的设计方法使得加载数据文件与绘图这样的任务非常简单，而要使用完全面向对象的API则会在语法上过于繁琐。所以 matplotlib也提供状态化的脚本编程接口来快速、简单地生成与 MATLAB类似的图形 。因为 matplotlib是Python库，所以用户可以使用 Python中各种丰富的数据结构，如列表、辞典与集合等等。
![最初的matplotlib 程序——ECoG 查看器](https://github.com/Wayne1234/show/blob/master/matplot.png)
## 2. matplotlib软件架构概述
顶层的matplotlib对象名为Figure，它包含与管理某个图形的所有元素。matplotlib必须完成的一个核心架构性任务是实现Figure的绘制与操作框架，并且做到该框架与Figure到用户视窗接口或硬拷贝渲染行为是分离的。这使得我们可以为Figure添加越来越复杂的特性与逻辑，同时保持“后端”或输出设备的相对简化。matplotlib不仅封装了用于向多种设备渲染的绘图接口，还封装了基本事件处理以及多数流行的用户界面工具的视窗功能。因此，用户可以创建相当丰富的交互式图形算法与用户界面工具（用到可能存在的鼠标与键盘），而又不必修改matplotlib已经支持的6种界面工具。要实现这些，matplotlib的架构被逻辑性地分为三层。这三层逻辑可以视为一个栈。每层逻辑知道如何与其下的一层逻辑进行通信，但在下层逻辑看来，上层是透明的。这三层从底向上分别为：后端、美工与脚本。
### 2.1 后端
matplotlib逻辑栈最底层是后端，它具体实现了下面的抽象接口类：
* FigureCanvas 对绘图表面（如“绘图纸”）的概念进行封装。
* Renderer执行绘图动作（如“画笔”）。
* Event处理键盘与鼠标事件这样的用户输入。

对于如 Qt 这样的用户界面工具，FigureCanvas 中包含的具体实现可以完成三个任务：将自身嵌入到原生的 Qt 视窗（QtGui.QMainWindow）中，能将 matplotlib的 Renderer命令转换到canvas上（QtGui.QPainter），以及将原生Qt事件转换到matplotlib的Event框架下（ 后者产生回调信号让上行监听者进行处理）。抽象基类定义在matplotlib.backend_bases 中 ， 且 所 有 派 生 类 都 定 义 在 如
matplotlib.backends.backend_qt4agg这样的专用模块中。对于专门生成硬拷贝输出（如 PDF、PNG、SVG 或 PS）的纯图像后端而言，FigureCanvas 的实现可能只是简单地建立一个类似文件的对象，其中定义默认的文件头、字体与宏函数，以及 Renderer 创建的个别对象（如直线、文本与矩形等）。Renderer的任务是提供底层的绘图接口，即在画布上绘图的动作。上文已经提到，最初的matplotlib 程序是一个基于GTK+的ECoG 查看器，而且很多早期设计灵感都源自当时已有的 GDK/GTK+的 API。最初 Renderer 的 API源自 GDK的 Drawable接口，后者实现了draw_point、draw_line、draw_rectangle、draw_image、draw_polygon 以及draw_glyphs 这样的基本方法。我们完成的每个不同后端——最早有 PostScript 与GD——都实现了 GDK的 Drawable，并将其转换为独立于后端的原生绘图命令。如上所述，这毫无必要地增加了后端的实现复杂度，原因是单独实现 Drawable造成函数泛滥。此后，Renderer 已经被极大的简化，将 matplotlib移植到新的用户界面或文件格式已经是非常简单的过程。一个对matplotlib 有利的设计决定是支持使用C++模板库Anti-Grain Geometry（缩写为agg[She06]）的基于像素点的核心渲染器。这是一个高性能库，可以进行2D 反锯齿渲染，生成的图像非常漂亮。matplotlib 支持将agg 后端渲染的像素缓存插入到每种支持的用户界面中，所以在不同的UI 与操作系统下都能得到精确像素点的图形。因为matplotlib生成的PNG 输出也使用agg 渲染器，所以硬拷贝与屏幕显示完全相同，也就是说在不同的UI 与操作系统下，PNG 的输出所见即所得。matplotlib的Event 框架将 key-press-event 或 mouse-motion-event 这样的潜在 UI事件映射到 KeyEvent或MouseEvent 类。用户可以连接到这些事件进行函数回调，以及图形与数据的交互，如要pick 一个或一组数据点，或对图形或其元素的某方面性质进行操作。下面的示例代码演示了当用户键入‘t’时，对Axes窗口中的线段进行显示开关。

    import numpy as np
    import matplotlib.pyplot as plt
    
    def on_press(event):
    	if event.inaxes is None:return
    	for line in event.inaxes.lines:
    		if event.key=='t':
    			visible=line.get_visible()
    			line.set_visible(not visible)
    	event.inaxes.figure.canvas.draw()
    	
    	fig,ax=plt.subplots(1)
    	fig.canvas.mpl_connect('key_press_event',on_press)
    	ax.plot(np.random.rand(2,20))
    	plt.show()

对底层UI 事件框架的抽象使得matplotlib 的开发者与最终用户都可以编写UI 事件处理代码，而且“一次编写，随处运行”。譬如，在所有用户界面下都可以对matplotlib 图像进行交互式平移与放缩，这种交互式操作就是在matplotlib 的事件框架下实现的。

### 2.2 Artis层
Artist层次结构处于 matplotlib的中间层，负责很大一部分繁重的计算任务。延续之前将后端的 FigureCanvas 看作画纸的比喻，Artis 对象知道如何用Renderer（画笔）在画布上画出墨迹。matplotlib中的 Figure就是一个Artist 对象实例。标题、直线、刻度标记以 及 图 像 等 等 都 对 应 某个Artist 实 例（ 如 图 11.3 ）。Artist 的 基 类 是matplotlib.artist.Artist，其中包含所有 Artist的共享属性，包括从美工坐标系统到画布坐标系统的变换（后面将详细介绍）、可见性、定义用户可绘制区域的剪切板、标签，以及处理“选中”这样的用户交互动作的接口，即在美工层检测鼠标点击事件。
![Figure 11.2 A](https://github.com/Wayne1234/show/blob/master/Figure%2011.2A.png)
<br>图11.2：matplotlib 生成的图形
![Figure 11.3](https://github.com/Wayne1234/show/blob/master/Figure%2011.3.png)
<br>图11.3：用于绘制图11.2的Artist 实例的层次结构
<br>
<br>
Artist层于后端之间的耦合性存在于 draw 方法中。譬如，下面假想的SomeArtist 类是Artist的子类，它要实现的关键方法是 draw，用来传递给后端的渲染器。Artist不知道渲染器要向哪种后端进行绘制（PDF、SVG 与GTK+绘图区等），但知道 Renderer的 API，并且会调用适当的方法（draw_text 或 draw_path）。因为 Renderer 能访问画布，并且知道如何绘制，所以 draw方法将 Artist的抽象表示转换为像素缓存中的颜色、SVG 文件中的轨迹或者其他具体表示。

    class SomeArtist(Artist):
	'An example Artist that implements the draw method'
	
	def draw(self,render):
		"""Call the appropriate renderer methods to paint self onto canvas"""
		if not self.get_visible(); return
		
		#create some objects and use renderer to draw self here
		renderer.draw_path(graphics_context,path,transform)

该层次结构中有两种类型的 Artist。基本 Artist 表示我们在图形中能看到的一类对象，如Line2D、Rectangle、Circle 与Text。复合 Artist 是Artist 的集合，如Axis、Tick、与 Figure。每个复合Artsit 可能包含其他复合 Artist 与基本Artist。譬如，Figure包含个或多个Axes，并且Figure的背景是基本的 最重要的复合 Artist 是 Axes，其中定义了大多数 matplot的绘图方法。Axes不仅仅大多数构成绘图背景（如标记、轴线、网格线、色块等）的图形元素，还包括了大量生成本 Artist并添加到Axes 实例中的帮助函数。譬如，表11.1列出了一些Axes函数，这些
函数进行对象的绘制，并将它们存储在Axes实例中。
<br>
表11.1：Axes的方法样例及其创建的Artist 实例<br>
<table>
        <tr>
            <th>方法</th>
            <th>创建对象</th>
            <th>存储位置</th>
        </tr>
        <tr>
            <td>Axes.imshow</td>
            <td>一到多个matplotlib.image.AxesImage</td>
            <td>Axes.images</td>
        </tr>
        <tr>
            <td>Axes.hist</td>
            <td>大量matplotlib.patch.Rectangle</td>
            <td>Axes.patches</td>
        </tr>
        <tr>
            <td>Axes.plot</td>
            <td>一到多个matplotlib.lines.Line2D</td>
            <td>Axes.lines</td>
        </tr>
</table>

下面这个简单的 Python脚本解释了以上架构。它定义了后端，将 Figure链接至该后端，然后使用数组库numpy 创建10,000个正太分布的随机数，最后绘制出它们的柱状图。
