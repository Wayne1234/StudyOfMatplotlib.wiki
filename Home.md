# **Matplotlib**
> matplotlib是一个基于Python的绘图库，它完整地支持2D绘图以及有限支持三维绘图，它被广泛用于Python科学计算界。该绘图库致力于能适应广泛的用户需求。它可以根据所选的用户接口工具来嵌入绘图算法。与此同时，对于使用GTK+、Qt、Tk、FLTK、wxWidgets与Cocoa的所有主要桌面操作系统，matplotlib 能支持交互式绘图。在Python 的交互式shell 中，我们可以使用简单的、过程式的命令交互式地调用matplotlib 来生成图形，与使用Mathematica、IDL 或者MATLAB 绘图非常相似。matplotlib 也可以嵌入到无报文头的Web 服务器中，以提供基于光栅（如PNG 格式）与向量（如Postscript、PDF 以及纸面效果很好的SVG 格式）这两种格式的图形硬拷贝。

## 1. 硬件锁问题
我们其中一位开发者（John Hunter）与他的研究癫痫症的同事们试图在不借助专有软件的情况下进行脑皮层电图（ECoG）分析，于是便有了最初的matplotlib。John Hunter 当时所在的实验室只有一份电图分析软件的许可证，但有各式各样的工作人员，如研究生、医科学生、博士后、实习生、以及研究员，他们轮流共享该专有软件的硬件电子锁。生物医学界广泛使用MATLAB 进行数据分析与可视化，所以Hunter 着手使用基于MATLAB 的matplotlib 来代替专有软件，这样很多研究员都可以使用并且对其进行扩展。但是MATLAB 天生将数据当作浮点数的数组来处理。然而在实际情况中，癫痫手术患者的医疗记录具有多种数据形式（CT、MRI、ECoG 与EEG 等），并且存储在不同的服务器上。MATLAB 作为数据管理系统勉强能应付这样的复杂性。由于感到MATLAB 不适合于这项任务，Hunter 开始编写一个新的建立在用户接口工具GTK+（当时是Linux下的主流桌面视窗系统）之上的Python 应用程序。
<br>
所以 matplotlib 这一 GTK+应用程序最初便被开发成 EEG/ECoG 可视化工具。这样的用例决定了它最初的软件架构。matplotlib 最初的设计也服务于另一个目的：代替命令驱动的交互式图形生成（这一点 MATLAB 做得很好）工具。MATLAB 的设计方法使得加载数据文件与绘图这样的任务非常简单，而要使用完全面向对象的 API 则会在语法上过于繁琐。所以 matplotlib 也提供状态化的脚本编程接口来快速、简单地生成与 MATLAB 类似的图形 。因为 matplotlib 是 Python 库，所以用户可以使用 Python 中各种丰富的数据结构，如列表、辞典与集合等等。