//1.手写封装一个JsonP
//JSONP原理:动态生成一个JavaScript标签，其src由接口url、请求参数、callback函数名拼接而成，利用js标签没有跨域限制的特性实现跨域请求。有几点需要注意：1.callback函数要绑定在window对象上;2.服务端返回数据有特定格式要求：callback函数名+'('+JSON.stringify(返回数据) +')';3.不支持post，因为js标签本身就是一个get请求
// (function(window,document){
// 	"use strict";
// 	var jsonp=function(url,data,callback){
// 		// <1.将传入的data数据转化为url字符串形式
//         // {id:1,name:'zhangsan'} => id=1&name=zhangsan
// 		var dataString=url.indexof('?')==-1?'?':'&';
// 		for (var key in data){
// 			dataString += key +'='+data[key]+'&';
// 		}

// 		// <2 处理url中的回调函数
//         // cbFuncName回调函数的名字 ：my_json_cb_名字的前缀 + 随机数（把小数点去掉）
// 		var cbFuncName='my_json_cb_'+Math.random().toString().replace('.','');
// 		dataString += 'callback=' + cbFuncName;

// 		// <3.创建一个script标签并插入到页面中
// 		var scriptEle=document.createElement('script');
// 		scriptEle.src = url + dataString;


// 		// <4.挂载回调函数
// 		window[cbFuncName]=function(data){
// 			callback(data);
// 			// 处理完回调函数的数据之后，删除jsonp的script标签
// 			document.body.removeChild(scriptEle);
// 		}

// 		// <5.append到页面中
// 		document.body.appendChild(scriptEle);
// 	}

// 	// 因为jsonp是一个私有函数外部不能调用，所有jsonp函数作文window对象的一个方法，供外部调用
// 	window.$jsonp = jsonp;
// })(window,document)
// //promise封装
// const jsonp = function (url, data) {
//     return new Promise((resolve, reject) => {
//         // 初始化url
//         let dataString = url.indexOf('?') === -1 ? '?' : '&'
//         let callbackName = `jsonpCB_${Date.now()}`
//         url += `${dataString}callback=${callbackName}`
//         if (data) {
//          // 有请求参数，依次添加到url
//           for (let k in data) {
//             url += `&${k}=${data[k]}`
//           }
//         }
//         let jsNode = document.createElement('script')
//         jsNode.src = url
//         // 触发callback，触发后删除js标签和绑定在window上的callback
//         window[callbackName] = result => {
//           delete window[callbackName]
//           document.body.removeChild(jsNode)
//           if (result) {
//             resolve(result)
//           } else {
//             reject('没有返回数据')
//           }
//         }
//         // js加载异常的情况
//         jsNode.addEventListener('error', () => {
//           delete window[callbackName]
//           document.body.removeChild(jsNode)
//           reject('JavaScript资源加载失败')
//         }, false)
//         // 添加js节点到document上时，开始请求
//         document.body.appendChild(jsNode)
//       })
// }
// jsonp('http://192.168.0.103:8081/jsonp', {a: 1, b: 'heiheihei'})//调用函数示例，这个函数将返回一个promise对象，获取到数据时状态为resolve
//   .then(result => { console.log(result) })
//   .catch(err => { console.error(err) })

//2.写出下面代码的打印值
// function A() {
// }
// function B(a) {
//     this.a = a;
// }
// function C(a) {
//     if (a) {
//         thia.a = a;
//     }
// }
// A.prototype.a = 1;
// B.prototype.a = 1;
// C.prototype.a = 1;
// console.log(new A());   //A{}  返回obj,浅克隆构造函数
// console.log(new B());   //B{a:undefined}   
// console.log(new C(2));	//C{}

//3.写出下面代码的打印值
// console.log(1&&2)  //2

//4.写出下面代码的打印值
// var a=![]; //false
// var b=!''; //true
// console.log(b) 


//5.写出下面代码的打印值
// function A(x){
// 	this.x=x;
// }
// A.prototype.x=1;
// function B(x){
// 	this.x=x;
// }
// B.prototype=new A();
// var a=new A(2);
// var b=new B(3);
// delete b.x; //若删除这句话 则b.x==3
// console.log(a.x) //2 优先查找自身属性，再查找原型的属性，
// console.log(b.x) //underfined B在原型继承的是A的属性

//6.写出下面代码的打印值
// console.log(false>0) //false


//7.写出下面代码的打印值
// var a = []
// for(let i = 0;i<5;i++){
//     a[i] = function(){
//         console.log(i)
//     }
// }
// for (var k of a){
//     k();
// } //0 1 2 3 4


