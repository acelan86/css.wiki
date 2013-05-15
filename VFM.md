9 可视化格式模型
===
## 9.1 可视化格式模型介绍
本章和下章描述可视化格式模型：用户代理为视觉[媒体](http://www.w3.org/TR/CSS21/media.html)处理[文档树](http://www.w3.org/TR/CSS21/conform.html#doctree)的方式。

>>This chapter and the next describe the visual formatting model: how user agents process the [document tree](http://www.w3.org/TR/CSS21/conform.html#doctree) for visual [media](http://www.w3.org/TR/CSS21/media.html).

在可视化格式模型中，文档树中的每一个元素依据盒模型的结构生成0个或多个盒。这些盒的布局由以下内容决定：

>>In the visual formatting model, each element in the document tree generates zero or more boxes according to the box model. The layout of these boxes is governed by:

* 盒子的尺寸和类型
* 定位方案（正常流，浮动和绝对定位）
* 文档树中的元素之间的关系
* 外部信息（例如，视窗大小，图片元素的内在尺寸等）

>>* box dimensions and type.
* positioning scheme (normal flow, float, and absolute positioning).
* relationships between elements in the document tree.
* external information (e.g., viewport size, intrinsic dimensions of images, etc.).

本章和下章定义的属性应用于[页面媒体](http://www.w3.org/TR/CSS21/media.html#paged-media-group)和[延展媒体](http://www.w3.org/TR/CSS21/media.html#continuous-media-group)，然而，在页面媒体中，margin属性有不同的意义（详见[页面模型](http://www.w3.org/TR/CSS21/page.html#page-margins)）。

>>The properties defined in this chapter and the next apply to both continuous media and paged media. However, the meanings of the margin properties vary when applied to paged media (see the page model for details).

可视化格式模型没有明确说明格式模型的所有特征（例如，它没有明确letter-spacing算法）。因此，[一致性用户代理](http://www.w3.org/TR/CSS21/conform.html#conformance)对这些规范没有覆盖到的格式化问题可能会有不同的实现。

>>The visual formatting model does not specify all aspects of formatting (e.g., it does not specify a letter-spacing algorithm). Conforming user agents may behave differently for those formatting issues not covered by this specification.

### 9.1.1 视窗

[延展媒体](http://www.w3.org/TR/CSS21/media.html#continuous-media-group)的用户代理通常提供一个视窗（屏幕上一个窗口或者其他显示区域）供用户查阅文档。当视窗大小改变的时候用户代理会改变文档布局（见[默认包含块](http://www.w3.org/TR/CSS21/visudet.html#containing-block-details)）。

>>User agents for continuous media generally offer users a viewport (a window or other viewing area on the screen) through which users consult a document. User agents may change the document's layout when the viewport is resized (see the initial containing block).

当视窗比文档渲染出来的画布区域小时，用户代理应该提供一个滚动机制。每个[画布](http://www.w3.org/TR/CSS21/intro.html#canvas)至少应该有一个视窗，但用户代理可以渲染出多个画布（例如：给同一个文档提供不同的展现）。

>>When the viewport is smaller than the area of the canvas on which the document is rendered, the user agent should offer a scrolling mechanism. There is at most one viewport per canvas, but user agents may render to more than one canvas (i.e., provide different views of the same document).

### 9.1.2 包含块（containing blocks）
在CSS2.1中，许多盒子的位置和大小都是对于一个叫做“`包含块containing block`”的矩形盒子的边缘来计算的。通常，生成的盒子给它的子孙盒充当包含块的角色；我们说一个盒子为他的子孙“建立”了包含块。而“盒子的包含块”这种说法，是指“这个盒子所在处的那个包含块”， 并不是指它生成的那个。

>>In CSS 2.1, many box positions and sizes are calculated with respect to the edges of a rectangular box called a containing block. In general, generated boxes act as containing blocks for descendant boxes; we say that a box "establishes" the containing block for its descendants. The phrase "a box's containing block" means "the containing block in which the box lives," not the one it generates.

每个盒子被赋予一个相关于它的包含块的位置，但不受这个包含块限制；它可以[溢出](http://www.w3.org/TR/CSS21/visufx.html#overflow)。

>>Each box is given a position with respect to its containing block, but it is not confined by this containing block; it may overflow.

如何计算包含块尺寸的细节在[下一个章节](http://www.w3.org/TR/CSS21/visudet.html)描述。

>>The details of how a containing block's dimensions are calculated are described in the next chapter.

## 9.2 控制盒的产生
接下来的段落描述可能在CSS2.1中生成的盒子的类型。盒子类型产生的影响，从某种程度上说，是指它在可视化格式模型中的行为。下面要描述的“[display](https://github.com/acelan86/css/wiki/VFM#924-display)”属性，指定了盒子的类型。

>>The following sections describe the types of boxes that may be generated in CSS 2.1. A box's type affects, in part, its behavior in the visual formatting model. The 'display' property, described below, specifies a box's type.

### 9.2.1 块级元素（block-level elements）和块盒（block boxes）
`块级元素（block-level elements）`是指那些在源文档中以块方式来格式化展现的元素（例如，段落）。下面的这些[display](https://github.com/acelan86/css/wiki/VFM#924-display)属性的值使一个元素成为块级元素：“block”，“list-item”和“table”。

>>Block-level elements are those elements of the source document that are formatted visually as blocks (e.g., paragraphs). The following values of the 'display' property make an element block-level: 'block', 'list-item', and 'table'.

`块级盒（block-level boxes）`是指那些作用在一个[块格式化上下文](https://github.com/acelan86/css/wiki/VFM#941-block-formatting-context)中的盒。每个块级元素生成一个主要块级盒，这个块级盒包含了块级元素的子孙盒以及生成的内容，并且同时参与了所有的定位方案。除了主要块级盒外，有些块级元素还可能会生成额外的盒子：比如“list-item”元素。这些额外的盒子的位置与主要块级盒相关。

>>Block-level boxes are boxes that participate in a block formatting context. Each block-level element generates a principal block-level box that contains descendant boxes and generated content and is also the box involved in any positioning scheme. Some block-level elements may generate additional boxes in addition to the principal box: 'list-item' elements. These additional boxes are placed with respect to the principal box.

除了table盒之外，其他的盒将在下面的章节进行描述，而抛开元素来说，一个块级盒也是一个块容器(盒)（block container box）。一个块容器(盒)只能包含块级盒或者建立一个只能包含行内盒的`行内格式化上下文`<sup>1</sup>。不是所有的块容器(盒)都是块级盒：non-replaced inline boxes和non-relaced table cell是块容器(盒)但不是块级盒<sup>2</sup>。同时是块容器的块级盒称为`块盒`。

>>Except for table boxes, which are described in a later chapter, and replaced elements, a block-level box is also a block container box. A block container box either contains only block-level boxes or establishes an inline formatting context and thus contains only inline-level boxes. Not all block container boxes are block-level boxes: non-replaced inline blocks and non-replaced table cells are block containers but not block-level boxes. Block-level boxes that are also block containers are called block boxes.

> 译注1：这里定义了块容器只能包含块级盒，或者建立行内格式化上下文，两者不能同时存在，也就是下面讲到的为什么需要匿名盒的概念，用来保证不会同时存在包含块级盒和行内盒。

> 译注2：non-replaced inline boxe和non-replaced table cell是啥东西? 这里有一些描述[what-is-replaced-inline-element](http://stackoverflow.com/questions/12468176/what-is-a-non-replaced-inline-element)。

“块级盒block-level box”, “块容器(盒)block container box ”，“块盒block box”这三个术语有时候被明确的简写成”块block”<sup>1</sup>。

>>The three terms "block-level box," "block container box," and "block box" are sometimes abbreviated as "block" where unambiguous.

> 译注1：如果没有元素的概念，假设所有元素都是盒，那么块级盒也是块容器，那么这个块级盒就也称为块盒，三者的包含关系像这样[块容器，[块级盒（块盒）]]

#### 9.2.1.1 匿名块盒（anonymous block boxes）

文档中这样的代码：

>>In a document like this:

```html
<div>
    some text
    <p>more test
</div>
```
（并且假设div和p都有属性“display：block”），div看起来有行内内容跟块内容。为了把定义格式化变得简单，我们假设这里存在一个匿名块盒包围“some text”。

>>(and assuming the DIV and the P both have 'display: block'), the DIV appears to have both inline content and block content. To make it easier to define the formatting, we assume that there is an anonymous block box around "Some text".

![匿名盒](http://www.w3.org/TR/CSS21/images/anon-block.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/anon-block-desc.html)
图中展示了三个盒子，其中有一个时上文说到的匿名盒子

换句话说：如果一个块容器（盒）（就像上面div生成的那个）内部有一个块级盒（就像上面的P），那么我们强制它的内部必须只能有块级盒。

>>In other words: if a block container box (such as that generated for the DIV above) has a block-level box inside it (such as the P above), then we force it to have only block-level boxes inside it.

当一个行内盒包含一个流内的块级盒时，该行内盒（还有与它在同一个line box的它的行内祖先<sup>1</sup>）将在这个块级盒（还有任何连续的或者只被重复的空白和/或流外元素分开的块级兄弟结点））的周围被折断，被分割成两个盒子（即使分割后的两个盒子有一边是空的），每一边都是一个块级盒<sup>1</sup>。在折断位置前后的所有line box都被匿名块盒围住，而行内盒中的那个块级盒变成这些匿名块盒的兄弟节点。当这样一个行内盒被相对定位方式影响时，最终任何的变化都会影响包含在这个行内盒中的块级盒。

>译注1：这里需要读读下面的什么叫line box，什么叫在同一个line box。

>>When an inline box contains an in-flow block-level box, the inline box (and its inline ancestors within the same line box) are broken around the block-level box (and any block-level siblings that are consecutive or separated only by collapsible whitespace and/or out-of-flow elements), splitting the inline box into two boxes (even if either side is empty), one on each side of the block-level box(es). The line boxes before the break and after the break are enclosed in anonymous block boxes, and the block-level box becomes a sibling of those anonymous boxes. When such an inline box is affected by relative positioning, any resulting translation also affects the block-level box contained in the inline box.

下面展示的例子应用了这个模型：

>>This model would apply in the following example if the following rules:

```css
p{ display: inline }
span{ display:block }
```
使用上面css的文档如下：

>>were used with this HTML document:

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
P元素包含一个匿名文本片段（C1），后面跟着一个块级元素，后面再跟着另外一个匿名文本片段（C2）。最终的盒子将会是一个体现在BODY中的块盒，它包含了一个包裹C1的匿名块盒，SPAN块盒和另外一个包裹C2的匿名块盒。

>>The P element contains a chunk (C1) of anonymous text followed by a block-level element followed by another chunk (C2) of anonymous text. The resulting boxes would be a block box representing the BODY, containing an anonymous block box around C1, the SPAN block box, and another anonymous block box around C2.

匿名块盒的属性继承自包裹它的非匿名盒（例如，本小节"匿名块盒"标题下面的那个例子, DIV的那个）。不可被继承的属性使用它们的默认值。举个例子，匿名盒的`font`属性继承自DIV，但是`margin`是0.

>>The properties of anonymous boxes are inherited from the enclosing non-anonymous box (e.g., in the example just below the subsection heading "Anonymous block boxes", the one for DIV). Non-inherited properties have their initial value. For example, the font of the anonymous box is inherited from the DIV, but the margins will be 0.

在引起匿名块盒生成的元素上设置的属性也作用于这些匿名块盒和它的内容。例如，在上面的例子中，如果给P元素设置border，border将围在C1（结尾的线是开的）和C2（起始的线是开的）周围。<sup>1</sup>

>>Properties set on elements that cause anonymous block boxes to be generated still apply to the boxes and content of that element. For example, if a border had been set on the P element in the above example, the border would be drawn around C1 (open at the end of the line) and C2 (open at the start of the line).

> 译注1：见example2.html的运行结果

有些用户代理用其他方法来实现行内包含块上的边框，例如, 通过包装嵌套在“匿名line box”中的盒子从而绘出这些盒子的内嵌边界。因为CSS1和CSS2没有定义这个行为，只适用于CSS1和只适用于CSS2的用户代理实现这种替代模型也声称符合CSS2.1的这部分说明。这并不适用于在这个规范发布后对用户代理的开发。

>译注：这都是什么跟什么啊～～

>>Some user agents have implemented borders on inlines containing blocks in other ways, e.g., by wrapping such nested blocks inside "anonymous line boxes" and thus drawing inline borders around such boxes. As CSS1 and CSS2 did not define this behavior, CSS1-only and CSS2-only user agents may implement this alternative model and still claim conformance to this part of CSS 2.1. This does not apply to UAs developed after this specification was released.

当解决百分比值时匿名块盒将被忽略而使用下面的描述作为参考：最接近的非匿名祖先盒将被用来替代这个匿名块盒。例如，如果上面那个例子中，DIV的匿名块盒的儿子节点需要知道它的包含块的高度以用于解决百分比高度问题，那么它将使用DIV形成的那个包含块的高度，而不是匿名块盒的高度。

>译注：这是什么跟什么啊～

>>Anonymous block boxes are ignored when resolving percentage values that would refer to it: the closest non-anonymous ancestor box is used instead. For example, if the child of the anonymous block box inside the DIV above needs to know the height of its containing block to resolve a percentage height, then it will use the height of the containing block formed by the DIV, not of the anonymous block box.

### 9.2.2 行内级元素（inline-level elements）和行内盒（inline boxes）
`行内级元素`是指源文档中不为内容生成新块的那些元素；内容被分配在多行（例如，一个段落中的强调部分，行内图片等等）。下面的“display”值将元素变成行内级：“inline”，“inline-table”，和“inline-block”。行内级元素生成行内级盒，这些盒处于一个行内格式化上下文中。

>>Inline-level elements are those elements of the source document that do not form new blocks of content; the content is distributed in lines (e.g., emphasized pieces of text within a paragraph, inline images, etc.). The following values of the 'display' property make an element inline-level: 'inline', 'inline-table', and 'inline-block'. Inline-level elements generate inline-level boxes, which are boxes that participate in an inline formatting context.

`行内盒`是指它是行内级的并且它的内容处于它的包含行内格式化上下文中。一个“display”值为“inline”的‘non-replaced’元素生成一个行内盒。不是行内盒的行内级盒（例如replaced inline-level elements，inline-block element和inline-table elements）被称为原子行内级盒因为它们以一个简单的不透明盒方式参与它们的行内格式化上下文。

>译注：这都是什么跟什么啊～

>>An inline box is one that is both inline-level and whose contents participate in its containing inline formatting context. A non-replaced element with a 'display' value of 'inline' generates an inline box. Inline-level boxes that are not inline boxes (such as replaced inline-level elements, inline-block elements, and inline-table elements) are called atomic inline-level boxes because they participate in their inline formatting context as a single opaque box.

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
*“display”*
>value: `inline`|`block`|`list-item`|`inline-block`|`table`|`inline-table`|`table-row-group`|`table-header-group`|`table-footer-group`|`table-row`|`table-column-group`|`table-column`|`table-cell`|`table-caption`|`none`|`inherit`

>initial: `inline`

>applies to: all elements

>inherited: no

>percentages: N/A

>media: `all`

>computed value: see text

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
[D](http://www.w3.org/TR/CSS21/images/longdesc/inline-layout-desc.html)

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

> 注意：在脚本环境中，相对定位盒子的动态移动能产生动画效果 （见“visibility”属性）。相对定位可以用来产生上标和下标的效果, 行高并不会根据位置自动调整。更多信息可以查看行高的计算。

相对定位的例子在本章正常流，浮动和绝对定位的比较中提供。

## 9.5 浮动
浮动是指一个盒在当前行中被换到左边或者右边。浮动最有意思的特点是内容将沿着它的边缘流动（或者可以通过“clear”属性阻止它们这么做）。内容从一个左浮盒的右边往下或者从一个右浮盒的左边往下流动。下面是对浮动定位方式盒内容流动的介绍；“float”属性的描述给出了精确的控制浮动行为的规则。

一个浮动盒被变换到左边或者右边知道它的外边缘接触到包含盒的边缘或者他的外边缘接触到另外一个浮动元素。如果在一个line box中，浮动盒的外顶部和当前line box的顶部对齐。

如果没有足够的水平空间容纳浮动元素，它会往下直到有合适的空间或者不再有浮动元素存在。

因为浮动元素不在流中，非定位块盒会在浮动盒的前后垂直创建流，就像浮动元素不存在一样。但是，当前和随后的line box创建的紧邻浮动元素的流必须被缩短以使得有控件容纳浮动元素的margin box。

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

思考下面的HTML源代码和样式表：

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
[D](http://www.w3.org/TR/CSS21/images/longdesc/floateg-desc.html)

如果文档是下面这样，格式化将会很精确的一致：

>译注：这里应该指的是如果text内容只有一行的话，两个写法的布局精确的一致，当文本内容不是一行的话，请见example4.html和example5.html的展示。

```html
<BODY>
  <P>Some sample text 
  <IMG src=img.png alt="This image will illustrate floats">
           that has no other...
</BODY>
```
因为浮动元素左边的内容沿着浮动元素显示并且从它的右边重新向下流动。

就像8.3.1节描述的那样，浮动盒子的margin不会和相邻的盒子的margin折叠。也就是说，在前面的这个例子中，浮动的img盒子跟p盒子之间的margin不会折叠。

浮动元素的内容被堆积就像浮动元素生成了新的堆叠上下文（`stacking contexts`），除了那些定位和确实创建了堆叠上下文参与了浮动元素的福元素的堆叠上下文的元素。正常流中浮动元素能够覆盖其他盒（例如，当一个拥有负margin的正常流的盒子与一个浮动元素紧邻时）。当这种情况发生时，浮动元素被渲染在非定位的流内块的前面，但在流内的行内元素后面。

这里有另外一个图例, 展现了正常流中一个浮动元素覆盖元素border的时候的情况。

![浮动](http://www.w3.org/TR/CSS21/images/float2p.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/float2p-desc.html)

一个浮动的图片遮盖了和它重叠的块盒的边框。

下面的例子表明“clear”属性的用法，用来防止内容紧随一个浮动元素流动。

假定一个像这样的规则：

```css
p{clear: left}
```
格式化结果看起来像这样：

![清除浮动](http://www.w3.org/TR/CSS21/images/floatclear.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/floatclear-desc.html)

两个段落都被设置了“clear：left”属性，这导致了第二个段落被“往下推”到浮动元素的下方——“空隙”被添加到它的上margin处以达到这个效果（见“clear”属性）。

### 9.5.1 定位浮动元素：“float”属性
*“float”*
>Value:  	`left` | `right` | `none` | `inherit`

>Initial:  	`none`

>Applies to:  	all, but see 9.7

>Inherited:  	no

>Percentages:  	N/A

>Media:  	`visual`

>Computed value:  	as specified

本属性描述了一个盒子左浮，右浮或者什么都不做。它可以被设置到任何元素中，但只在元素生成的盒子不是绝对定位的情况下生效。这个属性的值的意义如下：

*left*
元素生成一个浮动到左边的块盒。内容从盒子的顶部，在盒子的右侧流动。

*right*

和“left”类似，除了盒子是浮动到右边，内容从盒子的顶部起，在盒子的左侧流动。

*none*

盒子不浮动。

用户代理对根元素上的“float”属性以“none”对待。

>译注：即根元素上的float属性无效。

这里有一些控制浮动元素行为的精确规则：

一个左浮盒子的左外边缘不会靠着它的包含块的左边缘的左边。右浮元素也保持相似的规则。

如果当前的盒子是左浮的，且源文档中存在较早的生成的左浮的盒子的元素，那么对于每一个这样的早期盒子，当前盒子的左外边必须在这个早先的盒子的右外边缘的右边，或者它的顶部必须低于早先的盒子的底部。右浮盒子也保持相似的规则。

一个左浮盒子的右外边缘不能靠着任何与它相邻的右浮元素的左外边缘。右浮元素也保持相似的规则。

一个浮动盒子的外顶部不能比它的包含盒更高。当浮动在两个折叠的margin间发生的时候，浮动就像它拥有另外一个流中的空匿名块父节点一样定位。这样一个父节点的位置在margin collapsing这个章节定义。

一个浮动盒的外顶部不能高于任何块或者由源文档中更早的元素生成的浮动盒的外顶部。

一个元素的浮动盒的外顶部不能高于任何由源文档中更早的元素生成的line-box包含一个盒子的顶部。

左边有另外一个左浮盒子的左浮盒子的右外边缘不能在它的包含块的右边缘的右边。（不严格的说：一个左浮元素不能超出右边缘，除非它已经尽可能的的放在左边。）右浮元素也保持相似的规则。

浮动盒必须尽可能的往高处放。

左浮盒子必须尽可能的放在左边，右浮盒子必须尽可能的放在右边。一个更高的位置优先分配给距离左/右更远的元素。

但在CSS2.1中，如果，在一个块格式化上下文中，存在一个流内的负垂直方向margin的元素，以至于浮动元素的位置在它原本将在的那个位置的上面，就是所有这些负margin的元素设置成0的时候的位置，浮动元素的位置是未定义的。

在这些规则中其他元素的说明只适用于在相同块格式化上下文中浮动的元素。

这个HTML片段的结果是b浮动到右边。

```html
<P>a<SPAN style="float: right">b</SPAN></P>
```
如果p元素足够宽，a和b将并排，看起来就像这样：
![浮动](http://www.w3.org/TR/CSS21/images/float-right.png)

### 9.5.2 紧邻浮动元素的控制流：“clear”属性

*“clear”*
>Value:  	`none` | `left` | `right` | `both` | `inherit`

>Initial:  	`none`

>Applies to:  	block-level elements

>Inherited:  	no

>Percentages:  	N/A

>Media:  	visual

>Computed value:  	as specified

这个属性指明了一个元素的盒子的边不和更早的浮动盒子相邻。“`clear`”属性不考虑在元素自身内部或者在其它块格式化上下文中的浮动元素。

当将下面的值应用于非浮动块级盒的时候它们的含义如下：

`left`
要求盒子的上边框边缘在任何源文档中比这个盒子早的元素引起的左浮盒的外底部边缘的下面。

`right`
要求盒子的上边框边缘在任何源文档中比这个盒子早的元素引起的右浮盒的外底部边缘的下面。

`both`
要求盒子的上边框边缘在任何原文档中比这个盒子早的元素引起的左浮或者右浮盒子的外底部边缘下面。

`none`
对盒子与浮动元素相关的位置没有做约束。

除“none”外的值潜在的引入了间隙。间隙阻止margin折叠并且承担了一个元素的上margin上面的空间的角色。它被用来垂直推动元素超过浮动元素。

一个“clear”元素被设置的间隙最先可以通过首先测量元素上边框边缘的假定位置，即元素的“clear”属性被设置为“none”时的上外边框边缘来计算。

如果这个元素的上边框边缘的这个假定位置没有超过相关的浮动元素，那么间隙被引入，而且margin折叠依据8.3.1的规则实行。

然后间隙的大小被设置成下面描述中最大的那个：

这个总和必须至少将被清除的最低的那个浮动元素的外底部边缘作为盒子的边框边缘。

这个总和必须把块上边框边缘放在它的假定位置中。

作为一种选择，间隙精确的被设置到总合必须放置块的边框边缘至少和被清除的最低的哪个浮动元素的外底部边缘。

>注意：两种行为都允许它们和存在的web内容通用的未定的评估值。未来的CSS规范将要求是其中的一种或者另外一种。

>注意：间隙可以是负值或者0。
Note: The clearance can be negative or zero.

*例子1*。假设（为了简单），我们只有三个盒子，按这个顺序：块B1拥有底部margin M1（B1没有子节点并且没有padding或者border），浮动块F拥有一个高度H，块B2拥有一个顶部margin M2（没有padding或者border，没有子节点）。B2有“clear”的值为“both”。我们也假设B2不是空的。

不考虑在B2上的“clear”属性，我们有下面图形所示的情况。B1的margin和B2的margin折叠。假设B1的底边框边缘的位置是y = 0，那么F的顶部在y = M1处，B2的上边框边缘在y = max(M1, M2)处，而F的底部在y=M1 + H处。

![clear属性](http://www.w3.org/TR/CSS21/images/clearance.png)

我们再假设B2的位置不在F的下面。例如，我们存在一个情形描述我们必须添加间隙。意思是：
```js
max(M1, M2) < M1 + H
```
我们需要计算间隙C两次，C1跟C2，并且保持两个中较大的那个：C = max(C1, C2)。

第一次是把B2的顶部放到F的底部。例如，在y = M1 + H的地方。就是说，因为它们之间的间隙，margin不再折叠：
```js
F的底部 = B2的上边框边缘 ⇔
M1 + H = M1 + C1 + M2 ⇔
C1     = M1 + H - M1 - M2 = H - M2
```

第二次计算是保持B2的顶部在它所在的地方，例如，在y = max(M1, M2)处。意思是：
```js
max(M1, M2)	= M1 + C2 + M2	⇔
C2	        = max(M1, M2) - M1 - M2
```
我们假设max(M1, M2) < M1 + H, 说明

```js
C2 = max(M1, M2) - M1 - M2 < M1 + H - M1 - M2 = H - M2	⇒
C2 < H - M2
```
而，因为C1 = H - M2, 那么
```js
C2 < C1
```
因此
```js
C = max(C1, C2) = C1
```
*例子2*。这是一个负间隙的例子，间隙是-1em。（假设元素都没有border或者padding）：

```html
<p style="margin-bottom: 4em">
  First paragraph.

<p style="float: left; height: 2em; margin: 0">
  Floating paragraph.

<p style="clear: left; margin-top: 3em">
  Last paragraph.
```

>解释：不使用“clear”，第一个和最后一个段落的margin将折叠而且最后一个段落的上边框边缘将被浮动段落冲刷。但“clear”要求上边框边缘在浮动元素的下面，例如，低2em。这意味着间隙必须引入。
于是，margin不在折叠并且间隙的总和被设置以保证间隙+margin-top = 2em，就是，间隙 = 2em - margin-top = 2em - 3em = -1em。

当这个属性被设置到浮动元素时，它导致浮动定位规则的一个变更。一个额外的约束（#10）被添加进来：

* 浮动的外顶部边缘必须在所有比它早的左浮盒子的外底部边缘的下方（“clear：left”的情况），或者所有比它早的右浮盒的下方（“clear：right”的情况），或者两中情况（“clear：both”）。

>注意：这个属性在CSS1中可以应用到所有元素。 Implementations may therefore have supported this property on all elements。在CSS2和CSS2.1中，“clear”属性只能应用在块级元素中。因此作者应该只在块级元素中应用这个属性。如果一个实现支持在行内元素中使用clear，而不按照上面描述的设置一个间隙，这个实现应该强制一个断行并且有效地插入一个或者更多个空的line box（或者像在9.5节中描述的那样向下变动新的line box）用于移动设置了清除的行内的line box的顶部到相关的浮动元素下面。

## 9.6 绝对定位
在绝对定位模型中，盒子遵照它的包含块精确的偏移。它被彻底的从正常流中移除（它不会对后面的兄弟产生影响）。一个绝对定位的盒子为正常流中的子节点建立一个新的包含块并且绝对地定位子孙节点。而且，一个绝对定位的元素的内容不会环绕任何其他盒子流动。它们会遮盖其他盒子的内容（或者被它们自己遮盖），取决于重叠盒子的层叠级别。

本规范中与绝对定位元素（或者它的盒子）的相关的引用说明了元素的“position”属性有“absolute”和“fixed”两个值。

### 9.6.1 固定定位
固定定位是绝对定位的一个子类。唯一的不同在于，对于一个固定定位的盒子，包含块被视窗建立。对于延展媒体（continuous media），当文档滚动的时候固定盒不会移动。从这方面看，它们跟固定背景图片类似。对于页媒体（page media），固定定位的盒将在每一页都重复。这对放置，实例，每个页面底部的签名是有益的。大于页面区域的固定定位的盒子会被裁剪。初始化包含盒中固定定位不可见的部分不会被打印。

作者可以用固定定位创建一个框架-类似演示。考虑下面的框架布局：

![固定定位](http://www.w3.org/TR/CSS21/images/frame.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/frame-desc.html)

这个可以通过下面的html和css规则实现：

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

外部和内部的元素生成的盒子的最终位置在每个例子里是不同的。在每个插图中，插图左边的数字标明了双倍空间（为了准确标识）行的正常流的位置。

>译注：这里的双倍空间行是由上面的line-height：200%产生的。

>注意：本节的图是用作说明的并且不能缩放。它们用于指出CSS2.1中不同的定位方案之间的不同，而不是所给例子的参考渲染结果。

### 9.8.1 正常流
考虑下面关于outer和inner的不会改变盒子正常流的css声明：

```css
#outer { color: red }
#inner { color: blue }
```
p元素包含所有行内内容：匿名的行内文本和两个span元素。因此，所有的内容将在一个行内格式化上下文中布局，在一个由p元素创建的包含盒中，像下面这样：

![正常流](http://www.w3.org/TR/CSS21/images/flow-generic.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-generic-desc.html)

### 9.8.2 相对定位

看相对定位的效果，我们指定：

```css
#outer { position: relative; top: -12px; color: red }
#inner { position: relative; top: 12px; color: blue }
```
文本正常流动在outer元素的顶端，outer的文本流入它的正常流位置并且按尺寸在行1的结尾处切割，包含文本的（分成3行）line box被作为一个单元移动了“-12px”（向上）。

inner的内容，作为outer的一个儿子，将立即在句子“of outer contents”的后面正常流动（在行1.5）。然而，内部内容自身相对于外部内容偏移了“12px”（向下），回到它们的行2的原始位置。

注意outer后面的内容不受outer的相对定位的影响。

![相对定位](http://www.w3.org/TR/CSS21/images/flow-relative.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-relative-desc.html)

注意如果outer的偏移量是“-24px”，outer的文本和body的文本将重叠。

### 9.8.3 浮动盒

现在考虑通过下面的规则，浮动inner元素的文本到右边的影响：

```css
#outer { color: red }
#inner { float: right; width: 130px; color: blue }
```

文本正常的流动在inner盒的顶部，inner盒被拉出流并且浮动到右margin（它的“width”属性被明确的定义）。浮动元素右边的line boxes被缩短，文档中剩下的文本流入到它们里面。

![浮动盒](http://www.w3.org/TR/CSS21/images/flow-float.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-float-desc.html)

为了显示“clear”属性的效果，我们给例子添加一个兄弟元素：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">
<HTML>
  <HEAD>
    <TITLE>Comparison of positioning schemes II</TITLE>
  </HEAD>
  <BODY>
    <P>Beginning of body contents.
      <SPAN id=outer> Start of outer contents.
      <SPAN id=inner> Inner contents.</SPAN>
      <SPAN id=sibling> Sibling contents.</SPAN>
      End of outer contents.</SPAN>
      End of body contents.
    </P>
  </BODY>
</HTML>
```

应用下面的规：
```css
#inner { float: right; width: 130px; color: blue }
#sibling { color: red }
```
导致inner盒浮动到右边并且文档中剩下的文本流入空出的空间中：

![浮动盒](http://www.w3.org/TR/CSS21/images/flow-clear.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-clear-desc.html)

但是，如果兄弟元素的“clear”属性被设置成“right”（就是，生成的兄弟盒不接受它右边的浮动盒的一个位置），兄弟内容开始流动到浮动元素的下面：

```css
#inner { float: right; width: 130px; color: blue }
#sibling { clear: right; color: red }
```

![浮动盒](http://www.w3.org/TR/CSS21/images/flow-clear2.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-clear2-desc.html)

### 9.8.4 绝对定位

最后，我们考虑绝对定位的影响。考虑下面对outer盒inner的CSS声明：

```css
#outer { 
    position: absolute; 
    top: 200px; left: 200px; 
    width: 200px; 
    color: red;
}
#inner { color: blue }
```

这些导致了outer盒的顶部被定位到和它的包含块相关的地方。这个包含块通过最近的已定位的祖先节点建立（或者，如果不存在，在我们的例子中，将使用初始化的包含块）。outer盒的上边在包含块下方“200px”处而左边距离包含块左边“200px”。outer的子节点正常流动相对它们的父节点正常流动。

![绝对定位](http://www.w3.org/TR/CSS21/images/flow-absolute.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-absolute-desc.html)

下面的例子展示了一个相对定位盒中的绝对定位盒。尽管父亲outer节点没有确切的偏移，设置它的“position”属性为“relative”是为了让它的盒子可以作为定位的子孙节点的包含盒服务。因为outer盒子是一个被分割成多行的行内盒，所以第一个行内盒的顶部盒左边缘（在下面的图例中用细虚线描绘出来的那个地方）作为“top”和“left”的偏移的参考位置。

```css
#outer { 
  position: relative; 
  color: red 
}
#inner { 
  position: absolute; 
  top: 200px; left: -100px; 
  height: 130px; width: 130px; 
  color: blue;
}
```
结果如下：

![绝对定位](http://www.w3.org/TR/CSS21/images/flow-abs-rel.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-abs-rel-desc.html)

如果我们不定位outer盒子：

```css
#outer { color: red }
#inner {
  position: absolute; 
  top: 200px; left: -100px; 
  height: 130px; width: 130px; 
  color: blue;
}
```

inner的包含块变成默认包含块（在我们的例子中）。下面的图例展示了这种情况下inner盒子将被建立在什么地方。

![float-static](http://www.w3.org/TR/CSS21/images/flow-static.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/flow-static-desc.html)

Relative and absolute positioning may be used to implement change bars, as shown in the following example. The following fragment:
相对和绝对定位可能被用于实现change bars, 像下面的例子所示：

```html
<P style="position: relative; margin-right: 10px; left: 10px;">
I used two red hyphens to serve as a change bar. They
will "float" to the left of the line containing THIS
<SPAN style="position: absolute; top: auto; left: -1em; color: red;">--</SPAN>
word.</P>
```

结果如下：

![changebar](http://www.w3.org/TR/CSS21/images/changebar.png)
[D](http://www.w3.org/TR/CSS21/images/longdesc/changebar-desc.html)

首先，段落（它的包含块的边展现在图例中）正常流动。然后它以包含块的左边缘偏移“10px”（也就是，在偏移的预期内，一个“10px”的右margin被保留）。作为change bars的两个连字符“——”被从流中取出并且被定位在当前行（由于“top：auto”），距离它的包含块左边缘“-1em”（通过p建立在它的最终位置处）。结果就是change bar看起来像“浮动”到了当前行的左边。


## 9.9 分层描述



### 9.9.1 指定堆的级别：“z-index”属性





## 9.10 文本方向：“direction”和“unicode-bidi”属性