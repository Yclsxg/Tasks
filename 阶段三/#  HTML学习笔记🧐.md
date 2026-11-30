#  HTML学习笔记🧐

## 学习背景

本次学习 HTML 与CSS基础，了解 JS综合应用，制作**属于自己的静态网页**

## 学习内容的目录

- [HTML标签的特点](#A)
- [HTML基本骨架标签](#B)
- [HTML基本用法](#HTML基本用法)

## 学习内容

### 1️⃣HTML标签的特点

- html标签不区分大小写，<HTML>与<html>都能被网页识别。
- src属性值可以用双括号“ ”或者‘ ’单括号，括起来。
- html语法结构松散，去掉结束标签不影响</html></head> 但是建议写完整。

### 2️⃣HTML基本骨架标签

HTML:负责网页的结构(页面元素和内容)。

```html
<!DOCTYPE html>             <!-- 说明文本类型为html给浏览器看的 -->
<html lang="en">
<head>                      <!--定义头部给浏览器看-->
    <meta charset="UTF-8">  <!-- 字符集 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
                            <!-- 设置网页在移动设备的显示宽度及缩放比例 -->
    <title></title>         <!--标题 -->
</head>

<body>                      <!--定义主体给用户看-->

    <h1></h1>
    <img src=".pig" alt="">

</body>
</html>
```

### 3️⃣HTML基本用法

#####  一.两类标签

- 标 题标签：<h1> - <h6>
- 超链接标签：<a href= "链接网址"  target="本页面/新窗口"></a>

  - href:链接地址 - url地址
  
  - target: 打开方式 - 
    - _blank 新窗口打开
    - __self 当前窗口打开（默认）
#####  二.video标签的属性

- src:视频地址
- controls:显示播放控件

- autoplay:自动播放

- width:视频宽度

- height:视频高度

- 单位：

  px:像素
  %：百分比

#####  三.img标签的属性

- Src:图片的访问地址

- width:  图片宽度(建议:宽度和高度只设置一个即可，另一个会等比例缩放)

- height：图片高度

- 资源路径的写法

  - 绝对路径
    绝对磁盘路径:（D:\XXXXXgif )(不推荐)

    绝对网络路径:https://www.baidu.com/img/1.gif2

  - 相对路径

    当前目录(可以省略) . /  如:  ./

    上一级目录:  . . /
##### 四.段落  <p> </p>

##### 五.布局标签:<div></div>><span></span>>


## 参考资料

1. [黑马程序员]([全网首发AI+JavaWeb开发入门，Tlias教学管理系统项目实战全套视频教程，从需求分析、设计、前后端开发、测试、程序优化到项目部署一套搞定_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1yGydYEE3H/?spm_id_from=333.1387.favlist.content.click&vd_source=a779be866f31877fe3187c2a91195532))

   

