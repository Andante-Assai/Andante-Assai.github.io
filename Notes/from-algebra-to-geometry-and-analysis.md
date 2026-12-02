---
layout: note
title: "从抽象代数到线性代数，拓扑学与多元微积分，通往微分几何与泛函分析 From Abstract Algebra to Linear Algebra, Topology, and Multivariable Calculus: Toward Differential Geometry and Functional Analysis"
title_zh: "从抽象代数到线性代数，拓扑学与多元微积分，通往微分几何与泛函分析"
title_en: "From Abstract Algebra to Linear Algebra, Topology, and Multivariable Calculus: Toward Differential Geometry and Functional Analysis"
date: 2026-12-02 00:00:00 -0800
excerpt: "从线性组合与向量空间出发，经内积、范数、度量与拓扑，走向连续性、极限和多元微分。"
keywords:
  - abstract algebra
  - linear algebra
  - topology
  - multivariable calculus
  - differential geometry
  - functional analysis
permalink: /Notes/from-algebra-to-geometry-and-analysis/
---

我们都知道，微积分的本质是线性近似，而单元微积分是一维的，多元微积分是多维的，因此需要向量，也就是线性代数处理被近似后的“切”空间。因此，若想要学好多元微积分，需要对空间结构本身的认识足够深入。在本次教材中，我们会先剖析线性空间的根基，随后在这个根基上不断扩展，再把这个线性空间作为弯曲结构的线性近似，进入多元微积分与微分几何，乃至泛函分析。叠甲：本文不是严格教材，更注重数学直觉和概念理解，因此有诸多不严谨之处，若对理解没有帮助则会删去，其中没写到的部分包括自同态的条件以及域的定义，还有一个例子是文中把内积和张量积作为一种东西看待是因为他们的本质都是线性组合，故方便理解。

### 1 向量与向量空间

#### **1.1 向量究竟是什么？**

我们最早接触的向量一般长这样：

<div class="source-math-block">\[
\mathbf v=\begin{pmatrix}3\\2\end{pmatrix}
\]</div>

根据你所熟悉的向量的定义，她也可以被写成 $3\mathbf i+2\mathbf j$。其中 $\mathbf i$ 和 $\mathbf j$ 是基向量，这代表了一种基向量的分配，即在 $x$ 方向上走三格加上 $y$ 方向上走两个。我们给这种分配取个名字，叫做**“线性组合”**。线性组合的核心是数乘和加法，<a id="comb"></a> **数乘先决定怎么分配，最后加法让两个坐标上的分配合成一个最终向量**。

但是，不止是向量有这种**线性组合**，有很多结构都可以写成这种分配的形式，例如函数：

<div class="source-math-block">\[
f(x)=x^2,\qquad g(x)=x
\]</div>

<div class="source-math-block">\[
2f(x)+3g(x)=2x^2+3x
\]</div>

这与普通向量的线性组合具有相同的代数结构（也满足数乘和加法），所以数学家干脆抽象掉对象的具体形式，只保留共同的运算规则，把她们也当成向量。

**因此，向量可以是箭头、矩阵、函数，甚至是更加抽象的数学对象，只要她满足线性组合的分配规律。**

#### **1.2 线性组合的定义**

截至到这里，我们已经定义了什么是向量，什么是线性组合，但是这仍然不完备，因为线性组合这个东西貌似是凭空产生的，没有任何动机，下面将会介绍构建他们的底层公理。

让我们重新走遍流程，<a href="#comb"><strong>数乘先决定怎么分配，最后加法让两个坐标上的分配合成一个最终向量</strong></a>。注意，这个分配是由标量完成的，至于是否可以让向量分配向量，属于**后续的张量和多线性形式内容，见本人另一篇文章《矩阵乘法，张量，向量的共通本质》**。接下来要解决的问题是，向量的元素：加法，数乘，标量从哪里来，是如何定义的。我们将会顺着向量的拼装顺序讲：**谁提供标量，谁提供数乘，最后谁再提供合成**。

**1.2.1 域**

先抛出一个问题标量 $a$，或者上述例子中的 $3$ 和 $2$ 究竟是什么？她必须满足什么性质？

为什么我们通常使用实数？能不能使用复数？能不能使用整数？

这就需要引入域了，域的定义是对加、减、乘、除（除数不为零）运算都封闭的集合，也就是一个实数，你相乘或者相除后还是一个实数，不会变成一个复数（跑出这个实数集合）。域的定义为标量之间的运算提供了合法的依据，当然，<a id="domain-linear-combination"></a>域也可以为线性组合提供向量，但那是后面的事情了。

**1.2.1 自同态**

现在让我们来处理数乘的定义吧，假设一个数是实数，那么如果她被乘以某个数（被映射）后还是实数，那么就称作这个映射是**自同态**的，至此，数乘有了严格定义，而数乘属于什么更大的结构，会在后面说明。自同态的作用对象是域中的标量，至于组合后怎么被相加请继续阅读。

**1.2.2 阿贝尔群/交换群** 

让我们先来处理线性组合的最后一步：合成，因为这最简单。

已知一个集合，若配上一种二元运算（通常记作“$+$”或“$\cdot $”），只要满足以下五个条件，她就是一个阿贝尔群：

1. **封闭性**：集合里任意两个元素做运算，结果依然在这个集合里。
2. **结合律**：$(a + b) + c = a + (b + c)$，运算顺序不影响结果。
3. **单位元（零元）**：集合里存在一个特殊元素 $0$，任何元素和她运算都等于自身（$a + 0 = a$）。
4. **逆元（负元）**：集合里的每个元素 $a$，都能找到一个“搭档” $-a$，两者运算后得到单位元（$a + (-a) = 0$）。
5. **交换律**：$a + b = b + a$，两个元素的前后位置可以随意调换，结果完全一样。

我们最熟悉的**整数加法**就是一个典型的阿贝尔群，而作为对比，魔方的转动则属于非阿贝尔群，因为先转顶层再转右层，和先转右层再转顶层，得到的结果是完全不同的，她是**非交换**的。

加法阿贝尔群为向量的合成提供了合法的依据，不然向量之间的加法根本无从定义。

**1.2.5 自同态环**

