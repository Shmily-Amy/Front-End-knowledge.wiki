# 网址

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
1> TwinHelix ： https://www.twinhelix.com/javascript/dragresize/demo/
 visualops：https://ide.visualops.io/workspace/a2a24481-6def-4bc3-a724-3e39a12e05ea
账号： outcast46@gmail.com  密码： 123456789
2>[拖拽排序插件sortable.js](https://www.cnblogs.com/xiangsj/p/6628003.html)
配置项手册
    var sortable = new Sortable(el, {
    group: "name",  // or { name: "...", pull: [true, false, clone], put: [true, false, array] }
    sort: true,  // sorting inside list
    delay: 0, // time in milliseconds to define when the sorting should start
    disabled: false, // Disables the sortable if set to true.
    store: null,  // @see Store
    animation: 150,  // ms, animation speed moving items when sorting, `0` — without animation
    handle: ".my-handle",  // Drag handle selector within list items
    filter: ".ignore-elements",  // Selectors that do not lead to dragging (String or Function)
    draggable: ".item",  // Specifies which items inside the element should be draggable
    ghostClass: "sortable-ghost",  // Class name for the drop placeholder
    chosenClass: "sortable-chosen",  // Class name for the chosen item
    dragClass: "sortable-drag",  // Class name for the dragging item
    dataIdAttr: 'data-id',

    forceFallback: false,  // ignore the HTML5 DnD behaviour and force the fallback to kick in

    fallbackClass: "sortable-fallback",  // Class name for the cloned DOM Element when using forceFallback
    fallbackOnBody: false,  // Appends the cloned DOM Element into the Document's Body
    fallbackTolerance: 0, // Specify in pixels how far the mouse should move before it's considered as a drag.        

    scroll: true, // or HTMLElement
    scrollFn: function(offsetX, offsetY, originalEvent) { ... }, // if you have custom scrollbar scrollFn may be used for autoscrolling
    scrollSensitivity: 30, // px, how near the mouse must be to an edge to start scrolling.
    scrollSpeed: 10, // px

    setData: function (/** DataTransfer */dataTransfer, /** HTMLElement*/dragEl) {
        dataTransfer.setData('Text', dragEl.textContent); // `dataTransfer` object of HTML5 DragEvent
    },

    // Element is chosen
    onChoose: function (/**Event*/evt) {
        evt.oldIndex;  // element index within parent
    },

    // Element dragging started
    onStart: function (/**Event*/evt) {
        evt.oldIndex;  // element index within parent
    },

    // Element dragging ended
    onEnd: function (/**Event*/evt) {
        evt.oldIndex;  // element's old index within parent
        evt.newIndex;  // element's new index within parent
    },

    // Element is dropped into the list from another list
    onAdd: function (/**Event*/evt) {
        var itemEl = evt.item;  // dragged HTMLElement
        evt.from;  // previous list
        // + indexes from onEnd
    },

    // Changed sorting within list
    onUpdate: function (/**Event*/evt) {
        var itemEl = evt.item;  // dragged HTMLElement
        // + indexes from onEnd
    },

    // Called by any change to the list (add / update / remove)
    onSort: function (/**Event*/evt) {
        // same properties as onUpdate
    },

    // Element is removed from the list into another list
    onRemove: function (/**Event*/evt) {
        // same properties as onUpdate
    },

    // Attempt to drag a filtered element
    onFilter: function (/**Event*/evt) {
        var itemEl = evt.item;  // HTMLElement receiving the `mousedown|tapstart` event.
    },

    // Event when you move an item in the list or between lists
    onMove: function (/**Event*/evt, /**Event*/originalEvent) {
        // Example: http://jsbin.com/tuyafe/1/edit?js,output
        evt.dragged; // dragged HTMLElement
        evt.draggedRect; // TextRectangle {left, top, right и bottom}
        evt.related; // HTMLElement on which have guided
        evt.relatedRect; // TextRectangle
        originalEvent.clientY; // mouse position
        // return false; — for cancel
    },

    // Called when creating a clone of element
    onClone: function (/**Event*/evt) {
        var origEl = evt.item;
        var cloneEl = evt.clone;
    }
});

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
