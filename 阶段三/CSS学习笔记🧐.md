# CSS笔记🧐

## 学习背景

本次学习 HTML 与CSS基础，了解 JS综合应用，制作**属于自己的静态网页**

## 学习内容的目录

- [CSS概念及其作用](#CSS概念及其作用)
- [HTML页面中引入CSS方式](#HTML页面中引入CSS方式)
- [CSS颜色表示与颜色属性](#B)
- [css三种选择器写法](#)
- [CSS样式处理](#CSS样式处理)

### CSS概念及其作用

CSS:负责网页的表现(页面元素的外观、位置等页面样式，如:颜色、大小等)。

### HTML页面中引入CSS方式

- 行内样式:<h1 style="...">

  - 定义标签用style，**对当前指定标签生效,**复用性差
  - <span style="color:  ; font-size: 12px;"></span>

- 内部样式:<style>...</style>

  - 当前页面有效

  - ```
    span{
        color:gray
    }
    ```

- 外部样式:xxx.css   <link href="...">

  - **对所有页面有效**,复用性强 

    ​    <!-- <link rel="stylesheet（样式表）" href="CSS/news.css(文件)"> -->

### CSS颜色表示与颜色属性

###### CSS颜色表示

- 关键字:red、green .  .  .
- rgb表示法: rgb(红,绿,蓝)、rgb(255,0,0)、rgb(134,100,89)
- rgba表示法: rgba(255,0,0,**0.5**  *透明度*  )、rgba(134,100,89,1)
- 十六进制:  #<u>ff</u> <u>00</u> <u>00</u>、#cccccc、#f00 

###### 颜色属性

color : 设置文本内容的颜色

###### 取色工具 ：截图工具取色器

 

### CSS三种选择器写法

- 元素选择器:标签名{...}

- 类选择器:.class属性值{...}

- id选择器:#id属性值{...}

  **优先级:id选择器->类选择器->元素选择器 **

```html
    <style>
        /* 元素选择器 */
       span{
          color:rgb(178, 178, 178)
        } 

        /* 类选择器 */
       .clss{
            color:rgb(178, 0, 178)
       }
       #time{
          color:rgb(178, 0, 08)
       }
    </style>
```

### CSS样式处理

1.行高：line-height:x

2.首行缩进：text-indent:xem

3.&nbsp ;空格  ,  &lt ;<  ,  &gt ;>

4.加粗: <b></b> or <stro ng></strong>

5.下划线:<u></u>/<ins></ins>

6.*倾斜*：<i></i>/<em></em>>

7.~~删除线~~：<s></s>>/<del></del>>

5.居中：版面居中margin:auto,段落居中text-align:center;

6.CSS盒子模型：内容(content)、内边距(padding)、边框(border)、外边距(margin)

布局标签:网页开发中，会使用 **div** 和 **span**这两个没有语义的布局标签。

注意事项:
如果只需要设置某一个方位的边框、内边距、外边距，可以在属性名后加上-位置，如:
padding-top. padding-left、 padding-right .

## 参考资料

1. [黑马程序员](https://www.bilibili.com/video/BV1yGydYEE3H/?spm_id_from=333.1387.favlist.content.click&vd_source=a779be866f31877fe3187c2a91195532)

   
