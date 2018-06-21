
### 1 猜猜我是什么颜色
     <1  
        /*.B {color: red;}
        .A {color: blue;}*/

        <!--<p class="B A">Quanzikeji.com</p>-->
        <!-- blue -->

    <2
        /*.box {color: blue;}
        span#span {color: black;}
        #span {color: red;}
        span {color: red !important;}*/ /*若没有此行，显示为蓝色*/
      
        <!--<div class="box">
            <span id="span" style="color:blue;">猜猜我是什么颜色</span>
        </div>-->
        <!-- red -->

     <3
        .box {color: blue;}
        span#span {color: black;}
        .box span{color:red;}

        <!--<div class="box">
            <span id="span">猜猜我是什么颜色</span>
        </div>
        <!-- black -->

### 2
        .contract-choose-wrap>li .choose-input-wrap{width:14px;height:14px;border:1px solid #d1e4ff;margin-right:5px;position:relative;display:inline-block;margin-top:15px;}
        .contract-choose-wrap>li .choose-input-text{display:inline-block;}
        .contract-choose-wrap>li input{width:14px;height:14px;top:0;left:0;position:absolute;opacity:0}
        .checkbox-checked{background:url(../../../imgs/checkbox-checked.png) no-repeat;}

        <!--
            <div class="choose-input-wrap">
                <input type="checkbox" checked />
            </div>
        -->

###  3  定义滚动条高宽及背景 高宽分别对应横竖滚动条的尺寸
        /*::-webkit-scrollbar {
            width: 8px;
            height: 8px;
            background-color: #F5F5F5;
        }*/

        /*定义滚动条轨道 内阴影+圆角*/
        /*::-webkit-scrollbar-track {
            border-radius: 8px;
            background-color: #F5F5F5;
        }*/

        /*定义滑块 内阴影+圆角*/
        /*::-webkit-scrollbar-thumb {
            border-radius: 8px;
            background-color: #bfc3c6;
        }*/ 
       
### 4 localStorage实现浏览器内多个标签页之间的通信
    <!--第1个窗口代码  -->
    <a href="5_story2.html" class="head_inner_wrap" data-change="change1"></a>
    
    //实现浏览器内多个标签页之间的通信（调用localstorge、cookies等本地存储方式，本代码以localstorge为例）
    //第一个窗口存储--setItem
    $(".head_inner_wrap").on("click", function () {
        var str = $(this).data("change");
        sessionStorage.setItem("str", str);//sessionStorage也可用localstorge
    });
    //第二个窗口获取--getItem
    var str = sessionStorage.getItem("str");
    if (str != null) {
        //获取后执行的代码
    }

### 5
    <1、什么是js事件冒泡？
    在一个对象上触发某类事件（比如单击onclick事件），如果此对象定义了此事件的处理程序，那么此事件就会对这个处理程序，如果没有定义此事件处理程序或者事件返回true，那么这个时间会像这个对象的父级对象传播，从里到外，直至它被处理（父级对象所有同类时间都将被激活），或者它到达了对象层次的最顶层，即document对象（有些浏览器是window）。

    <2、问题：在专案管理中点击更改状态。点击后出现下拉框可供选择专案状态。出现下拉框后因js冒泡原因导致无法选择下拉选择。在页面中加入event.stopPropagation();冒泡现象被阻止，但是后期发现在IE中出现js错误。

    问题原因：使用jQuery给一个事件加处理方法时，为了阻止一个事件向上冒泡，使用了event.stopPropagation()，但在IE下却报对象不支持此属性或方法的错误（IE下是event. cancelBubble=true）
    解决方法：在火狐Firefox、opera、IE下阻止冒泡事件是不同的代码的，火狐下使用的是c()，而IE下使用的是cancelBubble，jQuery 可以使用e.stopPropagation()就可以兼容了，如果是纯粹的JavaScript需要下面的代码来统一：
    <code>
        function change1(id,isOver,event){
            if(isOver == '1'){
                tip("已办结，不能修改!");
            }else{
                $("#show1_"+id).hide();
                $("#show2_"+id).show();
            }
            if (event.stopPropagation) {// this code is for Mozilla and Opera
                event.stopPropagation();
            }else if (window.event) {// this code is for IE
                window.event.cancelBubble = true;
            }
        }
    </code>

### 6
    //alert(1 && 2);

### 7
    function car() {
        var wheel = 3;
        this.wheel = 4;
        this.getWheel = function () {
            return wheel;
        }
    }
    var car1 = new car();
    //alert(car1.getWheel());

### 8 水仙花数
    //打印出所有三位数的“水仙花数”，所谓“水仙花数”是指一个三位数，其各位数字立方和等于该数本身。例如：153是一个“水仙花数”，因为153=13＋53＋33。
    var a=[];
    for (i = 100; i < 1000; i++) {
        var bai = parseInt(i / 100),
            shi = parseInt(i % (bai*100) / 10),
            ge = parseInt(i % (bai * 100 + shi * 10));
        if (i == bai * bai * bai + shi * shi * shi + ge * ge * ge) {
            console.log(i)
            a.push(i);           
        }
    }
    alert(a);

### 9 设计并撰写出OOP的JS代码，并体现出继承关系
    //每一位健全人都是“会说话”的，老师和学生同样如此。如：上课铃声响过后，老师会说“同学们好”，而学生们会说“老师好”。不过，不同的是，老师“去学校”是“教书育人”，而学生“去学校”是“学习知识，实现理想”。 请以本题给出的人、老师、学生之间的关系为题，设计并撰写出OOP的JS代码，并体现出继承关系
    function People() {
        this.say = function (msg) {
            alert(msg);
        }
    }
    function Teacher() {
        People.call(this);
        this.say = function (msg) {
            alert(msg);
        }
        this.goToSchool = function (act) {
            alert(act);
        }
    }
    function Student() {
        People.call(this);
        this.say = function (msg) {
            alert(msg);
        }
        this.goToSchool = function (act) {
            alert(act);
        }
    }
    function show() {
        var a = new People();
        var b = new Teacher();
        var c = new Student();
        a.say("人说话");
        b.say("同学们好");
        c.say("老师好");
        b.goToSchool("教书育人");
        c.goToSchool("学习知识，实现理想");
    };
    show();

### 10 checkbox判断
    setInterval(function () {
        $(".choose-input-wrap>input[type='checkbox']").each(function () {
            if ($(this).is(":checked")) {
                $(this).parent().addClass("checkbox-checked");
            }
            else {
                $(this).parent().removeClass("checkbox-checked");
            }
        });
    }, 500)

### 11 十六进制无符号数转换为十进制有符号数
    var num = (parseInt("0xFFFFFBF0", 16) << 0).toString(10);
    console.log(num);
    //"<<"左移运算符 可以将无符号转换为有符号
    //">>>"右移运算符 可以将有符号转换为无符号

### 12 echarts图表点击跳转  
                myChart.on('click', function (param){  
                    var name=param.name;  
                    if(name=="用户数"){  
                        window.location.href="${base}/admin/user/list.htm";  
                    }else if(name=="栏目数"){  
                        window.location.href="${base}/admin/classify/list.htm";  
                    }else if(name=="新闻数"){  
                        window.location.href="${base}/admin/news/list.htm";  
                   }else{  
                    window.location.href="${base}/admin/file/list.htm";  
                   }                      
                });  
                myChart.on('click',eConsole);

### 13JavaScript的定义 
JavaScript是一种专门为与网页交互而设计的脚本语言。有下列三部分组成 
①ECMAScript，提供核心语言功能 
②文档对象模型（DOM），提供访问与操作网页内容的方法与接口 
③浏览器对象模型（BOM），提供与浏览器交互的方法与接口
### 14在HTML中使用javascript 
<script>元素 
属性：async（异步），表示应该立即下载脚本；async = “async” 
defer（延迟），表示脚本可以延迟到文档完全被解析和显示之后再执行,defer = “defer” 
只要不存在async和defer属性，浏览器都会按照script元素在页面出现的先后顺序依次进行解析。
### 15ECMAScript基本数据类型 
Undefined、Null、Boolean、String、Number、Object
### 16https://blog.csdn.net/qq_30604453/article/details/78079643?locationNum=4&fps=1
### 17
### 18
### 19
### 20
### 21
### 22
### 23