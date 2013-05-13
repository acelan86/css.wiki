9 可视化格式模型
===
## 9.1 可视化格式模型介绍
本章和下章描述可视化格式模型：用户代理为视觉媒体处理文档树的方式。

在可视化格式模型中，文档树中的每一个元素按照盒模型生成0个或多个盒。这些盒的布局由以下定义决定：

* 盒子的尺寸和类型
* 定位方案（正常流，浮动和绝对定位）
* 文档树中的元素之间的关系
* 外部信息（例如，视窗大小，图片元素的本身尺寸等）

本章和下章定义的属性应用于`页面媒体`和`延伸媒体`，然而，在页面媒体中，margin属性有不同的意义（详见页面模型）。

可视化格式模型没有明确说明格式模型的所有特征（例如，它没有明确letter-spacing算法）。因此，用户代理对这些规范没有覆盖到的格式化问题可能有不同的实现。


### 9.1.1 视窗

延展媒体的用户代理通常提供一个视窗（屏幕上一个窗口或者其他显示区域）供用户查阅文档。当视窗大小改变的时候用户代理会改变文档布局（见初始化包含块）。

当视窗比文档渲染出来的画布区域小时，用户代理应该提供一个滚动机制。每个画布至少应该有一个视窗，但用户代理可以渲染出多个画布（例如：给同一个文档提供不同的展现）。

### 9.1.2 包含块（containing blocks）
在CSS2.1中，很多盒的位置和大小的计算与一个叫做“`包含块containing block`”的矩形盒子的边缘相关。通常，生成的盒子给它的子孙盒充当包含块的角色；我们说这个盒子为他的子孙“建立”了包含块。“盒子的包含块”的说法，意思是指“在这个盒子中存在的那个包含块”， 并不是说包含块是盒子生成的。

每个盒子被赋予一个与它的包含块相关的位置，但不受包含块限制；它可以溢出。

如何计算包含块尺寸的细节在下一个章节描述。

## 9.2 控制盒的产生
接下来的段落描述可能在CSS2.1中生成的盒子的类型。盒子类型产生的影响，从某种程度上说，是指它在可视化格式模型中的行为。下面要描述的“display”属性，就可以指定一种盒子的类型。

### 9.2.1 块级元素（block-level elements）和块盒（block boxes）
`块级元素（block-level elements）`是指那些在源文档中以块方式来展现的元素（例如，段落）。下面的这些display属性的值让一个元素成为块级元素：“block”，“list-item”和“table”。

`块级盒（block-level boxes）`是指那些作用在一个`块格式化上下文`中的盒。每个块级元素生成一个主要块级盒，这个块级盒包含了块级元素的子孙盒以及它们生成的内容，并且同时参与了所有的定位方案。除了主要块级盒外，有些块级元素还可能会生成额外的盒子：比如“list-item”元素。这些额外的盒子与主要块级盒有同样的行为。

除了table盒之外，其他的盒将在下面的章节进行描述，而抛开元素来说，一个块级盒也是一个块容器(盒)（block container box）。一个块容器(盒)只能包含块级盒或者建立一个只能包含行内盒的`行内格式化上下文`<sup>1</sup>。不是所有的块容器(盒)都是块级盒：[non-replaced]行内盒和[non-relaced]table cell是块容器(盒)但不是块级盒<sup>2</sup>。同时是块容器的块级盒称为`块盒`。

> 译注1：这里定义了块容器只能包含块级盒，或者建立行内格式化上下文，两者不能同时存在，也就是下面讲到的为什么需要匿名盒的概念，用来保证不会同时存在包含块级盒和行内盒。

> 译注2：这里的意思应该是拥有inline-block属性的盒子和拥有table-cell的盒子它们是一个块容器（盒）并且是一个行内级盒，它的内部按照块容器布局，外部按照行内方式布局。

“块级盒block-level box”, “块容器(盒)block container box ”，“块盒block box”这三个术语有时候被明确的简写成”块block”<sup>1</sup>。

> 译注1：如果没有元素的概念，假设所有元素都是盒，那么块级盒也是块容器，那么这个块级盒就也称为块盒，三者的包含关系像这样[块容器，[块级盒（块盒）]]

#### 9.2.1.1 匿名块盒（anonymous block boxes）
文档中这样的代码：
```html
<div>
    some text
    <p>more test
</div>
```
（并且假设div和p都有属性“display：block”），div看起来有行内内容跟块内容。为了把定义格式化变得简单，我们假设这里存在一个匿名块盒包围“some text”。