想象你有一台电视机，屏幕上的画面就是**向量空间 V**。
目前这台电视机只有最基础的功能（阿贝尔群）：画面里的元素可以互相叠加（向量加法）。但她自己不会主动缩放或翻转，她需要一个外部的指挥官。现在，你手里拿了一个遥控器，遥控器上的每一个数字（比如 `2`、`0.5`、`-1`、`0`）就是**标量**。
你按下 `2`，画面就放大两倍；你按下 `-1`，画面就上下颠倒。

为什么叫“自同态”？电视机有一个大前提：无论你按遥控器上的哪个按钮，都不能把电视机按坏。如果画面 A 和画面 B 叠加在一起（$A + B$），你按了放大两倍的按钮，结果必须等于“A 放大两倍”加上“B 放大两倍”。所以，**所有能保持画面叠加规矩的“合法动作”，就叫做“自同态”**。显然，遥控器上每个数字对应的动作，都是一个自同态。

现在，我们把电视机能做的**所有合法动作**（放大、缩小、旋转、压扁等）全部收集起来，放进一个大工具箱里，这个工具箱就叫 **End(V)**。在数学里，只要一个集合里的东西能做**“加法”**和**“乘法”**，她就叫环（就像整数集合能做加减乘，所以叫整数环）。而工具箱里的“动作”恰好也能做加法和乘法：

**动作的加法**：把“放大 2 倍”和“放大 3 倍”加起来，意思是把两个动作产生的画面叠加，结果等于“放大 5 倍”。

**动作的乘法**：就是**连续做两个动作**。先做“放大 3 倍”，再做“放大 2 倍”，合起来就等于“放大 6 倍”。

能做加法，又能做乘法，所以这个装着所有合法动作的工具箱，在数学上就叫做**“自同态环”**。

现在，我们清楚了。本质上化简一下，就是域，自同态环，阿贝尔群三个结构构成了线性组合，其中**域提供标量，被自同态环数乘，最后再被阿贝尔群合成**

### 1.3 张成空间，线性无关，基底与维度

#### 1.3.1 张成空间

给定：
<div class="source-math-block">\[
\mathbf u=\begin{pmatrix}1\\0\end{pmatrix}, \qquad \mathbf v=\begin{pmatrix}0\\1\end{pmatrix}
\]</div>


利用刚刚建立的线性组合结构：
<div class="source-math-block">\[
 a\mathbf u+b\mathbf v = \begin{pmatrix}a\\b\end{pmatrix} 
\]</div>


当标量 $a,b$ 遍历整个实数域时，我们就能够生成整个二维平面。

我们将所有可能的线性组合收集起来，定义为张成空间：
<div class="source-math-block">\[
{ \operatorname{span}_{\mathbb F} (\mathbf v_1,\ldots,\mathbf v_n) = \left\{ \sum_{i=1}^{n}a_i\mathbf v_i \;\middle|\; a_i\in\mathbb F \right\} }
\]</div>
其中：

- $\mathbb F$：标量域。
- $\mathbf v_i$：第 $i$ 个给定向量。
- $a_i$：对应的标量系数。
- $n$：给定向量的数量。
- $\operatorname{span}$：所有可能的线性组合构成的集合。

读者不难自证，张成空间也是向量空间。假设有两个属于张成空间的向量, 对她们数乘或者加法，由于标量域的加法和乘法具有封闭性，新的系数仍然合法。所以无论怎样对张成空间中的元素进行线性组合，结果依然属于这个张成空间。如果要从几何直观理解的话，想象一下一个平面中的两个向量相加，再怎么加也无法脱离这个平面。

接下来考虑函数空间：
<div class="source-math-block">\[
P_2(\mathbb R) =\operatorname{span}_{\mathbb R}(1,x,x^2) 
\]</div>
这三个函数通过线性组合后，可以生成所有次数不超过二次的实系数多项式。这个函数空间同样在三个维度（分别是三个幂次）上封闭的，因为一次和二次无论如何相加也无法相加出三次。**几何向量和函数虽然看起来完全不同，但她们的张成机制一模一样**。在接下来的内容中，我们着重讲解几何向量，在最后深入泛函分析后才会研究函数空间。

那么，如果生成空间时，某些向量其实是多余的，我们能不能把她们删掉？且听下回分解。

#### 1.3.2 线性无关

考虑：
<div class="source-math-block">\[
 \mathbf u=\begin{pmatrix}1\\1\end{pmatrix}, \qquad \mathbf v=\begin{pmatrix}2\\2\end{pmatrix} 
\]</div>
我们希望用她们张成一个空间, 但是观察一下发现 $ \mathbf v=2\mathbf u $，这意味着他们二者张成的空间和 u或者v单独被数乘张成的空间一样。好可惜！他们损失了一次机会，本来多一个向量能张成二维平面的，结果只能张成一维空间了。因此，其中有一个向量是冗余的。

那么如何用数学语言描述这种冗余呢？我们把刚才的关系移项：$ \mathbf v=2\mathbf u $，所以
<div class="source-math-block">\[
{-2\mathbf u+\mathbf v=\mathbf0} 
\]</div>


发现一个很有意思的现象：们通过两个向量的线性组合，得到了零向量，而且系数并不全为零。于是我们可以反过来定义：**如果一组向量能够通过非零系数的线性组合得到零向量，那么这组向量就是线性相关的。**反过来，如果只有所有系数都为零才能得到零向量，那么她们就是线性无关的。

如果从几何直观理解的话，就是两个向量共线，无论如何也不能组合出一整张二维平面。

**重要辨析**：假设我们在三维空间中放入三个向量：
<div class="source-math-block">\[
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 1 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} 2 \\ 1 \\ 3 \end{pmatrix}, \quad \mathbf{v}_3 = \begin{pmatrix} 3 \\ 3 \\ 4 \end{pmatrix}
\]</div>


她们的张成空间仍然是整个二维平面（仔细看一下，你会发现有两个向量线性相关，也就是三个中有一个冗余向量）, 但是所在的背景维度是三维。因此，要注意区分背景维度和张成维度。一般的，向量有多少行，就处在多少维的背景维度里。

至此，我们已经有了两个重要概念：

- 张成（Span）：一组向量能够生成什么？
- 线性无关（Linear Independence）：这组向量有没有冗余？

