# 网址
### 通用
1.好设计网http://hao.shejidaren.com/
2.前端技术分享博客https://tympanus.net/codrops/

### 1---JavaScript操作SVG的一些知识
http://blog.iderzheng.com/something-about-svg-with-javascript/

### 2--- mxgraph包及例子
api：https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxGraph-js.html
中文文档：http://www.mxgraph.cn/doc/mxgraph/
英文文档：http://jgraph.github.io/mxgraph/javascript/index.html
别人的博文，参考 http://m.blog.csdn.net/article/details?id=51289580

### 3----- D3
D3.js中文版api-接口文档

### 4--  Mozilla
开放网络: https://developer.mozilla.org/zh-CN/
JS : https://developer.mozilla.org/zh-CN/docs/Web/JavaScript

### 5---拖拽和拉伸
### 1> TwinHelix ： https://www.twinhelix.com/javascript/dragresize/demo/
 visualops：https://ide.visualops.io/workspace/a2a24481-6def-4bc3-a724-3e39a12e05ea
<br>账号： outcast46@gmail.com  密码： 123456789
### 2>[拖拽排序插件sortable.js](https://www.cnblogs.com/xiangsj/p/6628003.html)
### 属性
    group：string or array
    sort：boolean 定义是否列表单元是否可以在列表容器内进行拖拽排序；
    delay：number 定义鼠标选中列表单元可以开始拖动的延迟时间；
    disabled：boolean 定义是否此sortable对象是否可用，为true时sortable对象不能拖放排序等功能，为false时为可以进行排序，相当于一个开关；
    animation：number 单位：ms，定义排序动画的时间；
    handle：selector 格式为简单css选择器的字符串，使列表单元中符合选择器的元素成为拖动的手柄，只有按住拖动手柄才能使列表单元进行拖动；
    filter：selector 格式为简单css选择器的字符串，定义哪些列表单元不能进行拖放，可设置为多个选择器，中间用“，”分隔；
    draggable：selector 格式为简单css选择器的字符串，定义哪些列表单元可以进行拖放
    ghostClass：selector 格式为简单css选择器的字符串，当拖动列表单元时会生成一个副本作为影子单元来模拟被拖动单元排序的情况，此配置项就是来给这个影子单元添加一个class，我们可以通过这种方式来给影子元素进行编辑样式；
    chosenClass：selector 格式为简单css选择器的字符串，当选中列表单元时会给该单元增加一个class；
    forceFallback：boolean 如果设置为true时，将不使用原生的html5的拖放，可以修改一些拖放中元素的样式等；
    fallbackClass：string 当forceFallback设置为true时，拖放过程中鼠标附着单元的样式；
    scroll：boolean 默认为true，当排序的容器是个可滚动的区域，拖放可以引起区域滚动
### 事件：
    onChoose：function 列表单元被选中的回调函数
    onStart：function 列表单元拖动开始的回调函数
    onEnd：function 列表单元拖放结束后的回调函数
    onAdd：function 列表单元添加到本列表容器的回调函数
    onUpdate：function 列表单元在列表容器中的排序发生变化后的回调函数
    onRemove：function 列表元素移到另一个列表容器的回调函数
    onFilter：function 试图选中一个被filter过滤的列表单元的回调函数
    onMove：function 当移动列表单元在一个列表容器中或者多个列表容器中的回调函数
    onClone：function 当创建一个列表单元副本的时候的回调函数
### 事件对象：
    事件对象在各个函数中略有不同，可通过输出对象查看对象的属性，下面简单列举几个：
    to：HTMLElement--移动到列表容器
    from：HTMLElement--来源的列表容器
    item：HTMLElement--被移动的列表单元
    clone：HTMLElement--副本的列表单元
    oldIndex：number/undefined--在列表容器中的原序号
    newIndex：number/undefined--在列表容器中的新序号

### 方法
    option(name[,value])
    获得或者设置项参数，使用方法类似于jQuery用法，没有第二个参数为获得option中第一个参数所对应的值，有第二个参数时，将重新赋给第一个参数所对应的值；
    closest
    toArray()
    序列化可排序的列表单元的data-id（可通过配置项中dataIdAttr修改）放入一个数组，并返回这个数组中
    sort()
    通过自定义列表单元的data-id的数组对列表单元进行排序
    save()
    destroy()

### 6-- JQuery api
1> http://www.365mini.com/page/jquery-on.htm
2> http://www.jquery123.com/
3> http://www.css88.com/jqapi-1.9/
4> http://www.hemin.cn/jq/
5> http://www.php100.com/manual/jquery/

### 7---SVG API
https://developer.mozilla.org/zh-CN/docs/Web/SVG

### 8.example
 视觉设计 互联网产品--风格篇
1> http://chilicongraphic.com/
2> https://wistia.com/
3> http://webdesignerwall.com/
4> http://alterego.ae/
5> http://journey.lifeofpimovie.com/#!/
6> http://www.shopsanctuaryt.com/
7> http://zedandbee.com.au/
8> http://kabanhosoi.com/#product_19
9> http://photomap.chris-wang.com/
10> http://browserawarenessday.com/#home
11> http://axt.es/#/works
12> http://seclgroup.com/
13> http://chef-s.es/
14> http://www.kommigraphics.com/
15> http://www.marcello-pisano.com/
16> http://morehazards.com/
17> http://www.webbliworld.com/
18> http://makeyourmoneymatter.org/
19> https://onedesigncompany.com/
20> https://www.amazeelabs.com/en
21> http://www.neotokio.it/
22> http://v5.2a-archive.com/
23> http://www.iamsunnywang.com/
24> http://summer.pedrogaspar.net/
25> 
26> 
27> 
28> 
29> 
30> 
 


### 9.色彩配色工具
1> http://www.colorexplorer.com/
2> https://kuler.adobe.com/
3> http://www.dasplankton.de/
4> http://mudcu.be/sphere/#
5> http://color.hailpixel.com/#
6> http://paletton.com/
