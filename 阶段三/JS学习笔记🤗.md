# JS学习笔记🤗

## 学习背景

本次学习 HTML 与CSS基础，了解 JS综合应用，制作**属于自己的静态网页**

## 学习内容的目录

#### JS核心语法

- [HTML页面中引入JS方式](#HTML页面中引入JS方式)
- [JS基础语法](#JS基础语法)
- [DOM](#DOM)

#### JS事件监听 



## 学习内容

JavaScript:负责网页的行为(交互效果)

#### JS核心语法

#### 1️⃣HTML页面中引入JS方式

- 内部脚本:将JS代码定义在HTML页面的<script></script>中(<body>的底部)
- 外部脚本:将JS代码定义在JS文件中，通过<script src=""></script>标签引入

#### 2️⃣JS基础语法

**特点**：JS弱类型语言，变量可以存放不同类型的值

##### 1.变量&常量

###### 变量

用**let**关键字来声明**变量**。

**变量名**需要遵循如下规则:

- 只能用字母、数字、下划线(_)、美元符号($)组成，且数字不能开头
- 变量名严格区分大小写，如name 和Name 是不同的变量
- 不能使用关键字，如:let、var、if、for等

```html
<script>
   let a = 20;
   a ="hello";
   alert(a);
</script>
```

###### 常量：

用**const**关键字来声明**常量**。

一旦声明，常量的值就不能改变(不可以重新赋值)。

```html
<script>
const PI = 3.14 
PI = 3.14 //❌报错
console. log(PI);
</script>
```

###### 输出语句：

- window.alert(): 弹出警告框(使用频次较高)
- console.log(): 写入浏览器控制台(使用频次较高)
- document.write(): 向HTML的body内输出内容

##### 2.数据类型

- 基本数据类型：

  - **number** :数字(整数、小数、NaN(NotaNumber))
  - **boolean**: 布尔. true, false
  - **null**:对象为空→object。JavaScript是大小写敏感的，因此null、Null、NULL是完全不同的
  - **undefined**:当声明的变量未初始化时，该变量的默认值是undefined
  - **string**:字符串，单引号、双引号、反引号（应用字符串的拼接）皆可，推荐使用单引号

- 引用数据类型

- 运算符：typeof运算符可以获取数据类型：

- 模版字符串语法：
  - ``(反引号)

  - 内容拼接变量是，使用${}包住变量  

    ```html
    <script>
    let name = 'Tom';
    let age = 18;
    console.log//输出日志到控制台('大家好，我是新入职的'+ name + ',今年'+age+'岁了·，请多多关照');
    console.log//输出日志到控制台(`大家好，我是新入职的${name},今年${age}岁了，请多多关照`);
    </script>
    ```

##### 3.函数

介绍：函数(function)是被设计用来执行特定任务的代码块，方便程序的封装复用。

定义语法：

- 具名函数：

  ```html
  function add (a,b) {
  
  return a+b
  
  }
  ```

- 匿名函数 

  - 函数表达式：

    ```html
    let add = function(a,b){
    
    return a+b
    
    }
    ```
  
  - 箭头函数：
  
    ```html
    let add = (a,b) => {
    
    return a+b
    
    }
    ```
  

##### 4.自定义对象

- 定义格式：

  - let对象名={属性名1:属性值1，属性名2:属性值2，属性名3:属性值3，方法名:(形参列表){.....}}

  - let对象名={属性名1:属性值1，属性名2:属性值2，属性名3:属性值3，方法名:function(形参列表){.....}}

- 调用格式：

  - 对象名.属性名;
  - 对象名.方法名();

##### 5.JSON

**概念**:对象标记法(JS对象标记法书写的文本)。

由于其语法简单，层次结构鲜明，现多用于作为**数据载体**，在网络中进行数据传输。

**JSON格式特点**：文本所有key必须用双引号

**JSON对象的两个方法**：

1.JSON.parse:将json字符串转为js对象

2.JSON.stringify:将js对象转为json字符串

#### 3️⃣DOM

###### 1.什么是DOM

- 概念:Document Object Model，文档对象模型，JS提供的专门用来操作网页内容的
- 将标记语言的各个组成部分封装为对应的对象:
  - Document:整个文档对象
  - Element:元素对象
  - Attribute:属性对象
  - Text:文本对象
  - Comment:注释对象
- JavaScript 通过DOM,就能够对HTML进行操作:
  - 改变HTML 元素的内容
  - 改变HTML 元素的样式(CSS)
  - 对HTML DOM事件作出反应
  - 添加和删除 HTML元素

###### 2.如何操作DOM 

- DOM操作核心思想:将网页中所有的元素当做对象来处理。(标签的所有属性在该对象上都可以找到）

- 操作步骤:

  - 获取要操作的DOM元素对象

  - 操作DOM对象的属性或方法(查文档或AI)

- 获取DOM对象

  - document.querySelector('选择器') 

  - document.querySelectorAll('选择器')

  - 注意:得到的是一个NodeList节点集合，是一个伪数组(有长度、有索引的数组) 

  - ```HTML
    <span id="sid">DOM元素1</span>
    <span class="txt">DOM元素2</span>
    <span class="txt">DOM元素3</span>
    ```


#### JS事件监听

- 语法:事件源.adEventlistener(‘事件类型’，事件触发执行的函数);

- 事件监听三要素

  - 事件源:哪个dom元素触发了事件，要获取dom元素
  
  - 事件类型:用什么方式触发，比如:鼠标单击click

  - 事件触发执行的函数:要做什么事

- 常见事件：

  - 鼠标   （点击click，移入mouseenter,移出mouseleave）

  - 键盘 （按下触发keydown，抬起触发keyup）

  - 焦点 （聚焦focus，离焦blur)

  - 表单 （输入触发input，提交触发submit)

## 参考资料

1. [黑马程序员]([全网首发AI+JavaWeb开发入门，Tlias教学管理系统项目实战全套视频教程，从需求分析、设计、前后端开发、测试、程序优化到项目部署一套搞定_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1yGydYEE3H/?spm_id_from=333.1387.favlist.content.click&vd_source=a779be866f31877fe3187c2a91195532))

   