自然地，我们希望找到一组向量，同时满足能够生成整个空间，并且彼此线性无关，那么就该引入基底了。

#### 1.3.3 基底与维度

只要两个向量能**张成整个空间**，并且**线性无关**，那么她们就是一组基底。而**一个有限维向量空间的维度，就是它的任意一组基底中所包含的向量数量。**例如之前的多项式函数空间 $ P_2(\mathbb R)=\operatorname{span}\{1,x,x^2\} $ 的基底为 $ \mathcal B=\{1,x,x^2\} $

所以
<div class="source-math-block">\[
{\dim P_2(\mathbb R)=3}
\]</div>
也就是这是一个被三个基底张成的**三维函数空间**，其中dim是dimensional的意思。

### 1.4 向量，矩阵，线性映射与坐标本体

#### 1.4.1 坐标本体

假设有一个二维向量空间 $V$，选择一组基底：
<div class="source-math-block">\[
\mathcal B=(\mathbf e_1,\mathbf e_2) 
\]</div>
任意向量都能唯一表示为：
<div class="source-math-block">\[
\mathbf v=a\mathbf e_1+b\mathbf e_2
\]</div>
我们可以选不同的基底，例如使用标准基底：
<div class="source-math-block">\[
\mathcal E= \left( \begin{pmatrix}1\\0\end{pmatrix}, \begin{pmatrix}0\\1\end{pmatrix} \right)
\]</div>
得到 $ \mathbf v=3\mathbf e_1+2\mathbf e_2 $那么如果使用另一组基底 $$\mathcal B$$：
<div class="source-math-block">\[
\mathbf p_1=\begin{pmatrix}1\\1\end{pmatrix},
\qquad
\mathbf p_2=\begin{pmatrix}1\\-1\end{pmatrix}
\]</div>
重新表示同一个向量就是一个新的线性组合：
<div class="source-math-block">\[
\begin{pmatrix}3\\2\end{pmatrix} = a\begin{pmatrix}1\\1\end{pmatrix} +b\begin{pmatrix}1\\-1\end{pmatrix}
\]</div>
解得：
<div class="source-math-block">\[
{ [\mathbf v]_{\mathcal B} = \begin{pmatrix}2.5\\0.5\end{pmatrix} }
\]</div>

#### 1.4.2 矩阵与内积

这和 $ \mathbf v=3\mathbf e_1+2\mathbf e_2 $ 不一样，说明**坐标只是描述向量的工具，而不是向量本身**。同一个向量，在两套坐标系统位置是不一样的。