//8.写出下面代码的打印值
// var a = []
// for(var i = 0;i<5;i++){
//     a[i] = function(){
//         console.log(i)
//     }
// }
// for (var k of a){
//     k();
// } //5 5 5 5 5

// for(var i=0;i<5;i++){
// 	// console.log(i)
// 	setTimeout(function(){
// 		console.log(i)
// 	},1000*i)
// }


//9.写出下面代码的打印值
// setTimeout(function(){
// 	console.log(1)
// },0)
// new Promise(function(resolve, reject){
// 	console.log(2)
// })
// console.log(4)  //2 4 1 



// //10.求多个数组的交集、并集、差集
// var a = [1, 2, 3],b = [2, 4, 5];

// //ES7  ES7新增了一个Array.prototype.includes的数组方法，用于返回一个数组是否包含指定元素，结合filter方法。
// //var boolean = array.includes(searchElement[, fromIndex])
// // 并集
// let union = a.concat(b.filter(v => !a.includes(v))) // [1,2,3,4,5]
// console.log(union)
// // 交集
// let intersection = a.filter(v => b.includes(v)) // [2] 
// // 差集
// let difference = a.concat(b).filter(v => a.includes(v) && !b.includes(v)) // [1,3]

// //ES6 ES6中新增的一个Array.from方法，用于将类数组对象和可遍历对象转化为数组。只要类数组有length长度，基本都可以转化为数组。结合Set结构实现数学集求解。
// //Array.from(arrayLike[, mapFn[, thisArg]])
// let aSet = new Set(a);
// let bSet = new Set(b);
// // 并集
// let union = Array.from(new Set(a.concat(b))) // [1,2,3,4,5]
// // 交集
// let intersection = Array.from(new Set(a.filter(v => bSet.has(v)))// [2]
// )
// // 差集
// let differenceNew = Array.from(new Set(a.concat(b).filter(v => aSet.has(v) && !bSet.has(v))) //[1,3]
// )

// //ES5 ES5可以利用filter和indexOf进行数学集操作，但是，由于indexOf方法中NaN永远返回-1，所以需要进行兼容处理。
// var aHasNaN = a.some(function (v) {
//     return isNaN(v)
// })
// var bHasNaN = b.some(function (v) {
//     return isNaN(v)
// })
// // 并集
// var union = a.concat(b.filter(function (v) {
//     return a.indexOf(v) === -1 && !isNaN(v)
// })).concat(!aHasNaN & bHasNaN ? [NaN] : []) // [1,2,3,4,5,NaN]
// // 交集
// var intersection = a.filter(function (v) {
//     return b.indexOf(v) > -1
// }).concat(aHasNaN & bHasNaN ? [NaN] : []) // [2]
// // 差集
// var difference = a.filter(function (v) {
//     return b.indexOf(v) === -1 && !isNaN(v)
// }).concat(aHasNaN && !bHasNaN ? [NaN] : [])//1,3,NaN


//11.过滤数组假值/删除数组中的所有假值 在JavaScript中，假值有false、null、0、''、undefined 和 NaN。
// function filterArray(arr){
// 	return arr.filter(Boolean);		//数组中有个filter()方法，它创建一个新数组, 包含通过所提供函数实现的测试的所有元素。
// }
// var _array=[7,"ate","",false,9];
// _array.filter(Boolean);
// console.log(_array.filter(Boolean))

// //上面的 arr.filter(Boolean) 等同于
// arr.filter(function(item,index,array){
//     return Boolean(item);
// })

// 12.数组及常用方法汇总
   
