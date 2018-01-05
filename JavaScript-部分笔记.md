参考：[es6tutorial](https://github.com/ruanyf/es6tutorial)

# 类
es6增加的特性。

定义和使用类：

    class Person {
        //“#”定义私有属性（非官方）
        #y;
        //实例属性
        insAttr = 4;
        //静态属性
        static staAttr = 4;

        //构造方法
        constructor(x, y) {
            //使用this定义属性
            this.x = x;
            #y = y;
        }
        
        //定义方法
        defineFunc() { }
        //定义私有方法
        _privateFunc() { }
        //静态方法
        staticFunc() { }

        //获取并设置私有属性的值
        get y() { return #y }
        set y (value) { #y = +value }
    }
    var person = new Person();

# 导入Model
    
    //导入类，在编译时加载类
    import { ClsName } from 'fileName.js'

    //fileName.js, 导出类
    class ClsName { ... }
    export { ClsName }

### 标示符
包括变量 属性 函数 函数参数的名字。
- 第一个字符必须是字母或下划线或美元符号。
- 其余字符是字母 下划线 美元符号和数字。

变量
`var diff = a + b;`

this 关键字与 Java 中的有所不同。JavaScript 是动态性的，所以 this 的指向在运行时才确定。

## 变量

定义变量：

`var msg = 10; // 声明 var，只在作用于内生效`
`msg = 10      // 不声明 var，全局变量`

    
## 数据类型

包括基本数据类型 Undefined（没有定义变量的值）, Null（没有赋值的对象）, Boolean, Number, String；
复杂数据类型 Object（由无序名值对组成）。

### typeof 操作符

通过返回字符串来检查数据类型：
undefined（未定义）, boolean, string, number, object（对象或null）, function（是函数）

### Null 类型

同 undefined 不同，之后再定义变量的对象可以先定义为 null。

### Boolean 类型

任何类型都可以转换成 Boolean 类型，通过 Boolean() 函数。

| 数据类型|  true    |false    |
|---------|----------|---------|
| Boolean |  true    |false    |
|  String |非空字符串|空字符串 |
|  Number |非零数值  |0和NaN   |
|  Object |  对象    |null     |
|Undefined|  n/a(不适用)|undefined|

if 语句可以用于任何类型：

`var msg = "Hello World";`
`if (msg) {`
`    alert(Boolean(msg));`
`}`


### Int 类型

可以通过函数（Number(), parseInt(), parseFloat()）转换数值。

    Number("0011")      //11
    parseInt("070")     //八进制 56
    parseInt("0xAF");   //十六进制 175
    parseInt("AF", 16); //十六进制 175（建议使用这种方法，确定转换进制）

### String 类型

字符串用双引号和单引号表示都可以。

转换为字符串：
使用 toString() 函数。数值类型可以传入参数转化进制

    var age = 10;
    age.toString();    //"10"
    age.toString(2);   //"1010"
    age.toString(8);   //"12"
    age.toString(16);  //"a"
    
null 和 undefined 是没有 toString() 方法的。在不确定的情况下可以调用 `String()`。如果是 null 或 undefined 则返回 "null" 或 "undefined"，否则返回变量的 toString() 函数。

### Object 类型

hasOwnProperty(propertyName)：检查属性名在当前对象中是否存在。
isPrototypeOf(object)：检查传入的对象是否是另一个对象的原型。
propertyIsEnumerable(propertyName)：检查给定的属性是否能够使用 for-in 语句。

## 操作符

### 相等操作符

1. 相等和不相等
   ==和!=，对比的是两个转换好的操作数。"55" == 55(true)
2. 全等和不全等
   ===和!===，比较的是不转换的操作数。"55" === 55(false)

## 语句

### for-in 语句
用来枚举对象的属性。

    for (property in expression) statement

    //当前语句会循环枚举 window 对象的所有属性并输出。
    for (var propName in window) { 
        document.write(propName);
    }

### label 语句

    label : statement
   
    start : for (var i = 1, i  <= count, i ++)  {
        alert(i);
    }

start标签可以在之后通过 break 和 continue 语句用。加标签的语句一般配合循环语句使用。

### with 语句
为了减少调用同一对象时代码的编写量。

    var qs = location.search.substring(1); 
    var hostName = location.hostname; 
    var url = location.href;

    //使用with语句
    with(location){
        var qs = search.substring(1); 
        var hostName = hostname; 
        var url = href;
    }

## 函数

    function functionName(arg0, arg1 ...)  {
        statements
        //函数会在执行到 return 语句后停止并退出
        return ...
    }

### 理解参数

－ 参数的数量没有限制，从零到多个，参数的类型也很随意。
－ 参数可以通过隐藏的 `argments` 对象访问（类似数组），`argments[0]` 表示第一个参数，以此类推。
－ 想要知道有多少个参数调用 `argments.length`。
－ 没有传递值的参数会被定义为 undefined

    sayHi("World", "too")  // "Hello Worldtoo"
    function sayHi() {
        alert("Hello " + argments[0] + argments[1]);
    }

### 没有重载

函数在多处定义时会选择后定义的一个。

# 变量、作用于和内存问题

## 基本类型和引用类型的值

－ 基本类型单纯存储数据段的值，如 Number 等类型；
－ 引用类型是对象，保存多个值。操作对象时实际上操作的是引用。

### 动态的属性

引用类型的值可以为其添加属性和方法看（也可以改变和删除）。

    var person = new Object();
    //添加属性
    person.name = "Hani";

### 传递参数

- 按值传递时函数内部变化不会影响到外部的值
- 按引用传递时会影响对象的值，前提是引用没变。

    var num = 10;
    function add(num) {
        return ++num;  //11
    }
    alert(num);    // 10

    function setName(obj) {
        obj.name = "zjd";
        obj = new Object();  //obj改变了引用
        obj.name = "zjf"
    }
    var person = new Object();
    setName(person)
    alert(person.name)  //zjd，改变引用后不管用

### 检测类型

检测变量是否是基础类型使用 `typeof` 操作符；检测是什么类型的对象使用 `instanceof`。

## 执行环境和作用域

执行环境的概念在 JavaScript 中最重要，一个变量或函数的执行环境定义了能访问哪些其他数据（即作用于）。
每个执行环境关联一个变量对象，变量对象保存着所有定义的变量和函数。

当代码在环境中执行时，会创建一个变量对象的作用域链。作用是有序访问有权访问的所有变量和方法。作用域的前端总是正在执行的环境的变量对象。如果变量对象是函数，第一个是 `argments` 对象，接下来一个是包含环境，再下一个包含环境...以此类推，全局环境变量是最后一个作用域链。环境销毁后保存在其中的变量和函数也会销毁。


### 延长作用域链

通过语句临时增加一个变量对象，在代码执行结束之后才移除。比如：try-catch, with 语句。

### 没有块级作用域

if语句、for循环语句中定义的变量会添加到下一个执行坏境中。如果变量没有用 var 声明就会变成全局还环境。

    for (var i = 0; i < 10; i++) {
        ...
    }
    alert(i); //10，可以访问变量i

    function add(num1, num2) {
        sum = num1 + num2;
    }
    add(10, 20);
    alert(sum); //30，sum是全局环境

# 引用类型

## Object 类型

有两种声明对象的方法：

    var person = new Object();  //new 创建
    person.name = "zjd";
    person.age = 23;

    var person = {  //对象字面量表示法
        name : "zjd",
        age : 23
    }
    //以数组形式输出属性值
    alert(person['name']); // OUTPUT zed
    //创建新属性
    person['sex'] = "male";


### 数组类型

创建数组的方法：

    var color = Array();  //new 可以省略
    
    var color = ["red", "green", "yellow"];  //字面量表示法
    var color = [];  //空数组

    color[color.length] = "black";  //数组的长度可以动态增加。

访问不存在的数组元素得到的是 undefined。

|         方法名     |           作用                           |
|---------------------|----------------------------------------|
|isArray()       | 检测是否是数组                                |
|toString()      |字符串形式显示数组                            |
|toLocaleString()|同toString()，重写可以输出不一样的信息|
|join()          |同toString()，但可以自定义分隔符       |
|push()          |推入一项到最后                        |
|pop()           |弹出最后一项                            | 
|shift()         |弹出第一项                               |
|unshift()       |推入到第一项                            |
|reverse()       |反转顺序                              |
|sort()          |升序排列数组                            |
|concat()        |不传参数复制数组；传入参数，复制并添加新数组|
|slice()         |返回删除的元素<br>复制数组指定范围内的元素组成新数组  |
|splice(index, deleteItems, addItems)| 删除：splice(0, 2) <br> 插入：splice(1,0, "z", "j") <br> 替换：splice(0, 2, "z", "j")|
|indexOf()       |第一位开始查找元素，第一个参数查找值，第二个元素查找的起点|
|lastIndexOf()   |最后一位开始查找数组，其他同 indexOf() 方法|
|every()         |对数组每项执行给定函数，都为true则返回true|
|some()          |对数组每项执行给定函数，有一项为true则返回true|
|filter()        | 对数组每项执行给定函数，返回true的元素组成新数组|
|forEach()       |对数组的每项运行给定函数，没有返回值|
|map()           |对数组每项执行给定函数，返回每次函数调用的结果组成新数组|
|reduce(function, initValue)| 从数组第一项开始遍历|
|reduceRight(function, initValue)| 从数组最后一项开始遍历|

    //排序方法
    //sort() 方法是按照字符串顺序排列的，也就是说 10 比 5 小。
    //解决方法定义一个比较函数作为参数传入 sort() 方法。
    function compare(value1, value2) {
        if (value1 < value2) {
            return -1
        } else if (value1 > value2) {
            return 1
        } else {
            return 0
        }
    }
    var nums = {0, 10, 15, 5}
    nums.sort();  //[0, 10, 15, 5]
    nums.sort(compare); //[0, 5, 10, 15]

    
    //迭代方法
    var nums = [1, 2, 3, 4, 5, 4, 3, 2, 1];
    nums.every(function(item, index, array) {  //item 元素，index位置，array当前数组
        return (item > 2);
    })  //返回 false，并非每项都大于2.

    nums.filter(function(item, index, array) {
        return (item > 2);
    })  //[3, 4, 5, 4, 3] 大于2的组成新数组

    nums.map(function(item, index, array) {
        return item * 2;
    })


    //缩小方法
    var values = [1, 2, 3, 4, 5];
    values.reduce(function(prev, cur, index, array) {
        return prev+cur  //第一次遍历prev是1，cur是2；第二次遍历prev是3，cur是3
    }); //最终返回15

## Date 类型

解析字符串的格式：
"9/13/2017"
"January 12, 2017"

创建指定日期：

    var date = new Date("May 5, 2004");
    var date = new Date(Date.UTC(year, month(0-11), day, min, second))  //日期之后可选
    var date = Date.now()  //取得当前时间的方法

|    方法名            |           作用                   |
|---------------------|----------------------------------|
|toDateString()       | 显示星期、月、日、年               |
|toTimeString()       | 显示时、分、秒和时区               |
|toLocaleDateString() |特定地区的格式显示星期、月、日、年   |
|toLocaleTimeString() |    同toString()                  |
|toUTCString()        | 显示UTC日期                       |
|getTime()            |以毫秒形式返回值                    |

## RegRex 类型

|flags|作用                                    |
|-----|----------------------------------------|
| g   |global,全局模式，匹配所有字符串           |
| i   |case-insensitive，不区分大小写模式        |
| m   |multiline，在到达第一行末尾时会再搜索下一行|

使用所有元字符都必须转义：
( [ { \ ^$| } ] ) ? * + .

    //字面量形式创建正则表达式    
    var expressions =  / pattern / flags;
    //构造函数形式创建正则表达式
    var expressions = new RexReg("pattern", flags);

    //匹配所有cat或bat，不区分大小写
    var pattern = /[bc]at/gi;
    var pattern = new RexReg("[bc]at", gi);
    //匹配所有[bc]，，不区分大小写
    var pattern = /\[bc\]/gi;
    var pattern = new RexReg("\\[bc\\]at", gi)

字面量和构造函数的区别：
- 字面量是共享同一个 RegRex 实例，而构造函数是每次创建，互相独立。
- 循环中使用字面量创建的正则表达式，会接着上一次查找的位置开始，而非从头开始。

### RexReg实例属性

每个正则表达式的实例都拥有以下属性：

|   属性   |  作用                   |
|----------|------------------------|
|global    |是否使用了全局模式       |
|ignoreCase|是否忽略大小写           |
|lastIndex |开始搜索字符的位置       |
|multiline |是否可以多行查找         |
|source    |返回字面量形式的正则表达式|

### RexReg 实例方法

    //exec 方法，查找匹配项，返回数组
    var pattern = /mon( and dad( and baby)?)?/gi; //全局模式，忽略大小写
    var text = "mom and dad and baby";            //要匹配的字符串
    var matches = pattern.exec(text);
    matches.index;                                // 0，匹配项在字符串中的位置
    matches.input;                                //"mom and dad and baby",匹配到的字符串
    matches[0];                                   //"mom and dad and baby"，数组的第一项为匹配到的字符串
    matches[1];                                   //" and dad and baby"，数组的第二项是与第一个捕获组匹配的内容

    //test 方法，如果匹配则返回true
    var pattern = /\d{3}
    pattern.test(111)                             //返回 true，匹配到输出3个数组

当不设置全局模式时，只会匹配第一项，设置以后会从上次匹配的位置开始

## Function 类型

定义函数的方法：

    function sum(num1, num2) {
        retur num1 + num2;
    }
    //函数表达式定义函数
    var sum = function(num1 + num2) {
        return num1 + num2
    }

    var another = sum;  //没有圆括号表示访问函数指针，指向同一个函数。
    //sum = null;       //sum 指向空值，another 不变。

每个函数都是 Function 类型的实例，也就是说函数和包含指针的变量没什么不同。

有了函数表达式的存在，所以 JavaScript 不需要函数重载。

### 函数声明和函数表达式的区别

解析器先解析函数声明，使其可访问，等到执行到所在代码行才解析执行。
所以先执行代码写在函数声明的前面可以顺利执行，但是函数表达式就不行。

### 作为值的函数

函数可以作为函数的参数和返回值来使用。

    function callSomeFunction(someFunction, someArgument) {  // someFunction 没有圆括号，访问函数指针
        return someFunction(someArgument);
    }

    //自定义排序
    //根据指定属性排序
    function createComparisionFunction(propertyName) {
        return function(object1, object2) {
            var value1 = object1[propertyName];
            var value2 = object2[propertyName];
            if (value1 < value2) {
                return -1;
            } else if (value1 > value2) {
                return 1;
            } else {
                return 0;
            }
        };
    }
    //根据名字排序
    var data = [{name: "zjd", age: 19}, {name: "zjs", age: 30}];
    data.sort(createComparisionFunction("name"));  

### 函数内部属性

函数内部有两个对象，arguments 和 this。arguments内部有一个 callee 属性，它指向拥有arguments对象的函数

    //阶乘，从1乘到num
    function factorial(num) {
        if (num <= 1) {
            return 1;
        } else {
            return num * arguments.callee(num - 1);  //代替 num * factorial(num - 1)，当没有再引用factorial 函数名时会失效。
        }
    }

this 是引用向正在操作的函数的环境对象。

    window.color = "red";
    var o = { color: "blue };
    function sayColor() {
        alert(this.color);
    }
    sayColor();            //red，开始 this 属于全局作用域
    o.sayColor = sayColor;
    o.sayColor();          //blue，把函数引向o的函数时，this也引向o对象

### 函数属性和方法

|属性      |作用                                                          |
|---------|--------------------------------------------------------------|
|length   |函数希望接收的参数个数                                          |
|prototype|保存了很多实例方法，toString()等。创建自定义引用类型和实现继承时常见|

|方法            | 作用                                          |
|----------------|----------------------------------------------|
|apply()         |在特定的作用于中调用函数，接受两个参数，this和数组|
|call()          |同apply()，传入的参数是要每个变量都写出来的      |
|bind()          |创建函数实例，传入参数为绑定this值的对象         |
|toString()      |返回函数代码                                   |
|toLocaleString()|返回函数代码                                   |
|vallueOf()      |返回函数代码                                   |

    function sum (num1, num2) {
        return num1 + num2;
    }
    function callSum1(num1, num2) {
        //return sum.apply(this, argument)
        return sum.apply(this, [num1, num2])  //两者都行Array数组或argument
    }
    function callSum2(num1, num2) {
        return sum.call(this, num1, num2)     //逐个写变量
    }
    //扩充函数赖以运行的作用域，减少对象和方法之间的耦合。
    window.color = "red";
    var o = { color: "blue" };
    function sayColor() {
        alert(this.color);
    }
    sayColor.call(window);                     //输出red
    sayColor.call(o);                          //输出blue

    var objectSayColor = sayColor.bind(o);
    objectSayColor();                          //输出blue

## 单体内置对象

常见的内置对象有String，Object、Array，还有两个单体内置对象是Global和Math。

|方法|作用|
|----|----|
|encodeURI()         |只对URI的空格编码|
|encodeURIComponent()|对URI的所有字符编码|
|decodeURI()         |对URI解码，适合encodeURI()编码的字符串|
|decodeURIComponent()|对URI解码，适合encodeURIComponent()编码的字符串|

    var uri = “http://www.wrox.com/illegal value.htm#start”;
    encodeURI(uri);           //”http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start”
    encodeURIComponent(uri);  //”http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start”

# 面向对象的程序设计

创建对象：

    var person = {
        name: "zjd",  //创建属性
        age: 22,
        job: "Software Enigineer"
        
        sayName: function() {  //创建函数
            alert(this.name)
        }
    }

## 创建对象

### 构造函数模式

    function Person(name, age, job) {
        this.name = name;
        this.age = age;
        this.job = job;
    }
    Person person = new Person("zjd", 22, "Doctor";)

    //构造函数也可以当作普通函数使用
    var o = new Object();
    Person.call(o, "zjd", 22, "Doctor");

### 原型模式

创建的每个函数都有 prototype 属性，该属性是个指针，指向对象。可以共享实例的属性和方法。

    function Person() {}
    Person.prototype.name = "zjd";
    Person.prototype.sayName(): function() {
        alert(this.name);
    };
    Person person1 = new Person();
    Person person2 = new Person();
    person1.sayName();                      //zjd
    person2.sayName();                      //zjd

    //实例添加的属性会覆盖掉原型对象的属性
    person1.name = "abc";
    alert(person1.name);                    //abc
    alert(person2.name);                    //zjd

    //hasOwnProperty() 方法，当实例的属性是自己的时，返回true
    alert(person1.hasOwnProperty("name"));  //true
    alert(person2.hasOwnProperty("name"));  //false

    //delete操作符可以删除实例属性，重新访问原型对象的属性
    delete person1.name; 
    alert(person1.name);                    //zjd

    //in 操作符，不管实例的属性还是原型对象的属性都返回 true
    alert(name in person1);                 //true

    

#### 原型是怎么工作的？

每当函数创建时，prototype 属性也创建。以Person为例，Person.prototype 指向原型对象。Person.prototype.constructor 指回Person。每个Person实例都有内部属性，且只指向Person.prototype。

isPrototypeOf() 可以检测是否是原型对象的实例。
Object.getPrototypeOf() 方法可以获取原型的实例，调用原型对象共享的属性和方法。

访问一个属性时，会先查找实例有没有这个属性，如果没有再去查找对象的原型有没有这个属性。
对象的原型属性是不可以被重写的，所以实例会创建一个新的同名属性。

#### 优化原型语法

    function Person() {}
    //字面量形式创建原型对象的属性和方法，但constructor 属性不再指向 Person
    Person.propotype() = {
        constructor: Person,   //只能通过手动指定值来使 constructor 指向 Person
        name: "abc",
        age: 19,
        job: "Doctor",
        sayName: function() {
            alert(this.name);
        }
    }

原型对象是动态性的，即使先创建对象再修改值，得到的也是修改后的值。
如果是重写了原型对象的属性和方法，则之前定义的实例还是归之前的原型对象。

### 构造函数和原型模式的组合

构造函数负责定义实例的属性，原型模式负责定义方法和共享属性。

    function Person(name, age, job) {
        this.name = name;
        this.age = age;
        this.job = job;
        this.friends = ["Shelby", "Court"];
    }
    Person.proprtype = {
        constructor: Person;
        sayName: function() {
            alert(this.name);
        }
    };
    //sayName方法是共享的，其他属性都属于每个实例自己。

## 继承

JS只支持实现继承，不支持接口。主要通过原型链完成。

### 原型链

在两个引用类型之间继承属性和方法。Sub的实例指向Sub.propotype，Sub.propotype指向Super.propotype

    functioin  Super {
        this.property = true;
    }
    Super.propotype.getSuperValue = function() {
        return this.property;
    };

    //继承，子类的原型对象是父类的实例
    Sub.propotype = new Super();
    
    function Sub {
        this.property = false;
    }
    //**添加新方法和重写方法需写在创建实例之后。**不可以用对象字面量形式创建原型方法
    //定义子类新方法
    Sub.propotype.getSubValue = function() {
        return this.property;
    };
    //子类的实例可以调用父类函数
    var instance = new Sub();
    instance.getSupervalue();  //true

    //重写父类方法
    Sub.propotype.getSuperValue = function () {
        return false;
    }

所有引用类型继承自Object，默认情况下所有函数的原型对象是Object的实例。

#### 原型链的缺点

1. 构造函数创建的父类方法在父类的实例中是每个单独的，但到了子类就是共享同一个父类的属性。
2. 当创建了子类的实例后，不能传递参数给父类的构造函数。

### 借用构造函数

负责解决原型链的引用值问题，每个子类实例有自己的父类属性。在子类构造函数中通过apply()或call()方法调用父类构造函数创建实例。

    function Super() {
        this.color = ["red", "yellow", "blue"];
    }
    function Sub() {
        // 继承父类
        Super.call(this);
    }
    var instance1 = new Sub();
    instance1.color.push("black");
    var instance2 = new Sub()
    alert(instance1.color);    //red, yellow, blue, black
    alert(instance2.color);    //red, yellow, blue


    //可以在子类构造函数内部传递参数给父类构造函数
    function Super(name) {
        this.name = name;
    }
    function Sub() {
        //传递参数给父类
        Super.call(this, "abc");
        //后添加属性，避免被父类重写
        this.age = 19;
    }
    var instance = new Sub();
    alert(instance.name);    //abc
    alert(instance.age);     //19

### 原型式继承

创建对象的副本，且对象的属性都是共享的。
Object.create() 方法，第一个参数是对象，第二个参数是定义额外的属性，第二个参数也可以覆盖父类的属性。

    var person() {
        name: "abc";
        friends: ["hellen", "david", "jack"];
    }
    var p1 = Object.create(person, {name: {value: "Grey"}});
    p1.friends.push("zxc");
    var p2 = Object.create(person);
    alert(p1.name);      //Gery
    alert(p1.friends);   //hellen, david, jack, zxc
    alert(p2.name);      //abc
    alert(p2.friends);   //hellen, david, jack, zxc

    ### 寄生继承

    function createAnother(original) {    
        var clone= object(original);    //创建新的对象，object()可以被任何返回新对象的函数代替。
        clone.sayHi = function () {    //增强对象
            alert("Hi");
        };
        return clone;    //返回对象
    }
    var person {
        name: "abc",
        friends: ["qwe", "rty", "uio"];
    }
    var p1 = createAnother(person);
    p1.sayHi();  //此对象有父类的属性，还可以调用函数。

使用这种方法添加函数会导致无效率的函数复用，类似构造函数模式。

### 寄生组合式继承

组合继承的缺点是会调用两次超类构造函数，在创建子类实例和构造函数中。
寄生组合式继承使用借用构造函数继承属性，使用混合的原型链继承方法。

    function inheritPrototype(sub, super) {  //接收sub和super的构造函数
        var propotype = object(super.propotype);  //创建super原型的clone
        propotype.constructor = sub;    //获得因重写丢失的默认构造函数属性
        sub.propotpe = propotype;    //分配对象
    }

    function Super(name) {
        this.name = name;
        this.colors = ["red", "blue", "green"];
    }

    Super.propotype.sayName = function() {
        alert(this.name);
    }

    function Sub(name, age) {
        Super.call(this, name);
        this.age = age;
    }
    inheritPropotype(Sub, Super);    //避免Sub.propotype不必要和不使用的属性
    Sub.propotype.sayAge = function() {
        alert(this.age);
    }

# 函数表达式

## 立即调用函数表达式

1. 函数中声明的变量可以绕过置顶声明规则；
2. 避免新变量被解释成全局变量或函数名占用全局变量名的情况。

在JS中没有块级作用域，可以用匿名函数模仿。

    //函数表达式
    (function(args...) {  // 参数：将作用域外部变量传递进函数
            //块级作用域
    }) ();  //最后一对括号表示马上执行
## 私有变量

可以访问私有变量的方法叫特权方法。JS中设置set和get的方法：

    function Person(name) {
        //设置get方法
        this.getName = function() {
            return name;
        }
        //设置set方法
        this.setName = function(value) {
            name = value;
        }
    }


    //静态私有变量，私有变量和函数由实例共享
    (function() {
        var name = "";
        Person = function(value) {
            name = value;
        }
        Person.propotype.getName = function() {
            return name;
        }
        Person.propotype.setName = function(value) {
            name = value;
        }
    });

    var person1 = new Person("abc");  //getNme = "abc"
    var person1.setName("qwe");       //getName = "qwe"
    var person2 = new Person("zxc");  //person2.getName = "zxc", person1.getName = "zxc"
    
### 模块模式

负责为单例创建私有变量和特权方法。
JS通过对象字面量创建单例。

    var singleton = function() {
        //私有变量和方法
        var privateValue = 10;
        function privateFunction() {
            return false
        }
        //此处还可以进行一些初始化操作...

        //返回的对象字面量，包含公共属性和方法
        return {
            publicProperty = true;
            publicMethod : function() {
                privateValue++;
                return privateFunction;
            }
        };
    }();

### 增强的模块模式

适合单例必须指定类型的实例。

    var singleton = function() {
        var privateValue = 10;
        var privateFunction() {
            return true;
        }

        var obj = new CustomType();  //指定返回的类型
        obj.publicValue = true;
        obj.publicMethod = function() {
            privateValue++;
            return privateFunction;
        };
        return obj;
    }();

# 运算符

## 扩展运算符

用 `...` 表示。用于数组结构和解构（快速取得数组中的元素或对象中的属性）。

### 函数中

    //可以代替 `Function.propotype.apply`。
    function myFunction(a, b, c) { }
    var args = [1, 2, 3];
    //myFunction.apply(null, args);
    myFunction(...args);  //可多次使用扩展操作符

    //数组在对象中展开
    var dateFields = [1970, 1, 1];       //array
    var date = new Date(...dateFields);  //new 对象不可以传入数组，可以通过在对象中解构数组的方法

### 数组中
    
    //字符串转数组
    var str = 'hello';
    var arr = [...str];  //变成数组 ['h', 'e', 'l', 'l', 'o']

    //合并数组
    var arr1 = [1, 2, 3];
    var arr2 = [4, 5, 6];
    arr1 = [...arr1, ...arr2];

### 对象中

    var obj1 = { foo: "bar", x: 2 };
    var obj2 = { foo: "baz", y: 3};
    var mergeObj = { ...obj1, ...obj2}; // {foo: "baz", x: 2, y: 3} 


微信小程序中 setData() 修改值，传入的只能是对象。

    this.setData({
        varName: value  //冒号左边为data里的变量名，右边为传入的值
    })