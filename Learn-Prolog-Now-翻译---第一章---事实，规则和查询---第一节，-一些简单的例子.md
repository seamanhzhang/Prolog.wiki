**该系列文章是网上的Prolog学习资料：www.learnprolognow.org的中文翻译。希望能够通过翻译此学习资料，达到两个目的：**

**1. 系统学习prolog的知识；**

**2. 提升英文文章理解和翻译能力。**

## 内容提要：

   给出一些Prolog编程的简单例子；

   Prolog的基本结构：事实，规则和查询；


## 环境说明

> 本系列文章使用的Prolog运行环境是：SWI-Prolog，官网地址是[这里](http://www.swi-prolog.org)。

> Prolog中只有三种基础结构：**事实（facts）**，**规则（rules）**和**查询（queries）**。事实和规则的集合称为知识库（knowledge base）（或者称为数据库，为了和传统意义上的数据库进行区分，统一使用知识库），Prolog的编程几乎就是在编写知识库。换种说法，Prolog编程基本上等于编写由有趣的事实和规则组合而成的知识库。

> 那么如何使用Prolog程序呢？通过查询，即通过问一些问题，这些问题的信息和答案是存储在知识库中的。

> 可能听上去很奇怪，这和传统意义上的编程似乎没有什么关系，毕竟编程应该是告诉计算机做什么的吧？但是我们将会看到，Prolog的编程方式是非常有意义的，至少在特定的领域；比如计算机语言学和人工智能领域。让我们进入具体编写一些简单知识库的实践，在学习Prolog的过程中，实践是最好也是唯一的方法。

##Knowledge Base 1

> Knowledge Base 1 （KB1）只是一些简单事实的集合。事实是指无条件为真的一些事物、状态或者关系。比如：我们可以定义Mia，Jody和Yolanda是女士，Jody在弹吉他，然后有一个聚会，在Prolog中,可以通过下面5个事实进行定义：（注意每个事实的定义都是使用英文字符的句号作为结束标识符）

    woman(mia).
    woman(jody). 
    woman(yolanda).
    playsAirGuitar(jody).
    party.

> 上面的事实集合就是KB1，是我们第一个关于Prolog编程的例子。注意，上面提及的名字mia，jody，yolanda，她们的women属性（可以先这么理解）和弹吉他，及其聚会，都是小写字母开头，我们稍后会详细解释其中的原因。

> 如何使用KB1呢？通过查询。即，通过查询一些KB1包括的信息来使用KB1。下面是一些例子，比如我们通过下面的查询可以问Prolog，Mia是不是一位女士：

    ?- woman(mia).

> Prolog会回答：true

> 因为在KB1中明确地定义了women(mia)的事实，所以Prolog的答案是true。注意，在实际使用Prolog查询的时候，我们不需要显式输入?-，这个Prolog（可能不同的Prolog解释器会略有不同）是待输入符号。在查询语句的最后，一定要输入英文句号作为结束符，如果没有输入，那么Prolog不会执行查询操作，而是一直等待。

> 类似地，我们可以通过下面的查询语句问Prolog，jody是否弹吉他：

    ?- playsAirGuitar(jody).

> Prolog同样会问答：true，因为这也是KB1中的一个事实。但是，如果我们尝试问Mia是否弹吉他：

    ?- playsAirGuitar(mia). 

> Prolog会回答：false，因为这不是KB1中的事实，而且KB1很简单，其他事实也不能推导出这个结论，所以Prolog认为playsAirGuitar(mia)在KB1中不能成立。

> 下面是两个重要的例子。首先，如果我们这样查询：

    ?- playsAirGuitar(vincent).

>  Prolog又会回答false。为什么？因为这个查询中提及的vincent这个人，在KB1中没有与之相关的任何信息，所以Prolog认为KB1中不能推导出关于他的任何其他信息。

> 类似的，如果我们这样查询：

    ?- tatooed(jody).

> Prolog同样会回答false。为什么？因为这个查询中提及的tatooed这个属性，在KB1中没有与之相关的任何信息，所以Prolog认为不能推导出这个属性相关的任何其他信息。

> 无需多说，我们可以查询关注的属性，比如：

    ?- party.

> Prolog会回答true。如果我们查询：

    ?- rockConcert.

> Prolog会回答false，和我们的期望是一致的。