//12_1 返回或设置一个数组中的元素个数|设置length属性的值来截断任何数组 
// Array.length 
//12_2 对伪数组或可迭代对象(包括arguments Array,Map,Set,String…)转换成数组对象 
// Array.from()    
//语法: Array.from(arrayLike, mapFn, thisArg)
//arrayLike想要转换成数组的伪数组对象或可迭代对象。
//mapFn (可选参数) 如果指定了该参数，新数组中的每个元素会执行该回调函数。
//thisArg (可选参数) 可选参数，执行回调函数 mapFn 时 this 对象。
//thisArg (可选参数) 可选参数，执行回调函数 mapFn 时 this 对象。
//返回值 一个新的数组实例
// console.log(Array.from('foo'));//Array ["f", "o", "o"]
// console.log(Array.from([1, 2, 3], x => x + x));//Array [2, 4, 6]
//12_3 用于确定传递的值是否是一个 Array
// Array.isArray()
// Array.isArray([]) => true;
// Array.isArray({}) => false;
//12_4 Array.of()方法创建一个具有可变数量参数的新数组实例，而不考虑参数的数量或类型。
// Array.of() // Array.of() 和 Array 构造函数之间的区别在于处理整数参数：Array.of(7) 创建一个具有单个元素 7 的数组，而 Array(7) 创建一个长度为7的空数组（注意：这是指一个有7个空位的数组，而不是由7个undefined组成的数组）。
// Array.of(7);       // [7] 
// Array.of(1, 2, 3); // [1, 2, 3]
// Array(7);          // [ , , , , , , ]
// Array(1, 2, 3);    // [1, 2, 3]
//12_5 方法用于合并两个或多个数组。此方法不会更改现有数组，而是返回一个新数组。
// // concat()
// var arr1 = ['a', 'b', 'c'];
// var arr2 = ['d', 'e', 'f'];
// var arr3 = ['f'];
// var arr4 = arr1.concat(arr2,arr3);
// // arr4 is a new array [ "a", "b", "c", "d", "e", "f" ]
// //12_6 浅复制数组的一部分到同一数组中的另一个位置，并返回它，而不修改其大小。
// //copyWithin(target, start, end)
// var array1 = [1, 2, 3, 9, 6];
// console.log(array1.copyWithin(0, 3, 4));// Array [9, 2, 3, 9, 6]
// console.log(array1.copyWithin(1, 3)); //Array [9, 9, 6, 9, 6]
// console.log(array1.copyWithin(2, 3)); //Array [9, 9, 9, 6, 6]
// [].copyWithin.call({length: 5, 3: 1}, 0, 3);// {'0': 1, 3: 1, length: 5}
// var i32a = new Int32Array([1, 2, 3, 4, 5]);
// i32a.copyWithin(0, 2);// Int32Array [3, 4, 5, 4, 5]
// [].copyWithin.call(new Int32Array([1, 2, 3, 4, 5]), 0, 3, 4);// Int32Array [4, 2, 3, 4, 5]
// //12_7 entries()方法返回一个新的Array Iterator对象，该对象包含数组中每个索引的键/值对。
// //entries()
// var array1 = ['a', 'b', 'c'];
// var iterator1 = array1.entries();
// console.log(iterator1.next().value);// expected output: Array [0, "a"]
// console.log(iterator1.next().value);// expected output: Array [1, "b"]
// console.log(iterator1.next().value);// expected output: Array [2, "c"]
// //12_8 方法测试数组的所有元素是否都通过了指定函数的测试
// every(callback[, thisArg])
// //12_9 用一个固定值填充一个数组中从起始索引到终止索引内的全部元素
// fill()  //arr.fill(value, start, end) //start|可选(起始索引，默认值为0);end|可选(终止索引，默认值为 this.length)
// var array1 = [1, 2, 3, 4];
// console.log(array1.fill(0, 2, 4));// expected output: [1, 2, 0, 0]
// console.log(array1.fill(5, 1));// expected output: [1, 5, 5, 5]
// console.log(array1.fill(6));// expected output: [6, 6, 6, 6]
// //12_10 创建一个新数组, 其包含通过所提供函数实现的测试的所有元素
// //filter()
// var arr= [1,10,20,30]
// var brr = arr.filter((item)=>{
//     return item>10;
// })
// //[20,30]
// //12_11 返回数组中满足提供的测试函数的第一个元素的值。否则返回 undefined。
// //find()
// function isBigEnough(element) {
// return element >= 15;
// }
// [12, 5, 8, 130, 44].find(isBigEnough); // 130
// //12_12 返回数组中满足提供的测试函数的第一个元素的索引。否则返回-1。
// //findIndex()
// function isBigEnough(element) {
//   return element >= 15;
// }
// [12, 5, 8, 130, 44].findIndex(isBigEnough); //'3'
// //12_13 方法对数组的每个元素执行一次提供的函数
// //forEach()
// array.forEach(callback(currentValue, index, array){
//     //do something
// }, this)
// var array1 = ['a', 'b', 'c'];
// array1.forEach(function(element) {
//   console.log(element);//a b c
// });
// //12_14 用来判断一个数组是否包含一个指定的值，根据情况，如果包含则返回 true，否则返回false。
// includes()
// let a = [1, 2, 3];
// a.includes(2); // true 
// a.includes(4); // false
// //12_15 返回在数组中可以找到一个给定元素的第一个索引，如果不存在，则返回-1
// //indexOf()
// let a = [2, 9, 7, 8, 9]; 
// console.log(a.indexOf(2)); // 0 
// console.log(a.indexOf(6)); // -1
// console.log(a.indexOf(7)); // 2
// console.log(a.indexOf(8)); // 3
// console.log(a.indexOf(9)); // 1
// console.log(a.indexOf(9,2)); // 4  //2为开始查找的位置。如果该索引值大于或等于数组长度，意味着不会在数组里查找，返回-1。如果参数中提供的索引值是一个负值，则将其作为数组末尾的一个抵消，即-1表示从最后一个元素开始查找，-2表示从倒数第二个元素开始查找,以此类推。
// if (a.indexOf(3) === -1) {
//   // 数组中不包含3
// }
// //12_16 将一个数组（或一个类数组对象）的所有元素连接成一个字符串并返回这个字符串。不会改变数组！
// //join()
// let a = ['Wind', 'Rain', 'Fire'];
// a.join(); // Wind,Rain,Fire // 默认为 ","
// a.join("-"); // Wind-Rain-Fire 
// //12_17 返回一个新的Array迭代器，它包含数组中每个索引的键。
// keys() 
// var array1 = ['a', 'b', 'c'];
// var iterator = array1.keys(); 
// for (let key of iterator) {
//   console.log(key); // expected output: 0 1 2
// }
// //12_18 返回指定元素（也即有效的 JavaScript 值或变量）在数组中的最后一个的索引，如果不存在则返回 -1。从数组的后面向前查找，从fromIndex处开始。
// //lastIndexOf(searchElement[, fromIndex = arr.length - 1])
// var animals = ['Dodo', 'Tiger', 'Penguin', 'Dodo'];
// console.log(animals.lastIndexOf('Dodo'));//  3
// console.log(animals.lastIndexOf('Tiger'));//  1
// //12_19 创建一个新数组，其结果是该数组中的每个元素都调用一个提供的函数后返回的结果。
// map()
//语法
//let new_array = arr.map(function callback(currentValue, index, array) { 
    // Return element for new_array 