![匿名盒](http://www.w3.org/TR/CSS21/images/anon-block.png "图中展示了三个盒子，其中有一个时上文说到的匿名盒子")

换句话说：如果一个块容器（盒）（就像上面div生成的那个）内部有一个块级盒（就像上面的P），那么我们强制它的内部必须只能有块级盒。

当一个行内盒包含一个流内的块级盒时，该行内盒（和与它在同一个line box的它的行内祖先）将折断环绕这个块级盒（和任何连续的或者被重复的空白和/或流外元素分开的块级兄弟结点），将行内盒分隔成两个盒子（即使盒子这两个盒子有一边是空的），每一边都是一个块级盒<sup>1</sup>。在分割处前后的所有line box都被匿名块盒围住，而行内盒中的块级盒变成这些匿名块盒的兄弟节点。当这样一个行内盒被相对定位方式影响时，最终任何的变化都会影响包含在这个行内盒中的块级盒。

> 译注1：这里怎么理解？

下面展示的例子应用了这个模型：
```css
p{ display: inline }
span{ display:block }
```
使用上面css的文档如下：
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
    <HEAD>
        <TITLE>Anonymous text interrupted by a block</TITLE>
    </HEAD>
    <BODY>
        <P>
            This is anonymous text before the SPAN.
            <SPAN>This is the content of SPAN.</SPAN>
            This is anonymous text after the SPAN.
        </P>
    </BODY>
```
P元素包含一个匿名文本片段（C1），后面跟随着一个块级元素，后面再跟随着另外一个匿名文本片段（C2）。最终的盒子将会是一个块盒展现再BODY中，它包含了一个包裹C1的匿名块盒，SPAN块盒盒另外一个包裹C2的匿名块盒。

匿名块盒的属性继承自包裹它的非匿名盒（例如，本小节"匿名块盒"标题下面的那个例子, DIV的那个）。非继承属性使用它们的初始化值。举个例子，匿名盒的`font`属性继承自DIV，但是`margin`是0.

在生成了匿名块盒的元素上设置的属性作用于这些匿名块盒与内容。例如，在上面的例子中，如果给P元素设置border，border将围在C1（结尾的线是开的）和C2（起始的线是开的）周围。<sup>1</sup>

> 译注1：见example2.html的运行结果

Some user agents have implemented borders on inlines containing blocks in other ways, e.g., by wrapping such nested blocks inside "anonymous line boxes" and thus drawing inline borders around such boxes. As CSS1 and CSS2 did not define this behavior, CSS1-only and CSS2-only user agents may implement this alternative model and still claim conformance to this part of CSS 2.1. This does not apply to UAs developed after this specification was released.

当解决百分比值时匿名块盒将被忽略而使用下面的作为参考：最接近的非匿名祖先盒将被用来替代这个匿名块盒。例如，如果上面那个例子中，DIV的匿名块盒的儿子节点需要知道它的包含块的高度以用于解决百分比高度问题，那么它将使用DIV形成的那个包含块的高度，而不是匿名块盒的高度。

### 9.2.2 行内级元素（inline-level elements）和行内盒（inline boxes）
`行内级元素`是指源文档中不为内容生成新块的那些元素；内容被分配在多行（例如，一个段落中的强调部分，行内图片等等）。下面的“display”值将元素变成行内级：“inline”，“inline-table”，和“inline-block”。行内级元素生成行内级盒，这些盒处于一个行内格式化上下文中。

`行内盒`是指它是行内级的并且它的内容处于它的包含行内格式化上下文中。一个“display”值为“inline”的‘non-replaced’元素生成一个行内盒。不是行内盒的行内级盒（例如replaced行内级元素，inline-block元素盒inline-table元素）被称为原子行内级盒因为它们以一个简单的不透明盒方式参与它们的行内格式化上下文。

####　9.2.1.1 匿名行内盒（anonymous inline boxes）
直接包含在一个块容器元素（不是一个行内元素）的文本必须被当作一个匿名行内元素。

像下面这样的一段html标记文档：
```html
<p>some <em>emphasized</em> text</p>
```
`<p>`生成一个块盒，内部包含了一些行内盒。
包含“emphasized”文本的盒子是一个通过行内元素（`<em>`）生成的行内盒，而其他的盒子（“some”和“text”）是通过块级元素（`<p>`）生成的行内盒，因为它们没有一个相关联的行内级元素。

这些匿名行内盒从他们的父块级盒继承可继承属性。不可继承的属性使用它们的默认值。在这个例子中，匿名行内盒的颜色继承自P，但背景是透明的。

空白内容将根据“white-space”的属性值依次被折叠而不会生成任何匿名行内盒。

如果清楚了匿名盒类型的意义，在规范中可以简单地将匿名行内盒和匿名块盒称为匿名盒。

在格式化table中将会有更多类型的匿名盒出现。

### 9.2.3 run-in boxes
[该节的存在是为了使章节号和之前的草案一致。“`display：run-in`”现在定义在CSS3中（详见css基本盒模型）。]

### 9.2.4 “display”属性
“display”
value: inline|block|list-item|inline-block|table|inline-table|table-row-group|table-header-group|table-footer-group|table-row|table-column-group|table-column|table-cell|table-caption|none|inherit
initial: inline
applies to: all elements
inherited: no
percentages: N/A
media: all
computed value: see text

这个属性的值含义如下：
block




## 9.3 定位方案
在CSS2.1中，盒可以按照三种定位方案进行布局：

1. `正常流`。在CSS2.1中，正常流包含块级盒的块格式（block-formatting），行内盒的行内格式（inline-foramtting），以及块级和行内级盒的相对定位（relative positioning）。
2. `浮动`。在浮动模型中，盒首先根据正常流布局，然后取出流尽可能的往左或往右排布。内容会随着浮动的边流动。
3. `绝对定位`。在绝对定位模型中，盒子彻底从正常流中被移除（它不再对后面的兄弟节点产生影响）并且被赋予一个与包含块相关的位置。

如果一个元素被浮动，绝对定位或者它是一个根元素，那么它被称为流外元素（out of flow）。如果一个元素不是流外元素，那么它被成为流内元素。一个元素A的流是指由A和那些最接近流外元素，祖先是A的流内元素组成的集合。

> *注意：CSS2.1的定位方案让作者通过避免那些为了实现布局效果的深度陷阱（例如： 不可见的图片），从而使他们的文档更容易理解。

### 9.3.1 选择一种定位方案：“position”属性


### 9.3.2 盒偏移：“top”，“right”，“bottom”，“left”



## 9.4 正常流（normal flow）
在正常流中的盒属于一个格式上下文（formatting context），可能是块或者行内，但不能两者都是。块级盒处于一个块格式化上下文（block formatting context）中。行内盒处于一个行内格式化上下文（inline formatting context）中。

### 9.4.1 块格式化上下文（block formatting context）
浮动，绝对定位元素，不是块盒的块容器（例如inline-blocks, table-cells和table-captions）和拥有除了“visible”以外值的“overflow”属性的块盒（除非当这个值被传播到视窗）会为它们的内容建立一个新的块格式化上下文。

在一个块格式化上下文中，盒从包含块顶部开始，按垂直方向一个接一个进行布局。两个相邻兄弟盒之间的垂直距离由“margin”属性决定。在块格式化上下文中紧邻的块级盒之间的垂直margin会折叠。

在一个块格式化上下文中，每个盒的左外边缘和包含块的左边缘对齐（在从右到左的格式中，右边缘对齐）。这甚至对于浮动元素也是正确的（尽管由于浮动，盒子的line boxe会收缩），除非这个盒子建立一个新的块格式化上下文（在这种情况下由于浮动元素的原因盒子会变得很窄）。

For information about page breaks in paged media, please consult the section on allowed page breaks.

### 9.4.2 行内格式化上下文（inline formatting context）
在一个行内格式化上下文中，盒从包含块的顶部开始，按水平方向一个接一个进行布局。水平方向的margin，borders和padding被展现在这些盒之间。盒可以在垂直方向上按照不同的方式对齐：按照它们的底部或者顶部对齐，或者按照他们内部的文本基线（baseline）对齐。包含这些构成一条线的盒子的矩形区域称为`line box`。

line box的宽度取决于包含块和浮动的存在。line box的高度取决于本章行高的计算中给出的规则。

一个line box对于它包含的所有盒总是足够高的。可是，它也可能高于它包含的盒中最高的那个（如果，举个例子，boxes are aligned so that baseline up）。当一个盒B的高度小于包含它的line box的高度时，B在这个line box中的垂直方向对齐方式取决于“vertical-align”属性。当几个行内级盒无法在一个line box中处于一个水平线时，它们被分发给两个或者更多的垂直堆叠（vertically-stacked）的line box。也就是说，一个段落是line box的一个垂直栈（vertical stack）。line box被紧密的堆叠（除非特别声明）但永远不会重叠。

总的来说，一个line box的左边缘和它的包含块的左边缘对齐而且它的右边缘和包含块的右边缘对齐。但是，浮动的盒会在包含盒的边缘和line box的边缘之间。也就是说，虽然在一个相同行内格式化上下文中的line box普遍拥有相同的宽度（包含盒的宽度），但是由于浮动元素导致水平方向的可用空间的减少，它们可能在宽度方面有差异。在同一个行内格式化上下文中的line box普遍在高度上面有差异（例如，当其他元素只包含文本而有一个元素包含一个高的图片时）。

当在一行中的所有行内级盒的宽度和比包含他们的line box小时，它们在line box中的水平位置的分配方式取决于“text-align”属性。如果这个属性的值是“justify”，用户代理尽可能将拉伸行内盒中的单词和空白（但inline-table和inline-block盒不会）。

当一个行内盒超出一个line box的宽度，它被分割成多个盒并且这些盒被分配到多个line box中。如果一个行内盒无法被分割（例如，如果这个行内盒包含了一个字符，或者语言中规定的单词折断规则不允许它在行内盒中被折断，或者如果这个行内盒被一个white-space为nowrap的值所影响，或者是一个pre），那么行内盒会溢出line box。

当一个行内盒被分割开，margins，borders和padding在分割发生的地方被忽略（没有视觉效果）。

由于双向文本处理方式（bidirectional text processing），相同line box中的行内盒也可能被分割成多个盒。

line box被按需创建用于保持行内级内容在一个行内格式化上下文中。不包含文本，不包含加工过的空白，不包含非0 margin， borders的行内元素，和不包含其他流内内容（如图片，inline-block元素或者inline table），还有不是已一个加工过的新行结尾的line box，在用于决定它们内部元素的位置的目的下必须作为一个0高度的line box处理，并且在其他目的下必须当作不存在处理。

这里有一个解释行内盒的例子。下面段落（通过HTML块级元素P创建）包含了匿名文本分散在EM元素和STRONG元素之间。

```html
<p>several <em>emphasized words</em> appear 
<strong>in this</strong> sentence, dear.</p>
```
p元素生成一个块盒包含了5个行内盒，三个时匿名的：

* 匿名的：“several”
* EM：“emphasized words”
* 匿名的：“appear”
* STRONG：“in this”
* 匿名的：“sentence，dear”

格式化这个段落，用户代理将这5个盒子流入line box。在这个例子中，P元素为line box建立一个包含块。如果这个包含块足够宽，所有的行内盒将放置在一个line box中。像下面这样：

<div style="width:1000px">
    <p>several <em>emphasized words</em> appear <strong>in this</strong> sentence, dear.</p>
</div>

如果不是，行内盒将被分割并分发到多个line box中。之前的那个段落可能会被分成下面这样：

<div style="width:240px">
    <p>several <em>emphasized words</em> appear <strong>in this</strong> sentence, dear.</p>
</div>

或者这样
<div style="width:140px">
    <p>several <em>emphasized words</em> appear <strong>in this</strong> sentence, dear.</p>
</div>

在前面那个例子中，EM盒子被分割成两个EM盒子（称作“split1”和“split2”）.margins，borders，padding，或者text-decorations不可见在split1之后和split2之前。

考虑下面的例子：
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
<HTML>
  <HEAD>
    <TITLE>Example of inline flow on several lines</TITLE>
    <STYLE type="text/css">
      EM {
        padding: 2px; 
        margin: 1em;
        border-width: medium;
        border-style: dashed;
        line-height: 2.4em;
      }
    </STYLE>
  </HEAD>
  <BODY>
    <P>Several <EM>emphasized words</EM> appear here.</P>
  </BODY>
</HTML>
```

依赖p的宽度，盒子将按照下面的方式分配：

![匿名行内盒](http://www.w3.org/TR/CSS21/images/inline-layout.png)

* margin被插入在“emphasized”的前面和“words”的后面。
* padding被插入在“emphasized”的前面，上面，下面和“words”的后面，上面和下面。虚线被渲染在每一个情况的三边上。

> 译注：见example3.html，缩小浏览器窗口大小再看看？

### 9.4.3 相对定位
当一个盒子根据正常流或者浮动布局的时候，它可能相对于这个位置被改变。称为相对定位。用这种方法偏移一个盒子（B1）对盒子（B2）没有影响，如下：当如果B1没有偏移且在B1被赋予偏移量之后B2没有被重新定位。这表明相对定位可能导致盒子重叠。尽管如此，如果相对定位造成一个“overflow：auto”或者“overflow：scroll”的盒子溢出，用户代理必须允许用户访问这个内容（在它的偏移位置），也就是，通过创建滚动条，可能会影响布局。 

相对定位的盒子保持他的正常流的大小，包括为它保留的原始断行和空白。包含块这个章节说明了何时一个相对定位盒子会建立一个新的包含块。

对于相对定位的元素，“left”和“right”水平移动盒子，而不改变他们的大小。“left”将盒子往右移动而“right”将它们往左移动。Since boxes are not split or stretched as a result of "left" or "right"，被用到的值永远是：left=-right。

如果“left”和“right”的值都是“auto”（它们的默认值），使用的值是“0”（例如，盒子保持在它原有的位置）。

如果“left”是“auto”，它使用的值是“right”的负数（例如，盒子移动到左边“right”的值的地方）。

如果“right”是“auto”，它使用的值是“left”的负数。

如果“left”和“right”的值都不是“auto”，位置超出约束，而它们中的某一个会被忽略。如果包含块的“direction”属性值是“ltr”，“left”的值胜出而“right”的值将变成负的“left”的值。如果包含块的“direction”属性值是“rtl”，“right”的值胜出而“left”的值被忽略。

*例子*。下面的三个规则是等价的：

```css
div.a8 { position: relative; direction: ltr; left: -1em; right: auto }
div.a8 { position: relative; direction: ltr; left: auto; right: 1em }
div.a8 { position: relative; direction: ltr; left: -1em; right: 5em }
```
“top”和“bottom”属性向上或向下移动相对定位元素而不改变它们的大小。“top”把盒子向下移动而“bottom”把盒子向上移动。since boxes are not split or stretched as a result of "top" or "bottom", 使用的值永远是：top=-bottom。

如果两个值都是“auto”，它们使用的值都是“0”。如果其中有一个是“auto”，它将变成另外一个的负值。如果两个都不是“auto”， “bottom”被忽略（例如，“bottom”所使用的值是“top”的值的负数）。

> Note. Dynamic movement of relatively positioned boxes can produce animation effects in scripting environments (see also the 'visibility' property). Although relative positioning may be used as a form of superscripting and subscripting, the line height is not automatically adjusted to take the positioning into consideration. See the description of line height calculations for more information.

相对定位的例子在本章正常流，浮动和绝对定位的比较中提供。

## 9.5 浮动
浮动是指一个盒在当前行中被换到左边或者右边。浮动最有意思的特点是内容将沿着它的边缘流动（或者可以通过“clear”属性阻止它们这么做）。内容从一个左浮盒的右边往下或者从一个右浮盒的左边往下流动。下面是对浮动定位方式盒内容流动的介绍；“float”属性的描述给出了精确的控制浮动行为的规则。

一个浮动盒被变换到左边或者右边知道它的外边缘接触到包含盒的边缘或者他的外边缘接触到另外一个浮动元素。如果在一个line box中，浮动盒的外顶部和当前line box的顶部对齐。

如果没有足够的水平空间容纳浮动元素，它会往下直到有合适的空间或者不再有浮动元素存在。

Since a float is not in the flow, non-positioned block boxes created before and after the float box flow vertically as if the float did not exist. However, the current and subsequent line boxes created next to the float are shortened as necessary to make room for the margin box of the float.

当存在一个垂直位置全部满足下面四个条件时，一个line box和一个浮动元素相邻：
	
1. 在line box顶部上或在line box顶部的下面。（at or below）。
2. 在line box底部上或在line box底部的上面。（at or above）。
3. 在浮动元素margin边缘的顶部的下面。（below）。
4. 在浮动元素margin边缘的底部的上面。（above）。

>*注意：这里意味着0高度或者负高度的float元素不会缩短line box。

如果一个缩短line box太小以至于无法包含任何内容，那么line box将被向下移动（它的宽度将被重新计算）直到某个内容合适或者不在存在浮动元素。任何这个浮动盒之前，在当前行的内容将被在同一行重新流动，在浮动元素的另一边。换句话说，如果行内级盒被放置在一个左浮的盒子之前的行中is encountered that fits在剩下的line box空间，这个左浮元素被防止在那行中，与line box的顶部对齐，然后该行中这个先前的行内级盒将
相应的移动到浮动元素的右边（这个右边是左浮元素的另外一边），对于rtl和右浮元素亦是如此。

table的border box，块级replaced元素，或者建立了一个新的块格式化上下文的正常流中的元素（例如拥有除了“visible”的值外的值的“overflow”属性的元素） must not overlap the margin box of any floats in the same block formatting context as the element itself。If necessary, implementations should clear the said element by placing it below any preceding floats, but may place it adjacent to such floats if there is sufficient space. They may even make the border box of said element narrower than defined by section 10.3.3. CSS2 does not define when a UA may put said element next to the float or by how much said element may become narrower。

*例子*。在下面的文档片段中，包含块太窄以至于无法包含和浮动元素相邻的内容，因此内容被移动到浮动元素的下面，它在line box中的对齐取决于`text-align`属性。

```css
p { width: 10em; border: solid aqua; }
span { float: left; width: 5em; height: 5em; border: solid blue; }
...
<p>
  <span> </span>
  Supercalifragilisticexpialidocious
</p>
```

这个片段看起来像这样：

![浮动](http://www.w3.org/TR/CSS21/images/supercal.png)

多个浮动元素是紧邻的，而且这个模型也应用于相同行中的紧邻的浮动元素。

下面的规则通过class=“icon”将所有的img盒浮动到左边（并且设置margin为0）：

```css
img.icon { 
  float: left;
  margin-left: 0;
}
```

思考洗面的HTML源代码和样式表：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
<HTML>
  <HEAD>
    <TITLE>Float example</TITLE>
    <STYLE type="text/css">
      IMG { float: left }
      BODY, P, IMG { margin: 2em }
    </STYLE>
  </HEAD>
  <BODY>
    <P><IMG src=img.png alt="This image will illustrate floats">
       Some sample text that has no other...
  </BODY>
</HTML>
```

IMG盒被浮动到左边。随后的内容被格式化到浮动元素的右边，从与浮动元素相同的行开始。由于浮动元素的存在，浮动右边的line box太短，但取得它们的“normal”宽度（P元素建立的包含块的宽度）在浮动后。这个文档可能被像下面那样格式：

![浮动](http://www.w3.org/TR/CSS21/images/floateg.png)

如果文档是下面这样，格式化将会很精确的一致：

```html
<BODY>
  <P>Some sample text 
  <IMG src=img.png alt="This image will illustrate floats">
           that has no other...
</BODY>
```
because the content to the left of the float is displaced by the float and reflowed down its right side.

As stated in section 8.3.1, the margins of floating boxes never collapse with margins of adjacent boxes. Thus, in the previous example, vertical margins do not collapse between the P box and the floated IMG box.

The contents of floats are stacked as if floats generated new stacking contexts, except that any positioned elements and elements that actually create new stacking contexts take part in the float's parent stacking context. A float can overlap other boxes in the normal flow (e.g., when a normal flow box next to a float has negative margins). When this happens, floats are rendered in front of non-positioned in-flow blocks, but behind in-flow inlines.

Here is another illustration, showing what happens when a float overlaps borders of elements in the normal flow.

![浮动](http://www.w3.org/TR/CSS21/images/float2p.png)

一个浮动的图片遮盖了和它重叠的块盒的边框。

下面的例子表明“clear”属性的用法，用来防止内容紧随一个浮动元素流动。

假定一个像这样的规则：

```css
p{clear: left}
```
格式化结果看起来像这样：

![清除浮动](http://www.w3.org/TR/CSS21/images/floatclear.png)

两个段落都被设置了“clear：left”属性，这导致了第二个段落被“往下推”到浮动元素的下方——“空隙”被添加到它的上margin处以达到这个效果（见“clear”属性）。

### 9.5.1 定位浮动元素：“float”属性
'float'
Value:  	left | right | none | inherit
Initial:  	none
Applies to:  	all, but see 9.7
Inherited:  	no
Percentages:  	N/A
Media:  	visual
Computed value:  	as specified
This property specifies whether a box should float to the left, right, or not at all. It may be set for any element, but only applies to elements that generate boxes that are not absolutely positioned. The values of this property have the following meanings:

left
The element generates a block box that is floated to the left. Content flows on the right side of the box, starting at the top (subject to the 'clear' property).
right
Similar to 'left', except the box is floated to the right, and content flows on the left side of the box, starting at the top.
none
The box is not floated.
User agents may treat float as 'none' on the root element.

Here are the precise rules that govern the behavior of floats:

The left outer edge of a left-floating box may not be to the left of the left edge of its containing block. An analogous rule holds for right-floating elements.
If the current box is left-floating, and there are any left-floating boxes generated by elements earlier in the source document, then for each such earlier box, either the left outer edge of the current box must be to the right of the right outer edge of the earlier box, or its top must be lower than the bottom of the earlier box. Analogous rules hold for right-floating boxes.
The right outer edge of a left-floating box may not be to the right of the left outer edge of any right-floating box that is next to it. Analogous rules hold for right-floating elements.
A floating box's outer top may not be higher than the top of its containing block. When the float occurs between two collapsing margins, the float is positioned as if it had an otherwise empty anonymous block parent taking part in the flow. The position of such a parent is defined by the rules in the section on margin collapsing.
The outer top of a floating box may not be higher than the outer top of any block or floated box generated by an element earlier in the source document.
The outer top of an element's floating box may not be higher than the top of any line-box containing a box generated by an element earlier in the source document.
A left-floating box that has another left-floating box to its left may not have its right outer edge to the right of its containing block's right edge. (Loosely: a left float may not stick out at the right edge, unless it is already as far to the left as possible.) An analogous rule holds for right-floating elements.
A floating box must be placed as high as possible.
A left-floating box must be put as far to the left as possible, a right-floating box as far to the right as possible. A higher position is preferred over one that is further to the left/right.
But in CSS 2.1, if, within the block formatting context, there is an in-flow negative vertical margin such that the float's position is above the position it would be at were all such negative margins set to zero, the position of the float is undefined.

References to other elements in these rules refer only to other elements in the same block formatting context as the float.

This HTML fragment results in the b floating to the right.

```html
<P>a<SPAN style="float: right">b</SPAN></P>
```
如果p元素足够宽，a和b将并排，看起来就像这样：
![浮动](http://www.w3.org/TR/CSS21/images/float-right.png)

### 9.5.2 紧邻浮动元素的控制流：“clear”属性

'clear'
Value:  	none | left | right | both | inherit
Initial:  	none
Applies to:  	block-level elements
Inherited:  	no
Percentages:  	N/A
Media:  	visual
Computed value:  	as specified
This property indicates which sides of an element's box(es) may not be adjacent to an earlier floating box. The 'clear' property does not consider floats inside the element itself or in other block formatting contexts.

Values have the following meanings when applied to non-floating block-level boxes:

left
Requires that the top border edge of the box be below the bottom outer edge of any left-floating boxes that resulted from elements earlier in the source document.
right
Requires that the top border edge of the box be below the bottom outer edge of any right-floating boxes that resulted from elements earlier in the source document.
both
Requires that the top border edge of the box be below the bottom outer edge of any right-floating and left-floating boxes that resulted from elements earlier in the source document.
none
No constraint on the box's position with respect to floats.
Values other than 'none' potentially introduce clearance. Clearance inhibits margin collapsing and acts as spacing above the margin-top of an element. It is used to push the element vertically past the float.

Computing the clearance of an element on which 'clear' is set is done by first determining the hypothetical position of the element's top border edge. This position is where the actual top border edge would have been if the element's 'clear' property had been 'none'.

If this hypothetical position of the element's top border edge is not past the relevant floats, then clearance is introduced, and margins collapse according to the rules in 8.3.1.

Then the amount of clearance is set to the greater of:

The amount necessary to place the border edge of the block even with the bottom outer edge of the lowest float that is to be cleared.
The amount necessary to place the top border edge of the block at its hypothetical position.
Alternatively, clearance is set exactly to the amount necessary to place the border edge of the block even with the bottom outer edge of the lowest float that is to be cleared.

Note: Both behaviors are allowed pending evaluation of their compatibility with existing Web content. A future CSS specification will require either one or the other.

Note: The clearance can be negative or zero.

Example 1. Assume (for the sake of simplicity), that we have just three boxes, in this order: block B1 with a bottom margin of M1 (B1 has no children and no padding or border), floating block F with a height H, and block B2 with a top margin of M2 (no padding or border, no children). B2 has 'clear' set to 'both'. We also assume B2 is not empty.

Without considering the 'clear' property on B2, we have the situation in the diagram below. The margins of B1 and B2 collapse. Let's say the bottom border edge of B1 is at y = 0, then the top of F is at y = M1, the top border edge of B2 is at y = max(M1,M2), and the bottom of F is at y = M1 + H.

![clear属性](http://www.w3.org/TR/CSS21/images/clearance.png)

We also assume that B2 is not below F, i.e., we are in the situation described in the spec where we need to add clearance. That means:

max(M1,M2) < M1 + H

We need to compute clearance C twice, C1 and C2, and keep the greater of the two: C = max(C1,C2). The first way is to put the top of B2 flush with the bottom of F, i.e., at y = M1 + H. That means, because the margins no longer collapse with a clearance between them:

bottom of F	= top border edge of B2	⇔
M1 + H	= M1 + C1 + M2	⇔
C1	= M1 + H - M1 - M2
= H - M2
The second computation is to keep the top of B2 where it is, i.e., at y = max(M1,M2). That means:

max(M1,M2)	= M1 + C2 + M2	⇔
C2	= max(M1,M2) - M1 - M2
We assumed that max(M1,M2) < M1 + H, which implies

C2 = max(M1,M2) - M1 - M2	< M1 + H - M1 - M2 = H - M2	⇒
C2	< H - M2
And, as C1 = H - M2, it follows that

C2 < C1
and hence

C = max(C1,C2) = C1
Example 2. An example of negative clearance is this situation, in which the clearance is -1em. (Assume none of the elements have borders or padding):

```html
<p style="margin-bottom: 4em">
  First paragraph.

<p style="float: left; height: 2em; margin: 0">
  Floating paragraph.

<p style="clear: left; margin-top: 3em">
  Last paragraph.
```

Explanation: Without the 'clear', the first and last paragraphs' margins would collapse and the last paragraph's top border edge would be flush with the top of the floating paragraph. But the 'clear' requires the top border edge to be below the float, i.e., 2em lower. This means that clearance must be introduced. Accordingly, the margins no longer collapse and the amount of clearance is set so that clearance + margin-top = 2em, i.e., clearance = 2em - margin-top = 2em - 3em = -1em.

When the property is set on floating elements, it results in a modification of the rules for positioning the float. An extra constraint (#10) is added:

* The top outer edge of the float must be below the bottom outer edge of all earlier left-floating boxes (in the case of 'clear: left'), or all earlier right-floating boxes (in the case of 'clear: right'), or both ('clear: both').

Note. This property applied to all elements in CSS1. Implementations may therefore have supported this property on all elements. In CSS2 and CSS 2.1 the 'clear' property only applies to block-level elements. Therefore authors should only use this property on block-level elements. If an implementation does support clear on inline elements, rather than setting a clearance as explained above, the implementation should force a break and effectively insert one or more empty line boxes (or shifting the new line box downward as described in section 9.5) to move the top of the cleared inline's line box to below the respective floating box(es).

## 9.6 绝对定位
在绝对定位模型中，盒子遵照它的包含块精确的偏移。它被彻底的从正常流中移除（它不会对后面的兄弟产生影响）。一个绝对定位的盒子为正常流中的子节点建立一个新的包含块并且绝对地定位子孙节点。而且，一个绝对定位的元素的内容不会环绕任何其他盒子流动。它们会遮盖其他盒子的内容（或者被它们自己遮盖），取决于重叠盒子的层叠级别。

本规范中与绝对定位元素（或者它的盒子）的相关的引用说明了元素的“position”属性有“absolute”和“fixed”两个值。

### 9.6.1 固定定位

Fixed positioning is a subcategory of absolute positioning. The only difference is that for a fixed positioned box, the containing block is established by the viewport. For continuous media, fixed boxes do not move when the document is scrolled. In this respect, they are similar to fixed background images. For paged media, boxes with fixed positions are repeated on every page. This is useful for placing, for instance, a signature at the bottom of each page. Boxes with fixed position that are larger than the page area are clipped. Parts of the fixed position box that are not visible in the initial containing block will not print.

Authors may use fixed positioning to create frame-like presentations. Consider the following frame layout:

![固定定位](http://www.w3.org/TR/CSS21/images/frame.png)

This might be achieved with the following HTML document and style rules:

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
<HTML>
  <HEAD>
    <TITLE>A frame document with CSS 2.1</TITLE>
    <STYLE type="text/css" media="screen">
      BODY { height: 8.5in } /* Required for percentage heights below */
      #header {
        position: fixed;
        width: 100%;
        height: 15%;
        top: 0;
        right: 0;
        bottom: auto;
        left: 0;
      }
      #sidebar {
        position: fixed;
        width: 10em;
        height: auto;
        top: 15%;
        right: auto;
        bottom: 100px;
        left: 0;
      }
      #main {
        position: fixed;
        width: auto;
        height: auto;
        top: 15%;
        right: 0;
        bottom: 100px;
        left: 10em;
      }
      #footer {
        position: fixed;
        width: 100%;
        height: 100px;
        top: auto;
        right: 0;
        bottom: 0;
        left: 0;
      }
    </STYLE>
  </HEAD>
  <BODY>
    <DIV id="header"> ...  </DIV>
    <DIV id="sidebar"> ...  </DIV>
    <DIV id="main"> ...  </DIV>
    <DIV id="footer"> ...  </DIV>
  </BODY>
</HTML>
```

## 9.7 “display”，“position”，“float”之间的关系
影响盒生成盒布局的这三个属性——“display”，“position”，和“float”——类似下面的描述的方式相互作用：

1. 如果“display”的值为“none”，“position”和“float”属性不会被应用。在这种情况下，这个元素不会生成盒。
2. 否则，如果“position”的值为“absolute”或“fixed”，盒为绝对定位。“float”计算出的值为“none”，而“display”根据下面的表格设置。盒的位置根据“top”，“right”，“bottom”和“left”属性和盒的包含块决定。
3. 否则，如果“float”是除“none”以外的值，盒为浮动的，且“display”根据下面的表格设置。
4. 否则，如果元素是根元素，“display”根据下面的表格设置，除了CSS2.1中没有定义一个规范值的“list-item”，它的计算值可以是“block”或者“list-item”。
5. 否则，剩下的“display”属性值使用指定值。

<table>
  <tr>
    <td>指定值</td>
    <td>计算值</td>
  </tr>
  <tr>
    <td>Inline-table</td>
    <td>Table</td>
  </tr>
  <tr>
    <td>inline,table-row-group, table-column, table-column-group, table-header-group, table-footer-group, table-row, table-cell, table-caption, inline-block</td>
    <td>block</td>
  </tr>
  <tr>
    <td>others</td>
    <td>Same as specified</td>
  </tr>
</table>



## 9.8 正常流normal flow，浮动floats和绝对定位absolute positioning的对比
为了说明正常流，相对定位，浮动和绝对定位的区别，我们基于下面的HTML提供了一组例子：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
<HTML>
  <HEAD>
    <TITLE>Comparison of positioning schemes</TITLE>
  </HEAD>
  <BODY>
    <P>Beginning of body contents.
      <SPAN id="outer"> Start of outer contents.
      <SPAN id="inner"> Inner contents.</SPAN>
      End of outer contents.</SPAN>
      End of body contents.
    </P>
  </BODY>
</HTML>
```

这个文档中，我们假定下面的规则：

```css
body { display: block; font-size:12px; line-height: 200%; 
       width: 400px; height: 400px }
p    { display: block }
span { display: inline }
```

The final positions of boxes generated by the outer and inner elements vary in each example. In each illustration, the numbers to the left of the illustration indicate the normal flow position of the double-spaced (for clarity) lines.

>Note. The diagrams in this section are illustrative and not to scale. They are meant to highlight the differences between the various positioning schemes in CSS 2.1, and are not intended to be reference renderings of the examples given.


### 9.8.1 正常流




### 9.8.2 相对定位




### 9.8.3 浮动盒



### 9.8.4 绝对定位




## 9.9 分层描述



### 9.9.1 指定堆的级别：“z-index”属性





## 9.10 文本方向：“direction”和“unicode-bidi”属性