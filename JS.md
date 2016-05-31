# What is the JS across host request?
   protocol, domain, port, everyone is different, then this is a different domain:
  ![across request](http://7xndff.com1.z0.glb.clouddn.com/image/faq/cors.png)

# JS debugger in sublime:
[JS debugger in sublime](http://www.wikihow.com/Create-a-Javascript-Console-in-Sublime-Text)

# Use strict
CMAScript5将严格模式(strict mode)引入了Javascript中，所有的主流浏览器的最新版本——包括IE10与Opera12——都支持严格模式。
去除with语句(Eliminates with)
首先，严格模式去除了with语句。当with语句出现在严格模式中时，它会被认为是非法的Javascript语句并抛出语法错误。所以，使用严格模式的第一步就是确保你没有在使用with。
// 在严格模式中将导致语法错误  
with (location) {  
    alert(href);  
} 
防止意外的全局变量(Prevents accidental globals)
第二点是，变量在赋值之前必须声明。在非严格模式下，给一个未声明的变量赋值将自动生成一个该名字的全局变量。这是Javascript中最普遍的错误之一。严格模式中，这样做将抛出一个错误。
// 严格模式中抛出一个错误  
(function() {  
    someUndeclaredVar = "foo";  
}()); 
取消this值的强制转换(Eliminates this coercion)
另一个重要的变化是，当this值为null或undefined时，不会再将其强制转换为全局对象。也就是说，this保留了它的原始值，也因此可能会导致一些依赖于强制转换的代码发生错误。例如：
window.color = "red";  
function sayColor() {  
    // 严格模式下，this不会指向window  
    alert(this.color);  
}  
 
// 以下两种情况，在严格模式下都抛出错误  
sayColor();  
sayColor.call(null); 
根本而言，this值必须赋值，否则将保留undefined值。这意味着调用构造函数时若漏掉了new关键字也会导致错误：
function Person(name) {  
    this.name = name;  
}  
 
// 严格模式下导致错误  
var me = Person("Nicholas"); 
在这段代码里，调用Person构造函数时缺少了new关键字，此时this值为undefined。由于你不能给undefined添加属性，这段代码抛出了一个错误。在非严格模式下，this会强制转换为全局对象，因此name属性能够被正确赋值为全局变量。
拒绝重复(No duplicates)
当你做了大量的编码的时候，你很容易在对象中定义了重复的属性或者给函数定义了重复的参数名。严格模式下，这两种情况都会导致错误的发生：
// 严格模式下错误 - 重复参数  
function doSomething(value1, value2, value1) {  
    //code  
}  
 
// 严格模式下错误 - 重复属性  
var object = {  
    foo: "bar",  
    foo: "baz" 
}; 
这两者都是语法错误，在代码执行之前将抛出错误。
更安全的eval()(Safer eval())
eval()没有被移除，但它在严格模式下发生了一些变化。最大的改变是：在eval()语句中声明的变量以及函数不会在包含域中创建。例如：
(function() {  
 
    eval("var x = 10;");  
 
    // 非严格模式下，x为10  
    // 严格模式下，x没有声明，抛出一个错误  
    alert(x);  
 
}()); 
任意由eval()创建的变量或函数仍呆在eval()里。然而，你可以通过从eval()中返回一个值的方式实现值的传递：
(function() {  
 
    var result = eval("var x = 10, y = 20; x + y");  
 
    // 严格模式与非严格模式下都能正常工作（得到30）  
    alert(result);  
 
}()); 

不可改变引发的错误(Errors for immutables)
ECMAScript 5 同时引入了修改属性特征的能力，例如设置一个属性为只读或者冻结整个对象的结构(freezing an entire object’s structure)。在非严格模式下，试图修改一个不可变的属性时将悄无声息地失败。你可能在使用一些原生APIs的时候已经遇到这类问题。严格模式将保证无论你在何时试图使用一种不被允许的方式修改一个对象或对象的属性时抛出错误。
var person = {};  
Object.defineProperty(person, "name" {  
    writable: false,  
    value: "Nicholas" 
});  
 
// 非严格模式下将悄无声息地失败，严格模式则抛出错误  
person.name = "John"; 
这个例子中，name属性被设置为只读。在非严格模式下，对name的赋值将悄无声息地失败;而在严格模式下，一个错误将被抛出。
注：如果你在使用ECMAScript属性能力(the ECMAScript attribute capabilities)，我强烈推荐你开启严格模式。如果你在改变对象的可变性(mutability of objects)，你将遇到一堆错误，而它们在非严格模式下将被安静地带过。
该如何使用它?
在现代浏览器中很容易启用严格模式，只需添加下面一条语句：
"use strict"; 
虽然这看起来只是一个没有赋值给变量的字符串，但它确实地指示了Javascript引擎切换为严格模式(那些不支持严格模式的浏览器只是简单地读取了这个字符串然后继续像平常一样运行)。你可以在全局或函数中使用它。话虽这么说，你永远不应该在全局中使用它。全局地使用这条指示，意味着同个文件下的所有代码都在严格模式下运行。
// 别这么做  
"use strict";  
 
function doSomething() {  
    // 这将在严格模式下运行  
}  
 
function doSomethingElse() {  
    // 这也是  
} 
这看起来似乎不是个大问题，但在我们这个不同脚本堆积在一起的世界里(our world of aggressive script concatenation)将导致大麻烦。只要有一份脚本全局地包含这条指令，其它串联的脚本也将在严格模式下运行(可能引发一些你从没预想到的错误)。
因此，最好只在函数内使用严格模式，例如：
function doSomething() {  
    "use strict";  
    // 严格模式下运行  
}  
 
function doSomethingElse() {  
    // 非严格模式下运行  
} 
如果你想讲严格模式应用于多个函数，可以使用如下模式( immediately-invoked function expression (IIFE))：
(function() {  
 
    "use strict";  
 
    function doSomething() {  
        // this runs in strict mode  
    }  
 
    function doSomethingElse() {  
        // so does this  
    }  
}()); 

Ajax

Ajax源码实现

`var getXmlHttpRequest = function () {`
    `if (window.XMLHttpRequest) {`
        `//主流浏览器提供了XMLHttpRequest对象`
        `return new XMLHttpRequest();`
    `}`
    `else if (window.ActiveXObject) {`
        `//低版本的IE浏览器没有提供XMLHttpRequest对象`
        `//所以必须使用IE浏览器的特定实现ActiveXObject`
        `return new ActiveXObject("Microsoft.XMLHTTP");`
    `}`
`};`
`var xhr = getXmlHttpRequest();`
`xhr.onreadystatechange = function () {`
    `if (xhr.readyState === 4 && xhr.status === 200) {`
        `//获取成功后执行操作`
        `//数据在xhr.responseText`
    `}`
`};`
`xhr.open("TYPE", "URL", true);`
`xhr.send("");`

　　可以看到，xhr对象是通过onreadystatechange来监听Ajax的最终完成情况，这里也迎来了这次要重点讨论的主角：readyState和status。

什么是readyState
　　readyState是XMLHttpRequest对象的一个属性，用来标识当前XMLHttpRequest对象处于什么状态。

　　readyState总共有5个状态值，分别为0~4，每个值代表了不同的含义，如下表所示：

  0  	 未初始化状态：此时，已经创建了一个XMLHttpRequest对象
  1	 准备发送状态：此时，已经调用了XMLHttpRequest对象的open方法，并且XMLHttpRequest对象已经准备好将一个请求发送到服务器端
  2	 已经发送状态：此时，已经通过send方法把一个请求发送到服务器端，但是还没有收到一个响应
  3	 正在接收状态：此时，已经接收到HTTP响应头部信息，但是消息体部分还没有完全接收到
  4	 完成响应状态：此时，已经完成了HTTP响应的接收
什么是status
　　status是XMLHttpRequest对象的一个属性，表示响应的HTTP状态码。

　　在HTTP1.1协议下，HTTP状态码总共可分为5大类，如下表所示：

  1XX  	 服务器收到请求，需要继续处理。例如101状态码，表示服务器将通知客户端使用更高版本的HTTP协议。
  2XX  	 请求成功。例如200状态码，表示请求所希望的响应头或数据体将随此响应返回。
  3XX  	 重定向。例如302状态码，表示临时重定向，请求将包含一个新的URL地址，客户端将对新的地址进行GET请求。
  4XX  	 客户端错误。例如404状态码，表示客户端请求的资源不存在。
  5XX  	 服务器错误。例如500状态码，表示服务器遇到了一个未曾预料的情况，导致了它无法完成响应，一般来说，这个问题会在程序代码出错时出现。