// }[, thisArg])
// var array1 = [1, 4, 9, 16];
// const map1 = array1.map(x => x * 2);
// console.log(map1);// expected output: Array [2, 8, 18, 32]
// //12_20 从数组中删除最后一个元素，并返回该元素的值(当数组为空时返回undefined)。此方法更改数组的长度。
// pop() 
// let a = [1, 2, 5];
// console.log(a.length); // 3
// console.log(a.pop()); // 5
// console.log(a); // [1,2]
// //12_21 将一个或多个元素添加到数组的末尾，并返回新数组的长度。
// push()
// var animals = ['pigs', 'goats', 'sheep'];
// console.log(animals.push('cows'));// 4
// console.log(animals);//  ["pigs", "goats", "sheep", "cows"]
// animals.push('chickens');
// console.log(animals);// ["pigs", "goats", "sheep", "cows", "chickens"]
// //12_22 对累加器和数组中的每个元素（从左到右）应用一个函数，将其减少为单个值。
// reduce()
// var total = [0, 3, 5, 4].reduce(function(sum, value) {
//   return sum + value; // 0+3+5+4+2
// }, 5);
// console.log(total)// total is 17
// //12_23 接受一个函数作为累加器（accumulator）和数组的每个值（从右到左）将其减少为单个值。
// // reduceRight()
// const array1 = [[0, 1], [2, 3], [4, 5]].reduceRight(
//   (previousValue, currentValue) => previousValue.concat(currentValue)
// );
// console.log(array1);//  [4, 5, 2, 3, 0, 1]
// //12_24 将数组中元素的位置颠倒(改变原始数组的位置)
// reverse()
// var array1 = ['one', 'two', 'three'];
// console.log('array1: ', array1);// array1: ['one', 'two', 'three']
// var reversed = array1.reverse(); 
// console.log('reversed: ', reversed);//  reversed: ['three', 'two', 'one']
// console.log('array1: ', array1);//  array1: ['three', 'two', 'one']
// //12_25 从数组中删除第一个元素，并返回该元素的值。此方法更改数组的长度。
// // shift()
// var array1 = [1, 2, 3];
// var firstElement = array1.shift();
// console.log(array1);//  [2, 3]
// console.log(firstElement);//  1
// //12_26 返回一个从开始到结束（不包括结束）选择的数组的一部分浅拷贝到一个新数组对象。且原始数组不会被修改。
// slice()
// var animals = ['ant', 'bison', 'camel', 'duck', 'elephant'];
// console.log(animals.slice(2));// ["camel", "duck", "elephant"]
// console.log(animals.slice(2, 4));// ["camel", "duck"]
// console.log(animals.slice(1, 5));// ["bison", "camel", "duck", "elephant"]
// //12_27 测试数组中的某些元素是否通过由提供的函数实现的测试。
// some()
// const isBiggerThan10 = (element, index, array) => {
//   return element > 10;
// }
// [2, 5, 8, 1, 4].some(isBiggerThan10);  // false
// [12, 5, 8, 1, 4].some(isBiggerThan10); // true
// //12_28 用就地（ in-place ）的算法对数组的元素进行排序，并返回排序后的数组。原数组已经被排序后的数组代替。 sort 排序不一定是稳定的。默认排序顺序是根据字符串Unicode码点。
// sort()
// var months = ['March', 'Jan', 'Feb', 'Dec'];
// months.sort();
// console.log(months);// ["Dec", "Feb", "Jan", "March"]
// var array1 = [1, 30, 4, 21];
// array1.sort();
// console.log(array1);//  [1, 21, 30, 4]
// //12_29 通过删除现有元素和/或添加新元素来更改一个数组的内容
// splice()
// array.splice(start[, deleteCount[, item1[, item2[, ...]]]])
//返回值：由被删除的元素组成的一个数组。如果只删除了一个元素，则返回只包含一个元素的数组。如果没有删除元素，则返回空数组。
// var months = ['Jan', 'March', 'April', 'June'];
// months.splice(1, 0, 'Feb');
// console.log(months);// ['Jan', 'Feb', 'March', 'April', 'June']
// months.splice(4, 1, 'May');
// console.log(months);// ['Jan', 'Feb', 'March', 'April', 'May']
// //12_30  返回一个字符串表示数组中的元素。数组中的元素将使用各自的 toLocaleString 方法转成字符串，这些字符串将使用一个特定语言环境的字符串（例如一个逗号 ","）隔开。
// toLocaleString()
// var number = 1337;
// var date = new Date('21 Dec 1997 14:12:00 UTC');
// var myArr = [number, date, "foo"];
// var str = myArr.toLocaleString(); 
// console.log(str); // 输出 "1,337,1997-12-21 22:12:00,foo"
// //12_31 返回该对象的源代码。
// toSource()
// function employee(name,job,born)
// {
// this.name=name;
// this.job=job;
// this.born=born;
// }
// var bill=new employee("Bill Gates","Engineer",1985);
// document.write(bill.toSource());//({name:"Bill Gates", job:"Engineer", born:1985})
// //12_32 返回一个字符串，表示指定的数组及其元素。
// toString()
// var array1 = [1, 2, 'a', '1a'];
// console.log(array1.toString());//"1,2,a,1a"
// //12_33 将一个或多个元素添加到数组的开头，并返回新数组的长度
// unshift()
// var array1 = [1, 2, 3];
// console.log(array1.unshift(4, 5));// expected output: 5
// console.log(array1);// expected output: Array [4, 5, 1, 2, 3] 

