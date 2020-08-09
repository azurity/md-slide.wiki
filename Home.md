![GitHub](https://img.shields.io/github/license/azurity/md-slide) ![GitHub repo size](https://img.shields.io/github/repo-size/azurity/md-slide)
> 这是一个基于Markdown的Slide小工具，旨在为熟悉Markdown的程序员提供更好的Slide需求解决方案
> 
> 具有包括图表和asciinema在内的多种扩展功能，同时参考目前相类似的工具，对语法进行了优化
## 特性
- 渐进式的语法扩充：只需要少量的附加语法即可上手使用
- 基于[WebSlides](https://webslides.tv/)的slide实现
- 基于[markdown-it](https://github.com/markdown-it/markdown-it)实现markdown解析，易于扩展，已经正确适配并添加的拓展如下：
    - [markdown-it-attrs](https://github.com/arve0/markdown-it-attrs)简单设置属性
    - [markdown-it-container](https://github.com/markdown-it/markdown-it-container)构造复杂dom结构
    - [markdonw-it-fontawesome](https://github.com/nunof07/markdown-it-fontawesome)简单使用font-awesome图标
    - [markdown-it-ruby](https://github.com/lostandfound/markdown-it-ruby)注音符号支持
    - [markdown-it-mark](https://github.com/markdown-it/markdown-it-mark)标记语法
    - [markdown-it-ins](https://www.npmjs.com/package/markdown-it-ins)和[markdown-it-del](https://github.com/nodexo/markdown-it-del)&lt;ins&gt;&amp;&lt;del&gt;
    - [markdown-it-sup](https://github.com/markdown-it/markdown-it-sup)和[markdown-it-sub](https://github.com/markdown-it/markdown-it-sub)上标和下标
    - [markdown-it-katex](https://github.com/waylonflinn/markdown-it-katex)TeX公式语法支持
- 基于[WebSlidesAnimation](https://github.com/iwamatsu0430/webslides-animation)和[Animate.css](https://github.com/animate-css/animate.css)的动画效果
- 支持[colors.css](http://clrs.cc/)配色方案
- 设计了DSL语法，便于渲染一些复杂的多媒体内容，目前支持如下内容：
    - [css-doodle](https://css-doodle.com/)
    - [ECharts](http://echarts.apache.org/)
    - [mermaid](http://mermaid-js.github.io/mermaid/)
    - [Timesheet.js](https://sbstjn.github.io/timesheet.js/)
    - [state-machine-cat](https://state-machine-cat.js.org/)
    - [roughViz](https://github.com/jwilber/roughViz)
    - [asciinema-player](https://github.com/asciinema/asciinema-player)
- 基于SharedWorker的演讲者模式，带有支持markdown语法的note
- 可以简单通过类名使用各种字体
- 支持文件更新及上传的server
- **离线模式，可以将某个slide打包为单个文件，除浏览器外无需任何依赖，不依赖于在线资源（离线可用）**
- 如果希望加入新的特性，欢迎issue

## 在线demo

[https://slide.tp0t.xyz:3001/](https://slide.tp0t.xyz:3001/)

## 本地部署

保证你具有`nodejs`环境

```
git clone https://github.com/azurity/md-slide.git
npm install
npm start
```

## 如何使用

- [教程](./Tutorial)
- [示例](./Example)

## TODO

- [ ] 演示时绘制