你是否还记得前文提到过[**域也可以为线性组合提供向量**](#domain-linear-combination)？没错，她在这里派上用场了。我们把基底 $$\mathcal B$$ 中的向量当成域提供的向量，即
<div class="source-math-block">\[
\mathcal{B} = \left( \begin{pmatrix} 1 \\ 1 \end{pmatrix}, \begin{pmatrix} 1 \\ -1 \end{pmatrix} \right)
\]</div>
这个向量其实是竖着写的，但是数学家为了方便和做之后的计算，就决定横着写了（之后会说为什么方便），她的名字叫做**对偶向量**。

在 $$\mathcal B$$ 中，**每一列代表一个基底向量在旧基底下的坐标。**

所以 $$\mathcal B$$ 也就是：
<div class="source-math-block">\[
P= \begin{pmatrix} |&amp;|\\ [\mathbf b_1]_{\mathcal E}&amp;[\mathbf b_2]_{\mathcal E}\\ |&amp;| \end{pmatrix}
\]</div>


我们把这种操作称为一个**线性映射**，这个线性映射的本质是**线性组合的原料和“标量”（其实是向量，这里写标量是为了让你想起来标量由域提供，现在升级为了向量），其内部的坐标基底由域提供**。那么既然这个 $$P$$ 是线性组合的原料，我们就需要对她进行线性组合。数学界常用**矩阵**来表示，以化简前面 $$\mathcal B$$ 中坐标嵌套的繁琐情况：
<div class="source-math-block">\[
{ P= \begin{pmatrix} 1&amp;1\\ 1&amp;-1 \end{pmatrix} }
\]</div>


现在，整个映射就可以写成：
<div class="source-math-block">\[
T(\mathbf v)=A\mathbf v
\]</div>
这里，$A$ 和 $\mathbf v$ 之间很像乘法吧？但是我们先把他当成是一种线性组合的标标记，如果要展开写，那么一般写成：
<div class="source-math-block">\[
T(\mathbf{v}) = \begin{pmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{pmatrix} \begin{pmatrix} v_1 \\ v_2 \end{pmatrix}
\]</div>
没错，这就是矩阵乘法的定义，也是内积的定义。但是如果右侧不再是一个向量，而是一组向量呢？请考虑
<div class="source-math-block">\[
B= \begin{pmatrix} |&amp;|&amp;|\\ \mathbf b_1&amp;\mathbf b_2&amp;\mathbf b_3\\ |&amp;|&amp;| \end{pmatrix}
\]</div>


那么我们只需要对每一个向量分别施加线性映射：
<div class="source-math-block">\[
{ AB= \begin{pmatrix} |&amp;|&amp;|\\ A\mathbf b_1&amp;A\mathbf b_2&amp;A\mathbf b_3\\ |&amp;|&amp;| \end{pmatrix} } 
\]</div>


这就是完整的矩阵乘法，只不过是全部打包到一起罢了。内积，矩阵乘法，其实本质是一样的，其内核都是**线性组合**。

### 1.5 从代数空间到几何空间：内积，范数与度量

#### 1.5.1 内积

之前的向量空间只能回答：对象如何组合、如何变换、如何表示。但它还无法回答一个看似非常简单的问题：一个向量究竟有多长？举个例子，你知道两个数学对象可以被线性组合，但是凭什么要把他们放入直角坐标系中代表 $x$ 和 $y$ 的基底？

假设我们有两个向量：
<div class="source-math-block">\[
\mathbf u=\begin{pmatrix}1\\0\end{pmatrix}, \qquad \mathbf v=\begin{pmatrix}0\\1\end{pmatrix}
\]</div>


你可能下意识认为：

- 两个向量长度都是 1。
- 两个向量相互垂直。
- 两个向量的夹角是 $90^\circ$。

但这些结论并不是向量空间公理赋予的，而是我们默认使用了欧几里得几何结构。同样的代数坐标，完全可以对应不同的几何结构。可能坐标系是斜着的，甚至可能是弯的，这上面三个条件都不一定成立！因为我们的这两个向量只是告诉你了在两个数学对象的方向上各走一步而已。因此，**几何不是线性空间天然拥有的性质，而是可以额外赋予空间的结构**

那么内积如何产生几何呢？我们之前已经建立了标准实内积的计算方式，也就是你记得的线性组合（那个是矩阵版本，如果是两个向量的话你计算内积可以得到一个具体的数值）。

先观察它最简单的一种情况，也就是一个向量和自身进行内积（左边的三角括号是内积符号）：
<div class="source-math-block">\[
 \mathbf v=\begin{pmatrix}x\\y\end{pmatrix} 
\]</div>

<div class="source-math-block">\[
\langle\mathbf v,\mathbf v\rangle = \begin{pmatrix}x&amp;y\end{pmatrix} \begin{pmatrix}x\\y\end{pmatrix} =x^2+y^2
\]</div>



是不是非常熟悉？这恰好就是勾股定理中的长度平方。于是，我们可以反过来利用内积定义长度：
<div class="source-math-block">\[
{ \|\mathbf v\|:=\sqrt{\langle\mathbf v,\mathbf v\rangle} }
\]</div>


其中 $\|\mathbf v\|$ 表示向量的长度，双竖线称为范数符号。**为什么要开平方？**因为我们希望长度具有一个自然性质：如果把向量放大 $a$ 倍，它的长度也应该放大 $|a|$ 倍。

但双线性运算满足：
<div class="source-math-block">\[
\langle a\mathbf v,a\mathbf v\rangle =a^2\langle\mathbf v,\mathbf v\rangle
\]</div>
所以它产生的是长度的平方。内积的这个性质又被叫做**双线性（让内积与已有的线性组合结构相容）**和**正定性（平方根内不为负数, 复向量空间靠复共轭定义复内积，即 Hermitian 内积*）**。

***Hermitian 内积既是高等线性代数（酉空间）的基础内容，也是泛函分析（希尔伯特空间）的起点与核心工具，若笔者时间足够，未来将会更新这部分知识。**

因此，我们才定义 $ { \|\mathbf v\|:=\sqrt{\langle\mathbf v,\mathbf v\rangle} } $

除此之外，她还可以定义角度！既然长度已经可以由内积定义，那么：
<div class="source-math-block">\[
\|\mathbf u-\mathbf v\|^2 =\langle\mathbf u-\mathbf v,\mathbf u-\mathbf v\rangle
\]</div>


利用内积的双线性展开：
<div class="source-math-block">\[
\begin{aligned}
&amp;=\langle\mathbf u,\mathbf u\rangle -\langle\mathbf u,\mathbf v\rangle -\langle\mathbf v,\mathbf u\rangle +\langle\mathbf v,\mathbf v\rangle
\end{aligned}
\]</div>


再利用对称性得到：
<div class="source-math-block">\[
\|\mathbf u-\mathbf v\|^2
=\|\mathbf u\|^2+\|\mathbf v\|^2
-\boxed{2\langle\mathbf u,\mathbf v\rangle}
\]</div>


她和余弦定理的结构 $ \|\mathbf u-\mathbf v\|^2= \|\mathbf u\|^2+\|\mathbf v\|^2 -\boxed{2\|\mathbf u\|\|\mathbf v\|\cos\theta} $ 几乎完全一样！

因此，
<div class="source-math-block">\[
{ \langle\mathbf u,\mathbf v\rangle = \|\mathbf u\|\|\mathbf v\|\cos\theta }
\]</div>


因此可以定义

所以我们能够定义：
<div class="source-math-block">\[
 { \theta= \arccos\left( \frac{\langle\mathbf u,\mathbf v\rangle} {\|\mathbf u\|\|\mathbf v\|} \right) } 
\]</div>
好了，现在我们拥有了内积的全部几何性质了，**这些是一个内积结构统一构造出的三种几何概念**，那你可能会问，我们已经知道内积可以描述两个向量之间的几何关系，那么如果选择一组基底，能不能把这种几何关系全部编码进一个矩阵？答案是可以！

#### 1.5.2 内积空间与 Gram 矩阵

#### 从基底出发

还记得线性映射吗？只需要知道线性映射对基底的作用，就能够确定它对整个空间的作用。内积也是同样的思想，只不过它有两个输入。假设空间有一组基底：
<div class="source-math-block">\[
\mathcal B=(\mathbf b_1,\mathbf b_2)
\]</div>
任意两个向量都可以表示为 $ \mathbf u=u_1\mathbf b_1+u_2\mathbf b_2 $ 与 $ \mathbf v=v_1\mathbf b_1+v_2\mathbf b_2 $，其中 $u_1,u_2,v_1,v_2$ 都是实数坐标。

现在对它们直接进行内积（别管基底！）：
<div class="source-math-block">\[
 \langle\mathbf u,\mathbf v\rangle = \langle u_1\mathbf b_1+u_2\mathbf b_2, v_1\mathbf b_1+v_2\mathbf b_2 \rangle 
\]</div>


利用双线性展开：
<div class="source-math-block">\[
\begin{aligned} \langle\mathbf u,\mathbf v\rangle ={}&amp;u_1v_1\langle\mathbf b_1,\mathbf b_1\rangle\\ &amp;+u_1v_2\langle\mathbf b_1,\mathbf b_2\rangle\\ &amp;+u_2v_1\langle\mathbf b_2,\mathbf b_1\rangle\\ &amp;+u_2v_2\langle\mathbf b_2,\mathbf b_2\rangle \end{aligned}
\]</div>
**注意，别管基底是因为内积本身不依赖基底！选择基底后，就可以用基底表达内积，也就是对基向量之间的内积进行线性组合。**

既然只有四个基础数据，我们干脆把它们排列起来：
<div class="source-math-block">\[
{ G= \begin{pmatrix} \langle\mathbf b_1,\mathbf b_1\rangle&amp; \langle\mathbf b_1,\mathbf b_2\rangle\\ \langle\mathbf b_2,\mathbf b_1\rangle&amp; \langle\mathbf b_2,\mathbf b_2\rangle \end{pmatrix} } 
\]</div>


这就是 **Gram 矩阵**。

于是刚才那一长串线性组合就可以压缩成：
<div class="source-math-block">\[
{ \langle\mathbf u,\mathbf v\rangle = \begin{pmatrix}u_1&amp;u_2\end{pmatrix} G \begin{pmatrix}v_1\\v_2\end{pmatrix} } 
\]</div>
即
<div class="source-math-block">\[
{ \langle\mathbf u,\mathbf v\rangle = \begin{pmatrix}a&amp;b\end{pmatrix} \underbrace{ \begin{pmatrix} \langle\mathbf b_1,\mathbf b_1\rangle&amp; \langle\mathbf b_1,\mathbf b_2\rangle\\ \langle\mathbf b_2,\mathbf b_1\rangle&amp; \langle\mathbf b_2,\mathbf b_2\rangle \end{pmatrix} }_{G} \begin{pmatrix}c\\d\end{pmatrix} }
\]</div>
在这个矩阵 $$G$$ 中，关系如下：

|               |                    $\mathbf b_1$                    |                    $\mathbf b_2$                    |
| :-----------: | :-------------------------------------------------: | :-------------------------------------------------: |
| $\mathbf b_1$ |           $\|\mathbf b_1\|^2$（长度信息）           | $\langle\mathbf b_1,\mathbf b_2\rangle$（方向关系） |
| $\mathbf b_2$ | $\langle\mathbf b_2,\mathbf b_1\rangle$（方向关系） |           $\|\mathbf b_2\|^2$（长度信息）           |

 你可能会疑惑为什么内积作为一个两个向量相乘的数学对象竟然可以跃升为空间本身的性质，因为她可以打包所有两个向量相乘的情况并附上基底的更改，所以说是“编码进空间本身的性质”。如果还是不明白，请**先忘掉矩阵乘法，把 Gram 矩阵看成一张记录基底之间几何关系的表。**考虑基底
<div class="source-math-block">\[
\mathbf b_1=\begin{pmatrix}2\\0\end{pmatrix}, \qquad \mathbf b_2=\begin{pmatrix}1\\2\end{pmatrix}
\]</div>
回答：

1. $\mathbf b_1$ 和自己有多大的内积？
2. $\mathbf b_1$ 和 $\mathbf b_2$ 有多大的内积？
3. $\mathbf b_2$ 和 $\mathbf b_1$ 有多大的内积？
4. $\mathbf b_2$ 和自己有多大的内积？

得到：

|                 | $\mathbf b_1$ | $\mathbf b_2$ |
| --------------- | --------------- | --------------- |
| $\mathbf b_1$ | 4               | 2               |
| $\mathbf b_2$ | 2               | 5               |

这张表就是 Gram 矩阵：
<div class="source-math-block">\[
{ G=\begin{pmatrix}4&amp;2\\2&amp;5\end{pmatrix} } 
\]</div>


**她记录的是基底中的每两个向量之间的内积。**对角线记录自身内积，也就是长度平方；非对角线记录不同基向量之间的关系。假设我们有一个新向量 $ \mathbf v=a\mathbf b_1+b\mathbf b_2 $，我们知道它是由两个基向量拼出来的，现在想计算它的长度平方：
<div class="source-math-block">\[
\|\mathbf v\|^2=\langle\mathbf v,\mathbf v\rangle
\]</div>

<div class="source-math-block">\[
 \begin{aligned} \|\mathbf v\|^2 ={}&amp;a^2\langle\mathbf b_1,\mathbf b_1\rangle\\ &amp;+ab\langle\mathbf b_1,\mathbf b_2\rangle\\ &amp;+ab\langle\mathbf b_2,\mathbf b_1\rangle\\ &amp;+b^2\langle\mathbf b_2,\mathbf b_2\rangle \end{aligned} 
\]</div>



把刚才表格里的四个数字拿出来：
<div class="source-math-block">\[
{ \|\mathbf v\|^2=4a^2+4ab+5b^2 }
\]</div>
按照 $a,b$ 提取公因式：
<div class="source-math-block">\[
 =a(4a+2b)+b(2a+5b) 
\]</div>

<div class="source-math-block">\[
= \begin{pmatrix}a&amp;b\end{pmatrix} \begin{pmatrix} 4a+2b\\ 2a+5b \end{pmatrix}
\]</div>



但右边这个列向量，本身又是一次线性组合！
<div class="source-math-block">\[
 \begin{pmatrix} 4a+2b\\ 2a+5b \end{pmatrix} = a\begin{pmatrix}4\\2\end{pmatrix} +b\begin{pmatrix}2\\5\end{pmatrix} 
\]</div>


既然是线性组合，就可以再次写成矩阵乘法：
<div class="source-math-block">\[
 = \begin{pmatrix}4&amp;2\\2&amp;5\end{pmatrix} \begin{pmatrix}a\\b\end{pmatrix} 
\]</div>


**Gram 矩阵就这样自然地出现了！**注意，我们不需要知道这个新向量具体长什么样，也不需要重新计算两个向量之间的夹角。

只需要：她的坐标 $a,b$ 和基底的 Gram 矩阵 $G$，就能算出它的长度！

#### 1.5.2 **内积矩阵的换基**

假设旧基底为：

<div class="source-math-block">\[
\mathcal E=(\mathbf e_1,\mathbf e_2)
\]</div>

新基底为：

<div class="source-math-block">\[
\mathcal B=(\mathbf b_1,\mathbf b_2)
\]</div>

还记得我们的换基矩阵吗？

<div class="source-math-block">\[
[\mathbf v]_{\mathcal E} =P[\mathbf v]_{\mathcal B}
\]</div>

其中 $P$ 的每一列是新基向量在旧基底下的坐标。现在，我们在旧基底下计算内积：

<div class="source-math-block">\[
\langle\mathbf u,\mathbf v\rangle =[\mathbf u]_{\mathcal E}^{T} G_{\mathcal E} [\mathbf v]_{\mathcal E}
\]</div>

把两个向量的换基公式代入：

<div class="source-math-block">\[
=(P[\mathbf u]_{\mathcal B})^T G_{\mathcal E} (P[\mathbf v]_{\mathcal B})
\]</div>

展开转置：

<div class="source-math-block">\[
=[\mathbf u]_{\mathcal B}^T \underbrace{P^TG_{\mathcal E}P}_{\text{新的几何编码}} [\mathbf v]_{\mathcal B}
\]</div>

而我们又知道，在新基底下：

<div class="source-math-block">\[
\langle\mathbf u,\mathbf v\rangle =[\mathbf u]_{\mathcal B}^T G_{\mathcal B} [\mathbf v]_{\mathcal B}
\]</div>

因此：

<div class="source-math-block">\[
{G_{\mathcal B}=P^TG_{\mathcal E}P}
\]</div>

我们没有引入任何新的运算，只是将换基过程合并进了 Gram 矩阵！**我们已经建立了一种不变量思想**，坐标可以改变，矩阵可以改变，但最终的几何量保持不变：
<div class="source-math-block">\[
[\mathbf u]_{\mathcal E}^TG_{\mathcal E}[\mathbf v]_{\mathcal E} = [\mathbf u]_{\mathcal B}^TG_{\mathcal B}[\mathbf v]_{\mathcal B}
\]</div>
这种思想称为基底变换下的不变性。1.5.2若没看懂无伤大雅，本质上没有新的数学机制，只是把两个输入各自的基底变换，提前合并进 Gram 矩阵，且只研究了“换了基底之后，为什么原来的 Gram 矩阵不能直接用了？”这一个问题。

#### 1.5.3 范数与度量空间

假设我们现在只想研究一个问题：**“一个向量是否正在无限接近零向量？”**，那请问我们是否需要内积来定义长度？不是！其实没有内积，我们照样可以定义长度。为了让这个数字具有长度的意义，我们希望它满足三个自然的条件：

**1 正定性：非零对象必须具有非零长度。**
<div class="source-math-block">\[
 \|\mathbf v\|=0\iff\mathbf v=\mathbf0 
\]</div>


**2 绝对齐次性：放大对象，长度等比例增加。**
<div class="source-math-block">\[
\|a\mathbf v\|=|a|\|\mathbf v\|
\]</div>


其中 $a$ 是实数或复数标量，$|a|$ 是它的绝对值或模长。

**3 三角不等式：直接到达不会比绕路更长。**
<div class="source-math-block">\[
\|\mathbf u+\mathbf v\| \leq\|\mathbf u\|+\|\mathbf v\| 
\]</div>
我们可以定义三种不同的长度：

| 范数              | 长度定义              | 对于 $\mathbf v=(3,4)^T$ |
| ----------------- | --------------------- | -------------------------- |
| $L^1$ 范数      | $\|x\|+\|y\|$       | 7                          |
| $L^2$ 范数      | $\sqrt{x^2+y^2}$    | 5                          |
| $L^\infty$ 范数 | $\max(\|x\|,\|y\|)$ | 4                          |

范数大大扩展了你定义距离的需求，例如 $L^\infty$ 范数 定义的距离纯粹是哪个坐标大哪个就是距离。当然，每一个内积都能诱导出一个范数，但是并不是每一个范数都能由内积产生。例如，上面的 $L^1$ 和 $L^\infty$ 范数就不能，因为她们计算记录的方式也太古怪了。但是，**范数空间仍然是向量空间! 我们没有舍弃向量的加法和数乘，只是舍弃了对内积的要求。**

现在我们继续抽象化。之前我们从内积提取出了范数，只保留了长度。接下来，我们甚至可以舍弃整个向量空间的代数结构。范数描述的是单个向量的长度 $ \|\mathbf v\| $，但如果我们想研究两个对象之间的接近程度，就需要定义距离。在向量空间中，这很容易实现。我们只需要将两个向量相减，再计算差向量的长度即可。我们其实是将两个已有的映射进行复合：
<div class="source-math-block">\[
\underbrace{V\times V}_{\text{两个向量}} \xrightarrow{\;\text{减法}\;} \underbrace{V}_{\text{差向量}} \xrightarrow{\;\text{范数}\;} \underbrace{\mathbb R_{\geq0}}_{\text{距离}}
\]</div>
将这两步封装成一个新的映射：
<div class="source-math-block">\[
d(\mathbf u,\mathbf v):=\|\mathbf v-\mathbf u\|
\]</div>


**就像之前将两层线性组合封装进矩阵一样，这次我们将向量减法与范数封装进了度量。**而一般度量空间的思想是：既然我们最终只关心这个映射的输出，那么能不能直接定义它，而不再要求中间存在向量减法和范数？所以度量空间只是封装了一下，让每次求范数前减一次罢了。

### 1.6 从几何空间到拓扑空间：**实分析与点集拓扑**

#### 1.6.1 邻域，开球与开集

别忘了我们引入范数的最终目标是为了描述接近（因为内积有时候无法处理一些情况）。假设空间中存在一个点 $p$，我们希望找到所有距离它小于某个数值的点，于是定义**开球**：
<div class="source-math-block">\[
B_r(p)=\{x\in X:d(x,p)&lt;r\} 
\]</div>


其中：

- $X$：度量空间中的点集。
- $p$：中心点。
- $x$：空间中的任意点。
- $d(x,p)$：点 $x$ 与中心点 $p$ 的距离。
- $r>0$：我们指定的距离阈值，即半径。
- $B_r(p)$：满足距离条件的所有点组成的集合。

**开球的本质就是一个由距离条件筛选出来的集合。**更一般地，如果一个集合 $U$ 包含以 $p$ 为中心的某个正半径开球，我们就称 $U$ 是 $p$ 的一个邻域。

接下来定义开集。但空间中的集合不一定都是规则的圆形。它们可以具有任意复杂的形状。现在假设我们有一个集合 $U$，我们想要判断：**其中的每一个点，是否都有属于自己的活动空间**，于是定义：**如果集合中的每一个点都能找到这样一个开球，我们就把这个集合称为开集**。

#### 1.6.2 拓扑空间

假设我们已经将空间中**所有的开集**收集起来，形成一个新的集合，记作：
<div class="source-math-block">\[
 \tau=\{U\subseteq X:U\text{ 是开集}\} 
\]</div>


这里的 $\tau$ 是一个由集合组成的集合，它的元素不再是点，而是点集。现在，让我们暂时留在熟悉的欧几里得平面中，观察之前定义的开集：

**性质一：整个空间和空集都是开集。**
<div class="source-math-block">\[
 X\in\tau,\qquad \varnothing\in\tau 
\]</div>


其中 $X$ 是整个空间，$\varnothing$ 是空集，$\tau$ 是所有开集组成的集合族。

整个空间中的任意一点，其开球自然包含在整个空间中。而空集中没有任何点违反开集的条件，因此也满足定义。

**性质二：任意多个开集的并集仍然是开集。**
<div class="source-math-block">\[
U_1\cup U_2\in\tau
\]</div>
**性质三：有限多个开集的交集仍然是开集。**
<div class="source-math-block">\[
U_1\cap U_2\in\tau
\]</div>
那么，我们为什么不直接把这三个性质当成公理呢？给定一个集合 $X$，记它的幂集为：
<div class="source-math-block">\[
 \mathcal P(X)=\{U:U\subseteq X\} 
\]</div>


也就是 $X$ 的所有子集组成的集合, 然后我们从幂集中选择一部分子集，构成集合族：
<div class="source-math-block">\[
 \tau\subseteq\mathcal P(X) 
\]</div>


只要满足以下三个条件：

| 拓扑公理       | 数学表达                                              |
| -------------- | ----------------------------------------------------- |
| 包含空集与全集 | $\varnothing,X\in\tau$                              |
| 任意并集封闭   | $\displaystyle\bigcup_{\alpha\in I}U_\alpha\in\tau$ |
| 有限交集封闭   | $\displaystyle\bigcap_{i=1}^{n}U_i\in\tau$          |

（其中 $I$ 是任意指标集合，$U_\alpha,U_i$ 是属于 $\tau$ 的集合），$n$ 是有限的正整数那么我们就称 $\tau$ 是集合 $X$ 上的一个拓扑。

二者共同组成拓扑空间：
<div class="source-math-block">\[
(X,\tau)
\]</div>


此时，属于 $\tau$ 的集合，**按照定义就叫开集**（拓扑学怎么这么难写ww，真的不想写了！！！）

### 1.7 迈向实分析

#### 1.7.1 连续性

考虑两个空间 $X,Y$，以及一个映射：
<div class="source-math-block">\[
 f:X\longrightarrow Y 
\]</div>


我们已经知道如何定义空间中的邻近关系。现在希望这个映射具有一种性质：**输入发生足够小的变化时，输出也只能发生很小的变化。**但问题来了：我们刚刚建立的拓扑空间甚至没有距离，如何定义“小”？没错，就是你想到的，刚刚讲的邻域。假设有一个输入点 $p$，它经过映射后得到输出点 $f(p)$。现在我们在输出空间中，任意选择一个包含 $f(p)$ 的开集 $U$。**如果能够在输入空间中找到一个包含 $p$ 的开集 $W$，使得 $W$ 中所有点经过映射后都落在 $U$ 中，那么映射在 $p$ 处连续。如果这个条件对所有输入点都成立，就称 $f$ 为连续映射。**

#### 1.7.2 **回到度量空间：ε-δ 语言**

输出空间的开球半径记为 $\varepsilon$，输入空间的开球半径记为 $\delta$，于是有连续性的严格定义：
<div class="source-math-block">\[
{ \forall\varepsilon&gt;0,\ \exists\delta&gt;0,\ d_X(x,p)&lt;\delta \Longrightarrow d_Y(f(x),f(p))&lt;\varepsilon }
\]</div>
如果没学过符号的话，下面给你准备好了：

| 符号            | 含义                     |
| --------------- | ------------------------ |
| $X,Y$         | 输入空间、输出空间       |
| $d_X,d_Y$     | 两个空间各自的度量       |
| $p$           | 我们正在研究的输入点     |
| $x$           | 任意满足距离条件的输入点 |
| $\varepsilon$ | 输出允许的误差           |
| $\delta$      | 输入允许的误差           |
| $\forall$     | 对于任意                 |
| $\exists$     | 存在                     |

你应该能看出，ε-δ 定义并不是凭空产生的，它只是**拓扑邻近关系在度量空间中的具体表达**。

我知道你学枯燥的分析很焦躁（我也是！！！）但是马上**线性代数与数学分析终于要汇合了！！！**

#### 1.7.3 极限

前面花了大量时间构建空间、范数、度量与拓扑，终于可以把这些结构用起来了！在输出空间中，以 $L$ 为中心画一个半径为 $\varepsilon$ 的开球。无论这个开球多小，只要我们总能在输入空间中找到一个足够小的开球，使其中除中心点外的所有合法输入经过映射后都落入输出开球，那么极限就成立：
<div class="source-math-block">\[
\forall\varepsilon&gt;0,\quad\exists\delta&gt;0,\ \forall x\in X,\ 0&lt;d_X(x,p)&lt;\delta \Longrightarrow d_Y(f(x),L)&lt;\varepsilon
\]</div>
注意，$\varepsilon$ 和 $\delta$​ 都不需要等于零，所谓无限接近，实际上是指：**无论你提出多么严格的误差要求，我总能找到一种满足要求的输入范围。**

接下来介绍多元极限。假设 $ f(x,y)=x^2+y^2 $，我们想证明：
<div class="source-math-block">\[
\lim_{(x,y)\to(0,0)}f(x,y)=0
\]</div>
输入空间是二维实向量空间，输出空间是一维实数空间。输入距离为取$ d_X((x,y),(0,0))=\sqrt{x^2+y^2} $， 输出距离取$ d_Y(f(x,y),0)=x^2+y^2 $，

于任意给定的 $\varepsilon>0$，只需要选择：$ \delta=\sqrt{\varepsilon} $,

那么
<div class="source-math-block">\[
0&lt;\sqrt{x^2+y^2}&lt;\delta
\]</div>
两边平方：
<div class="source-math-block">\[
 0&lt;x^2+y^2&lt;\delta^2=\varepsilon 
\]</div>


极限得证。

一元极限只有从左边和右边接近的问题，而二维空间中存在无穷多种趋近路径，甚至可以沿曲线、螺旋线或者任意点列接近。但是，我们根本不需要逐条检查路径，因为**开球已经统一包含了所有可能的趋近方向！**

#### 1.7.4 **Fréchet** 可微性（大汇合）

从抽象代数、向量空间、内积、范数、度量一路走来，现在所有这些结构都要汇合了！！！

我们花了这么长时间建立空间结构，其实就是为了给下面这个公式打基础：
<div class="source-math-block">\[
{ f(\mathbf x+\mathbf h) =f(\mathbf x)+A\mathbf h+o(\|\mathbf h\|) }
\]</div>

| 表达式                   | 对应我们已经建立的知识   |
| ------------------------ | ------------------------ |
| $\mathbf x+\mathbf h$  | 向量阿贝尔群             |
| $A\mathbf h$           | 线性映射                 |
| $\|\mathbf h\|$        | 范数                     |
| $\mathbf h\to\mathbf0$ | 度量与邻近结构           |
| $o(\|\mathbf h\|)$     | 高阶小量，接下来学习     |
| $f$                    | 原始映射，可以是非线性的 |

这个公式就是有限维多元微分学的核心——可微性。

如果存在一个连续线性映射 $A:V\to W$，使得：
<div class="source-math-block">\[
\lim_{\mathbf h\to\mathbf0} \frac{ \|f(\mathbf x+\mathbf h)-f(\mathbf x)-A\mathbf h\|_W }{ \|\mathbf h\|_V } =0
\]</div>

那么就称映射 $f$ 在位置 $\mathbf x$ 处可微。其中，$\|\cdot\|_V$ 是输入空间的范数，$\|\cdot\|_W$ 是输出空间的范数。分子衡量近似误差，分母衡量输入位移的大小。这个定义称为 **Fréchet 可微性（Fréchet Differentiability）**。这里假设函数定义在研究点的某个开邻域上；在有限维空间中，线性映射自动连续。她甚至可以推广到无限维赋范向量空间，是泛函分析中同样重要的定义。不过没看懂也没关系，在之后，我们的核心永远是线性映射而不是恼人的分析学。

### 1.8 从空间到空间“内容”：多元函数微分学

#### 1.8.1 线性映射与 Jacobian 矩阵

本文最开始说过，我们会先剖析线性空间的根基，随后在这个根基上不断扩展，再把这个线性空间作为弯曲结构的线性近似。现在恭喜你，剖析线性空间的根基这一步已经完成了。现在请你**忘记你学过的微积分，把微积分看成研究两个空间之间的变形，而不是研究函数图像的斜率**。

考虑两个二维向量空间：
<div class="source-math-block">\[
V=\mathbb R^2,\qquad W=\mathbb R^2
\]</div>
现在定义映射
<div class="source-math-block">\[
f:V\longrightarrow W
\]</div>

<div class="source-math-block">\[
f(x,y)= \begin{pmatrix} x\\ y+x^2 \end{pmatrix}
\]</div>

输入空间中的水平直线经过映射后变成抛物线。整个网格发生了非线性变形。（你可以问一下AI这个图像的可视化）

既然整个空间的变形非常复杂，我们能只截取其中一小块进行研究，不断放大局部之后，原本弯曲的网格越来越像一个经过线性变换的网格，**微分就是要提取这个隐藏在非线性映射中的局部线性变换**。

随便定义一个点 $ \mathbf p=\begin{pmatrix}1\\0\end{pmatrix} $，从点 $\mathbf p$ 出发，施加一个**小**位移 $$\mathbf h=\begin{pmatrix}a\\b\end{pmatrix}$$（这是小量！）

因此
<div class="source-math-block">\[
\mathbf p+\mathbf h= \begin{pmatrix}1+a\\b\end{pmatrix}
\]</div>
代入我们定义的非线性映射后
<div class="source-math-block">\[
f(\mathbf p+\mathbf h)= \begin{pmatrix} 1+a\\ b+(1+a)^2 \end{pmatrix}
\]</div>


输出空间中发生的位移很明显就是
<div class="source-math-block">\[
\begin{aligned} f(\mathbf p+\mathbf h)-f(\mathbf p) &amp;= \begin{pmatrix} a\\b+2a+a^2 \end{pmatrix}\\[6pt] &amp;= \underbrace{\begin{pmatrix} a\\2a+b \end{pmatrix}}_{\text{线性部分}} + \underbrace{\begin{pmatrix} 0\\a^2 \end{pmatrix}}_{\text{非线性误差}} \end{aligned}
\]</div>
当位移足够小时，平方项相对于位移长度可以忽略。

我们只保留线性部分：
<div class="source-math-block">\[
 \begin{pmatrix}a\\2a+b\end{pmatrix} 
\]</div>


等等，这不就是一次线性组合吗？
<div class="source-math-block">\[
 =a\begin{pmatrix}1\\2\end{pmatrix} +b\begin{pmatrix}0\\1\end{pmatrix} 
\]</div>


于是按照我们之前构建矩阵的方式重写一下代数式！
<div class="source-math-block">\[
A\mathbf h= \begin{pmatrix} 1&amp;0\\ 2&amp;1 \end{pmatrix} \begin{pmatrix}a\\b\end{pmatrix} 
\]</div>


这个矩阵被**定义为该点处的 Jacobian 矩阵**。

让我们来回顾一下路线图：

**1 线性代数**

研究线性映射（其实最开始是研究整个空间本身的性质）
<div class="source-math-block">\[
 T:V\to W 
\]</div>


**2 数学分析**

不断缩小观察范围（研究局部性质）
<div class="source-math-block">\[
\mathbf h\to\mathbf0
\]</div>


**3 微分学**

从非线性映射中提取局部线性映射
<div class="source-math-block">\[
df_{\mathbf p}:V\to W
\]</div>


 **4 Jacobian 矩阵**

将提取出来的线性映射进行矩阵化
<div class="source-math-block">\[
 J_f(\mathbf p) 
\]</div>


也就是**线性代数负责研究线性世界，而微分学负责把非线性世界局部转化为线性世界**。