// //13 以下代码的运行结果
// function foo(){
// var a=b=5;
// }
// console.log(a); //ReferenceError: a is not defined
// console.log(b); //5
// //说说严格模式下的区别
// function foo(){
// "use strict;" //加上严格模式
// var a=b=5;
// }
// console.log(a); //ReferenceError: a is not defined
// console.log(b); //ReferenceError: b is not defined
// //因为以下代码
// var a = b =5;
// //等价于
// var a;
// b = 5;
// a = b;
// //在非严格模式中，未声明变量默认为全局变量，可以在全局环境中通过this访问。 严格模式取消了默认this全局变量，因此在函数foo外访问会报错。

// 14 一只母牛，第二年底生一只母牛和一只公牛，第三年底生一只母牛 ，第五年开始母牛会死。公牛也只能活四年。请问一个农场开始只有一只刚出生的母牛，N年后一共有多少只牛。请写一个函数输出结果,用递归和非递归两种方法来实现.
function cowrecursion($i)  
{  
    if ($i == 1) //如果是第一年，则1头牛。   
    {  
        return 1;  
    }  
    else if ($i == 2)  
    {  
        return 2 + cowrecursion(1); //第一母牛和儿子们+第二母牛第一年        
    }  
    else if ($i == 3)  
    {  
        return 2 + cowrecursion(2) +  cowrecursion(1); //第一母牛和儿子们+第二母牛第二年 +第三母牛第一年  
    }  
    else if ($i ==4)  
    {  
        return 2 + cowrecursion(3) +  cowrecursion(2);  //第一母牛和儿子们+第二母牛第三年 +第三母牛第二年  
    }  
    // else if ($i == 5)  
    // {          
        // return cowrecursion(4) +  cowrecursion(3);    //第一母牛死了。公牛也死了。第二母牛第四年 +第三母牛第三年          
    // }  
    else if ($i >= 5)  
    {  
        return cowrecursion($i-1) +  cowrecursion($i-2);    
    }  
}