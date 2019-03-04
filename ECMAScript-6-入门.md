### babel
* babel-cli 命令行转码
* babel-register 改写require()，每当require加载.js .jsx .es .es6后缀的文件，就会先用babel转码
* babel-core 如果代码需要babel的api进行转码，则需要babel-core模块，一般babel插件都依赖
* babel-polyfill  为新的api,如Iterator、Generator、Set、Map、Proxy、Reflect、Symbol、Promise等全局对象，以及一些定义在全局对象上的方法（比如Object.assign）提供垫片


### let / const
* 块级作用域
* 无变量提升
* 暂时性死区 当进入块内，这个块就是let声明的变量的死区，在声明前，这个变量都不可用。
```
var tmp = 123;
if (true) {
  tmp = 'abc'; // ReferenceError ,并不会读取到全局的tmp
  let tmp;
}
```
（ReferenceError：XX is not defined 未声明      |          undefined  声明未赋值）
* 不允许重复声明
* es6明确允许在块级作用域内声明函数，且在块级作用域外不可引用，因为浏览器环境不同，尽量避免块级作用域内声明函数。

### 声明变量
* es5  var function
* es6 var function let const import class

### 顶层对象的属性
顶层对象，在浏览器内指window对象，node环境指global对象
*  es5  全局变量就是顶层对象的属性
*  es6  为了保证兼容性和逐步将顶层对象的属性和全局变量解开，规定var function 声明的全局变量仍然是顶层变量的属性，而let，const，class声明的全局变量，不属于顶层对象的属性

#### global对象
* es5内顶层对象不统一，同一段代码为了能在各种环境下，都能取到顶层对象，一般使用this变量，但也存在局限性
* 一个提案里面，引入global作为顶层对象，即所有环境下，global都存在，可以从它拿到顶层对象
   * 垫片 system.global 模拟了这个提案
```javascript
import getGlobal from 'system.global';
const global = getGlobal();  //将顶层对象放入变量global。
``

### 变量的解构赋值
es6 新增解构
* 只要某种数据结构具有 Iterator 接口，都可以采用数组形式的解构赋值。
* 解构赋值允许指定默认值，如果默认值是一个表达式，则表达式是惰性求值的（默认值生效的条件是，对象的属性值严格等于undefined。）
* 数组解构按位置，变量解构按属性名
* 字符串可以解构    此时字符串被转换为类似于数组的对象。 （可以解构字符，也可以解构属性length）
* 解构前，数值和布尔值会先转换成对象
解构实用tips
1. 交换变量值
```javascript
let x = 1;
let y = 2;

[x, y] = [y, x];  //先[y,x]=[2,1],然后解构
```
2.  函数参数和返回值解构，json对象解构
3.  函数参数默认值， 避免了函数内部 let foo = obj.foo || 'false';这样的语句
4. 遍历Map解构，获取键名和键值
for  of 遍历循环（任何部署了Iterator接口的对象都可以用）
```javascript
const map = new Map();
map.set('first','hello');
map.set('second','world');

for (let [key, value] of map) {
  console.log(key,value);
}
```
5. 输入模块的指定方法
const { SourceMapConsumer, SourceNode } = require("source-map");
6. 将集合转为数组
let set = new Set([1,2,3,3,5,6,4]);
let array = [...set]  //[1,2,3,5,6,4]


### 扩展  generator iterator
* 迭代器是一种特殊对象，具有专门为迭代设计的接口，所有迭代器对象都有next()方法，每次调用返回一个结果对象{value：下一个将要返回的值，done:当没有更多可返回数据时返回true }
* 创建一个迭代器很复杂，es6中迭代器的编写也很复杂，所有es6中引入了一个生成器对象，让创建迭代对象变得简单
   * 生成器是一种返回迭代器的函数   通过function关键字后的星号(*)来表示 function *createIterator()
   * 关键字 yield 只能在生成器内部使用（es6新特性）执行完yield后就不再执行，直到调用下一次next()
   * 生成器默认会生成Symbol.iterator属性赋值，因此所有通过生成器创建的迭代器都是可迭代对象
```javascript
function *createIterator(items) {
    for (let i = 0; i < items.length; i++) {
        yield items[i];
    }
}
let iterator = createIterator([1, 2, 3]);
console.log(iterator.next()); // "{ value: 1, done: false }"
console.log(iterator.next()); // "{ value: 2, done: false }"
console.log(iterator.next()); // "{ value: 3, done: false }"
console.log(iterator.next()); // "{ value: undefined, done: true }"
// 之后的所有调用
console.log(iterator.next()); // "{ value: undefined, done: true }"
```
生成器的一个常用功能是生成状态机
```javascript
let state = function*() {
  while (true) {
    yield 'A';
    yield 'B';
    yield 'C';
  }
}
```
* 可迭代对象具有Symbol.iterator属性，Symbol.iterator通过指定的函数可以返回一个作用于附属对象的迭代器。
  * let map = new Map([ ["name", "huochai"], ["age", 25]]); let iterator = map[Symbol.iterator](),其中iterator就是一个迭代器， map是一个可迭代对象
  * 除了内建可迭代对象，可创建可迭代对象，默认情况下，给对象Symbol.iterator属性添加一个生成器，则可以变成可迭代对象
```javascript
let collection = {
    items: [],
    *[Symbol.iterator]() {
        for (let item of this.items) {
            yield item;
        }
    }
};
```
  * 集合对象迭代器   entries()【键值对】 values()【值】  keys()【键】

### 字符串扩展
* es6加强了对Unicode的支持
* es6后，有六种方法表示一个字符
```javascript
'z'  '\z'   '\172'   '\x7A'  '\u007A'   '\u{7A}' 完全相等
```
*  es6新增codePointAt() 能够正确处理4个字节存储的字符，返回一个字符的码点（原来的chartAt, charCodeAt 对于4字节的字符处理不正确）
* es6的String.fromCodePoint() 能够识别32位的UTF-16字符（原来的String.fromCharCode）
* es6新增字符串遍历接口  for ... of,比起传统的for循环，能够识别大于4字节字符
* es6新增字符串实例的normalize()方法，用来将相同字符的不同表示方法统一为一样的形式 
* 传统上js只有indexOf()方法，可以用来确定一个字符是否包含在一个字符串中，es6新增三种方法
   *  **includes(s, n)**  是否找到了参数字符串s。n表示从第几个字符开始
   *  **startsWith(s, n)** 参数字符串是否在原字符串的头部。
   *  **endsWith(s, n)** 参数字符串是否在原字符串的尾部，n表示前几个字符
* repeat()
* es2017引入了字符串补全长度的功能，如果某个字符串不够指定长度，会在头部或尾部补全
   *   **padStart(10,'----')**
   *  **padEnd(10, '----')**
* matchAll()
* 模板字符串  所有的空格和换行都是被保留的，可以使用trim()消除
* 标签模板  alert `123`  //等同于alert('123');
  *  过滤html字符串
  *  i8n 
```javascript
`my name is ${name}, ${friendName} is my friend`
 //相当于 i8n(['my name is ', ', ', is my friend], name, friendName)
```
 * String.raw()  它会将所有变量替换，而且对斜杠进行转义  String.raw`hi\n${1+2}`  //hi\\n3

### 数值的扩展
* es6 提供了二进制和八进制数值的新的写法 0b(0B)二进制   0o(0O)八进制
* 转十进制 Number()
* es6 新增Number.isFinite()  Number.isNaN()
    *  如果参数类型不是数值，Number.isFinite一律返回false。如果参数类型不是NaN，Number.isNaN一律返回false。
   *  传统的全局方法isFinite() isNaN() 是先调用Number()转换为数值，再判断，而这两个方法只对Number有效
* es6 移植全局方法到Number对象 Number.parseInt()  Number.parseFloat()
* Number.isInteger() 是否是整数
* es6新增 Number.EPSILON常量，表示JavaScript 能够表示的最小精度
  Number.MAX_SAFE_INTEGER(Math.pow(2, 53) - 1)  number.MIN_SAFE_INTEGER (-(Math.pow(2, 53) - 1))

#### es6再Math对象上新增17个与数学相关的方法
* Math.trunc() 去除小数部分，返回整数部分,对于非数值，会内部使用Number转换为数值，而parseInt()不会
* Math.sign()  参数为正数，返回+1；参数为负数，返回-1；参数为 0，返回0；参数为-0，返回-0;其他值，无法转换为数值，返回NaN。
* Math.cbrt() 立方根
* Math.clz32() 
* Math.imul()  带符号整数乘法
.......
#### 指数运算符  es2016新增（**）
   
### 函数的扩展
* 新增函数参数默认值
* 参数默认值和解构赋值默认值结合
```javascript
function foo ({x, y = 1} = {}) {}
// 当没有参数是，参数设置为{}，然后解构{}赋值x===undefined, y ===1
```
* 函数的length属性，将返回遇到第一个指定默认值的参数前面的参数个数
* 设置了参数的默认值，函数在声明初始化时，参数会形成一个单独的作用域
* es6引入rest参数，用于获取函数的多余参数，这样就可以不使用arguments，rest参数是一个数组
```javascript
//rest 参数只能是最后一个参数
function add(...args) {
  let num = 0;
  for (let i of args) { num+= i}
  return num;
}
add(2,5,2);
```
* es5开始，函数内部可以设定为严格模式，es2016，规定，只要函数参数使用了默认值，解构赋值，或者扩展运算符，则内部不能显示设定为严格模式
* es6写入标准 fun.name返回函数的函数名
  ** (new Function).name  //'anoymous'
  ** foo.bind().name  //'bound foo'
#### 箭头函数
* this永远指向定义时所在的对象
* 不能作为构造函数，即不能使用new命令
* 没有arguments对象，只能用rest参数代替
* 不能使用yield
* 实际上箭头函数没有this，内部的this就是外部代码块的this
#### 双冒号运算符 :: 函数绑定运算符
#### 尾调用
* 某个函数的最后一步是调用另一个函数，而这个函数的最后一步就叫做尾调用
* 尾调用因为是函数的最后一步，如果不需要外层函数的值作为参数，那么就不需要保留外层函数的调用桢，这叫做尾调用优化，可以节省内存。
* 函数调用自身，称为递归，如果尾调用自身，称为尾递归。
* 递归因为需要保留很多调用桢，容易发生栈溢出错误，而使用尾递归，只存在一个调用桢，节省内存
* es6规定，所有ECMAscript的实现都部署尾调用优化，所以es6使用尾递归可以节省内存
* es6的尾调用优化只在严格模式下开启，因为正常模式下有变量func.arguments和func.caller可以跟踪函数的调用栈，使用严格模式会禁用这两个变量
* 尾递归优化只在严格模式下生效，正常模式下，需要自己实现尾递归优化，即使用循环替换递归。
* es2017允许函数最后一个参数有尾逗号


### 扩展  Function对象
* Function 类可以表示开发者定义的任何函数
* 用Function直接创建函数语法
var fun = new Function(arg1, arg2,..., function_body); 这些参数都必须是字符串
* 所有函数都应该看作Function类的实例
* 函数属于引用类型，所有也有属性和方法 length属性(可以接受参数个数) toString() valueOf()方法，返回函数源码

### 数组的扩展
#### 扩展运算符应用
* 替代apply  Math.max(...arr)
* 数组复制 arr2= [...arr1];
* 数组合并 [arr1, arr2]
* 字符串转数组  [...str]
* 可迭代对象都可转为数组
#### 类数组
* arrayLike 是指含有length属性的所有对象
* es5 [].slice.call(arrayLike) //原理是，arrayLike.slice()，没有传入start, end,则生成一个新数组即从头截取到尾(由length控制）
* es6 Array.from()  类数组对象转数组，可迭代对象转数组,同时提供map功能，第二个参数就是对每个值的处理函数
* Array.of() 用于将一组值转换为数组
* copyWithin() 将数组内的指定位置复制到其他位置target（粘贴操作的位置）, start, end（复制操作的位置）
* find(), findIndex() find返回第一个符合条件的成员，findIndex返回位置，第一个参数回调，第二个可选参回调内的this
* fill(value, start, end) 用定值填充数组
* entries() values() keys()
* es2016引入includes() 返回数组是否包含某值，与arr.indexOf(value) !== -1 相比，不会造成NaN误判
* flat() 拉平n 层，无限拉平为一层（可以用Infinity关键字作为参数）
* flatMap() 相当于先map,然后再flat,只拉平一层
#### 数组的空位
* es5 对空位处理不一致，大多数情况下会忽略空位
 - forEach(), filter(), reduce(), every() 和some()都会跳过空位。
 - map()会跳过空位，但会保留这个值
 - join()和toString()会将空位视为undefined，而undefined和null会被处理成空字符串。
* es6 则是明确将空位转为undefined
 - Array.from()  ...扩展运算符会将空位转为undefiend
 - copyWithin()会将空位一起拷贝
 - fill() 将空位视为正常位置
 - entries()、keys()、values()、find()和findIndex()会将空位处理成undefined。
 - for ... of 循环会遍历空位， 而es5的map()空位会被跳过

### 对象的扩展
#### Object数据结构
* es6 允许属性简洁表示法  const obj = { name, age };
* 方法简洁 const obj = { myName(){}, }
* es6 允许字面量定义对象时，用表达式作为对象属性名
```javascript
let name = 'name'
let obj = {
  [name]: 'cassie',
  ['my'+ 'name']: 'cassie'
} // 把表达式放在方括号内
```
* 属性的setter getter(es5/es6)
#### 属性的可枚举性和遍历
* 对象的每一个属性都有一个描述对象Descriptor
Object.getOwnPropertyDescriptor(obj, 'toString').enumable === true即obj.toString是可枚举的
有些操作会会忽略不可枚举的属性
* for ... in  遍历自身和继承的可枚举属性
* Object.keys()  返回对象自身所有的可枚举键名
* JSON.stringify()  串行自身可枚举属性
* Object.assign()  es6新增方法  拷贝自身可枚举属性
 * es6 规定，所有Class的原型方法都是不可枚举的
我们在继承的时候，一般只关心对象自身的属性，所有尽量用Object.keys(),而不用for .... in循环
#### 遍历对象的属性
* for ... in  自身，继承的   可枚举属性（无symbol属性）
* Object.keys(obj)  自身，无继承的 可枚举属性（无symbol）
* Object.getOwnPropertyNames(obj) 自身的，无继承的  所有属性（无symbol）
* Object.getOwnPropertySymbols(obj) 自身 无继承，symbol的所有属性键名
* Reflect.ownKeys(obj) 自身 无继承，含symbol的所有属性
#### super
* es6新增super，指向**当前对象的原型对象**，只能用在对象的方法中(对象方法的简写法)
```javascript
const proto = {
  foo: 'hello'
};
const obj = {
  foo: 'world',
  find() {
    return super.foo;  // super.foo ===proto.foo   this.foo===obj.foo
  }
};
Object.setPrototypeOf(obj, proto);
obj.find() //hello

const obj = {
  find: function () {
    return super.foo;
  }
}; //会报错，只能是对象方法的简写法，js引擎才能解析 
```
#### 对象的解构赋值
* 扩展运算符的解构赋值,只读取对象本身的所有可遍历的属性,不复制继承自原型对象上的属性
```javascript
let {x, y, ...newObj} = {x:1, y: 2, a: 3, b: 4};  //newObj === {a:3, b: 4}

const o = Object.create({ x: 1, y: 2 });
o.z = 3;  // o === {z:3, __proto__: {x: 1, y: 2}}
let { x, ...newObj } = o; // x===1, newObj === {z: 3}
let { y, z } = newObj; //y=== undefined,z === 3;
let newVersion = {
  ...previousVersion,
  name: 'New Name' // Override the name property
};
let newVersion = {
  name: 'default Name' // 设置默认属性
  ...previousVersion,
};
```


### 对象的新增方法
#### Object.is()
* 比较两个值是否相等，基本与=== 一致，除  
NaN ===NaN (false)  +0 === -0(true)  Object.is(+0, -0)(false)  Object.is(NaN, NaN) (true)
#### Object.assign()
* es5 内的Object.create(proto[, propertiesObject}) 对象创建的一种方式
* 浅拷贝
```javascript
class Point {
  constructor(x, y) {
    Object.assign(this, {x, y}) //为对象添加属性
  }
}
Object.assign(Point.prototype, {
  areas(x, y) {
  },
  length(x, y) {

  } //为对象添加方法
}) //这里是为类Point添加方法，类的所有方法都为原型方法
function clone(origin) {
  //return Object.assign({}, origin);
  //return Object.assign(Object.create(Object.getPrototypeOf(origin)), origin);  // 先生成一个以origin原型为原型的对象，然后复制
  return Object.create(Object.getPrototypeOf(origin), Object.getOwnPropertyDescriptor(origin)) //一个取得原型对象，一个取得对象的属性描述符
}
function merge(target, ...source) {
  return Object.assign(target, ...source)
}
```
#### Object,getOwnPropertyDescriptors()
* es5 Object.getOwnPropertyDescriptor() 返回对象某个属性的可描述对象
* es2017 Object.getOwnPropertyDescriptors() 返回所有对象自身属性的可描述对象
* Object.assign() 总是拷贝一个属性的值，而不会拷贝它背后的赋值方法或取值方法，所以Object.assigin()无法正确拷贝get,set
#### ___proto__  ,Object.setPrototypeOf()  Object.getPrototypeOf()
* es6规定__proto__只有浏览器部署，其他环境不部署,所以尽量不要使用__proto__
* Object.getPrototypeOf() 读，Object.serProtoypeOf() 写, Object.craete()生成操作替代__proto__

#### Object.keys()  Object.values(), Object.entries()
* es5 引入 Object.keys()
* es2017 引入配套的Object.entries() , Object.values()
#### Object.fromEntries()
* 与Object.entries()相反，将键值对数组转为对象


### Class的基本语法
* es5 生成实例一般使用构造函数
```javascript
function Point(x, y) {
  this.x = x;
  this.y = y;
}
Point.prototype.toString = function () {
  return '(' + this.x + ', ' + this.y + ')';
};
var p = new Point(1, 2);//p.__proto__ === Point.prototype

function Point(x, y) {
  let obj = {}; 
  obj.x = x;
  obj.y=y; 
  return obj;
}
var r = new Point(1,2);  //这里也能生成一个新对象，但是只是执行Point函数返回的普通对象，并不是由构造函数生成，所以r.__proto__!==Point.prototype
```
* es6 为了更接近传统的面向对象语法，引入Class(类)这个概念，作为对象的模板，关键字class，定义类
```javascript
class Point {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
  toString() {
    return '(' + this.x + ', ' + this.y + ')';
  }
}
// 等同于 Point.prototype = { constructor() {},  toString(){}}
// typeof Point (function) 
// Point === Point.prototype.constructor(构造函数的prototype默认有两个属性，constructor指向构造函数本身)
```
* 实际上，类的所有方法都定义在类的prototype上,所以通过Object.assign(Ponit.prototype,{...})一次可以向类添加多个方法
* 通过在类内部定义的方法不可枚举, 而通过在外部添加的可枚举
```javascript
class Point {
  constructor(x, y) {}
  toString() {}
}
Object.assign(Point.prototype, {
 toString1() {}
})
Object.keys(Point.prototype)//["toString1"]
Object.getOwnPropertyNames(Point.prototype)// ["constructor", "toString", "toString1"]
```
#### constructor 方法
* constructor 方法是类的默认方法，通过new命令生成对象实例时，自动调用该方法，默认返回实例对象this，也可以指定返回其他对象，结果生成的对象不是类的实例
#### class表达式
* const MyName = class Me {}  // Me仅用于类内部使用，指代当前类，这个类的名字实际是MyName
* 可以写立即执行的class let p = new Point {...}(1, 2)
#### tips
* 类和模块内部 ，默认就是严格模式
* 类不存在变量提升（class ， let， const）
* 类某个方法加上*，就表示该方法是一个Generator函数
* this的指向，类内部如果含有this，默认指向类的实例。使用需小心，将方法赋值给变量后，再调用可能会改变this，导致读取不到属性，报错
```javascript
class Logger {
  printName(name = 'there') {
    this.print(`hello ${name}`)
  }
  print(text) {
    console.log(text);
  }
}

logger = new Logger();
printName = logger.printName;
printName() //此时函数内部this指向全局作用域，报错
class Logger {
  constructor() {
    this.printName = this.printName.bind(this); //或

  }
}
//在构造函数内，绑定printName的this
// 在构造函数内，使用箭头函数。这两种解决方式都会新增一个方法，而非改变了原型方法
```
#### 静态方法
* 定义在类的方法，都会被实例继承，加上static 关键字，则表示该方法不会被继承，而是直接通过类调用
* 静态方法内如果包含this，则this指向类本身，而不是实例
```javascript
class Foo {
  static bar() {
    console.log(this.name);  //this指向类Foo，this.name === 'Foo''
  }
  baz() {
    console.log(super.bar)；
  }
 bar() {
    console.log('world');
 }
}
console.dir(Foo) //static定义的静态方法，则Foo类上新增该方法，而baz则定义在Foo.prototype上
let foo = new Foo();
foo.baz() //world  可通过super指向当前对象(foo)的原型对象(foo.__proto__,也为Foo.prototype)
// Foo.baz()报错，Foo的原型链上没有baz，然而生成的实例，foo.__proto__ === Foo.prototype,存在foo的原型链上，foo可以调用
```
### 实例属性的新写法
* 实例属性可以定义在constructor() 方法的this上面
* 新增一种写法，定义在类的最顶层，可以一眼看出类有哪些实例属性
* 静态属性，老写法是Foo.name = 'cassie',新写法是在实例属性前加关键字static
```javascript
class Foo {
  static arg2 = "str";  //静态属性，不继承
  name = "cassie"; // 实例属性，不是原型属性
  age = 18;
  get arg1() { //get方法
    return this.name;
  }
  set arg1(name) {
    this.name = name;
  }
  static method1() {}  //静态方法，不继承
  method2() {} //所有的非静态方法都为原型方法
}
```
#### 私有属性和私有方法
* 一种是命名上区别，实际这种方式仍然可以调用
* 另一种是将私有方法移除模块，那么此方法对模块是不可见的
* 还有一种是通过Symbol值命名，一般情况无法获取到，但Reflect.ownKeys()仍可取到
* 有一种提案，私有属性通过属性前加#表示，私有方法用# 加方法表示，外部访问会报错
#### new.target 属性
* es6为 new命令引入new.target属性，该属性一般用于构造函数内，如果构造函数不是通过new调用，new.target会返回undefined
* 子类继承父类时，new.target返回子类，利用这个特点可以写出不能独立使用，必须继承后才能使用的类
```javascript
class Shape {
  constructor() {
    if (new.target === Shape){
      throw new Error('本类不能实例化')
    }
  }
}
class Rectangle extends Shape {
  constructor() {
    super();
  }
}
let x = new Shape();  //报错，Shape不能被实例化，只能被继承
let y = new Rectangle(); //正确
```

### class的继承
* es6通过关键字extends实现继承
* es5通过修改原型链实现继承
* 原型链继承和extends 实现继承并不生成完全相同的子类
* **extends实现的继承，子类的__proto__指向父类，而es5构造函数的__proto__指向Function.prototype**
```javascript
class Shape {
}
class Rectangle extends Shape {
  constructor() { super() }
}
let shape = new Shape();
let rectangle = new Rectangle();
// shape.__proto__ === Shape.prototype  rectangle.__proto__ ===Rectangle.prototype 普通的对象生成
// 因为类Rectangle继承自Shape,  es6的实现方式Rectangle.__proto__ === Shape


function Shape() {}
function Rectangle() {
  Shape.call(this)  //调用父类构造方法
}
Rectangle.prototype = new Shape(); //先将shape复制到Rectangle.prototype,这里只生成了__proto__,没有constructor属性
Rectangle.prototype.constructor = Rectangle; //原型的constructor指向构造函数。
Rectangle.prototype.add = function(){} //添加构造函数Rectangle自己的原型方法
let rectangle = new Rectangle(); //rectangle.__proto__ === Rectangle.prototype,
```
* es5的继承，先创建子类的this，然后将父类的方法添加到this上（Shape.call(this)）
* es6的继承，是先将父类的实例对象属性添加到this上（super()），然后子类的构造函数在修改this
#### Object.getPrototypeOf()
* es6 Object.getPrototypeOf(Rectangle) === Shape 判断一个类是否的hi另一个类的父类
* 只能是es6实现的继承，es5通过原型链方式实现的为false
* 只能是父子类，不能判断祖辈类
* es6实现的或者es5实现的Rectangle.prototype = new Shape(); instanceof和isPrototypeOf 检测都通过
#### super关键字
* 可以作为函数使用，代表父类构造函数 super() [Parent.prototype.constructor.call(this)]
* 也可以当对象使用，普通方法中指向父类的原型对象，静态方法中，指向父类
```javascript
class A {
  constructor() {
    this.x = 1;
  }

  static method() {
    console.log(this.x);
  }

  method3() {
    console.log(this.x);
  }
}

class B extends A {
  constructor() {
    super();  //A.prototype.constructor.call(this),super作为函数使用，只能用于子类的构造函数内
    console.log(this);
    this.x = 2;
    super.x = 5;  // 赋值的时候相当于this.x = 5
    console.log(super.x);  //取值的时候当当与A.prototype.x,所以为undefined
    console.log(this.x);
  }

  static method1() {
    console.log(super.x);  // super.x === A.x
    super.method(); // super 作为对象使用，在静态方法内，super === A,里面的this === B
  }

  method4() {
    this.x = 3;
    super.x = 4;
    console.log(super.x);
    console.log(this.x);
    super.method3(); //super 作为对象使用，在普通方法内， super === A.prototype, 里面的this === b;
  }
}
```
#### 类的prototype和__proto__属性
* es5浏览器实现中，每一个对象都有__proto__,指向对应的构造函数的prototype
* es6 中，class作为构造函数的语法糖，同时又prototype和__proto__属性，同时存在两条继承链
* Child.__proto__ === Parent
* Child.prototype.__proto__ === Parent.prototype
#### 原生构造函数的继承
* Boolean()  Number()  String()  Array()  Function()  Object() Date()  Error() RegExp()
* es5 原生构造函数无法继承，因为原生构造函数的this无法绑定，拿不到内部属性
* es6 使用关键字extends可以继承原生构造函数
#### Mixin模式的实现
* Mixin指多个对象合成一个对象，新对象具有各个组成成员的接口
* 最简单实现就是将其他对象复制到目标对象,但其不会拷贝原型属性


### Symbol
* 原始数据类型 Boolean  Number String Object undefined null Symbol
* es6为了保证属性的名字独一无二，引入了Symbol
* Symbol通过Symbol函数生成，保证了独一无二
* Symbol函数可以传入字符串作为参数，只是表示对当前Symbol值的描述，描述相同，返回值也是不相等的
* Symbol值不能与其他值进行运算
* Symbol值只能转为布尔值
* Symbol的一个实用场景，作为一个常量的值，这个常量的值没有实际意义，只是代表这个常量独一无二，来做判断
* Symbol作为属性名，可以使用Object.getOwnPropertySymbols()取得该对象的所有Symbol属性
* Reflect.ownKeys()可以返回所有键名
* 一般方法无法取到Symbol,我们可以用它来定义一些只希望用于内部的属性
* Symbol.for()  为Symbol值登记全局名字，供查找
* Symbol.keyFor()  返回已登记的Symbol类型值的key
#### 模块的Singleton模式
* Singleton模式指的是调用一个类，任何时候都是返回的同一个实例
* 一般处理方式是将这个实例对象放到顶层对象下，在找不到该实例时才new一个新的实例，但是这个实例随处都可被修改，导致脚本无效
* 我们可以使用Symbol.for()，在global下同样可取到改写，但是不会被无意中覆盖
#### 内置的Symbol值
* 除了定义自己的Symbol值，es6提供了11个内置的Symbol值，指向语言内部使用的方法
* Symbol.hasInstance  
* Symbol.isConcatSpreadable
* Symbol.species
* Symbol.match  str.match()时调用
* Symbol.replace  str.replace()时调用
* Symbol.search
* Symbol.split
* Symbol.iterator
* Symbol.toPrimitive
* Symbol.toStringTag
* Symbol.unscopables
```javavascript
a instanceof A //instanceof 运算符，相当于调用函数A[Symbol.hasInstance](a)  A.__proto__[Symbol.hasInstance]
let c = [1, 2] //控制数组concat时是否展开，原型链上没有Symbol.isConcatSpreadable属性，为undefined，默认展开，修改为false后不展开
class MyArray extends Array {  //默认情况下，子类MyArray[Symbol.species] === MyArray,修改这个get属性，可以控制创建衍生对象时的构造函数 
  static get [Symbol.species]() { return this; } //默认情况下的设置
  static get [Symbol.species]() { return Array; } //map，filter返回的对象就是调用构造函数Array创建的对象。
}
```

### Set
* es6新增数据结构set，它成员的值唯一
* Set判断唯一性，根据Object.is()返回的结果判断,但是+0， -0， 0视为相同
#### Set实例的属性和方法
* 属性包括Set.prototype.constructor === Set  Set.prototype.size
* Set实例方法包括操作方法和遍历方法(Set是无序的，所以没有任何和位置相关的操作)
* 操作方法：add(value)  delete(value)  has(value)  clear()
* 遍历方法：keys()  values() entries() forEach()
* Array.from(new Set()) 可以将set结构转为数组
* Set可以很容易实现并集，交集，差集
```javascript
let a = new Set([1, 2, 3]);
let b = new Set([2, 3, 4]);
//并集1，2，3，4
//交集 2，3
//差集a与b的差集1,b与a的差集4

let c = new Set([...a, ...b]);
let d = new Set([...a].filter(x => b.has(x)));
let e = new Set([...a].filter(x => !b.has(x)));
```
#### WeakSet
* WeakSet 的成员只能是对象
* WeakSet中对象都是弱引用，不计入垃圾回收机制依赖的引用计数，所以成员可能随时会消失，所以WeakSet适合临时存放一组对象
* WeakSet不可遍历
* WeakSet 的一个用处，是储存 DOM 节点，而不用担心这些节点从文档移除时，会引发内存泄漏。
```jacascript
const foos = new WeakSet();
class Foo {
  constructor() {
    this.name = 'cassie';
    foos.add(this)
  }
  method() {
    if (!foos.has(this)) {
      throw new TypeError('只能在Foo实例上调用');
    }
  }
}
let foo1 = new Foo();
let foo2 = new Foo();

foo1.method();
foo1.method.call(null);  //这里会报错，因为非实例对象不存在于foos中，删除了实例，也不用考虑foos
```
###Map
* 对象，本质上也是键值对的结合，但是只能用字符串作为键
* es6提供了Map数据结构，也是键值对的结合，只是键可以是各种类型的集合
* map实例的属性 size 
* map实例的操作方法 set get has delete clear
* 遍历方法 keys() values() entries() forEach()
* map的遍历顺序就是插入的顺序
* 转为数组，使用数组的map和filter方法，可以实现Map的遍历和过滤
#### WeakMap
* WeakMap只接受对象作为键名
* WeakMap的应用场景是键所对应的对象，可能将来会消失，这个结构有助于防止内存泄漏
* WeakMap的另一个用处是部署私有属性


### Proxy
* es6新增 Proxy用于修改某些操作的默认行为
* Proxy可以理解为，提供一种机制，可以对外界的访问进行过滤和改写
* es6原生提供了Proxy构造函数，用来生成Proxy实例 var proxy = new Proxy(target, handler)
* handler 参数配置，决定拦截操作，没有拦截的情况使用原对象操作
```javascript
var handler = {
  get: function(target, name) {
    if (name === 'prototype') {
      return Object.prototype;
    }
    return 'Hello, ' + name;
  },

  apply: function(target, thisBinding, args) {
    return args[0];
  },

  construct: function(target, args) {
    return {value: args[1]};
  }
};

var fproxy = new Proxy(function(x, y) {
  return x + y;
}, handler);
//fproxy = { [[handler]], [[target]], [[isRevoked]] }

fproxy(1, 2) // 1
new fproxy(1, 2) // {value: 2}
fproxy.prototype === Object.prototype // true
fproxy.foo === "Hello, foo" // true
```
* get 拦截属性的读取
```javascript
let proto = new Proxy({}, {
  get(target, propertyKey, receiver) {
    console.log('GET ' + propertyKey);
    return target[propertyKey];
  }
});

let obj = Object.create(proto);
obj.foo   // GET foo; __proto__ 是一个Proxy实例
obj.foo = "haha";
obj.foo  //haha, 在obj上能获取到该值，还未到原型链上取值

// proto就是一个proxy实例
proto.foo1 = "haha";  //foo1被设置在[[target]]下
proto.foo1; // 会被get拦截
```
* set 拦截属性的设置
* has 拦截key in obj的操作
* deleteProperty  拦截delete obj的操作
* ownKeys  拦截能够获取到key值的操作
* getOwnPropertyDeacriptor
* defineProperty
* preventExtensions 阻止扩展
* getPropertyof
* isExtensible
* setPrototypeOf
* apply 拦截Proxy实例作为函数调用的操作
* construct 拦截Proxy实例作为构造函数的操作
#### Proxy.revocable()
* Proxy.revocable方法返回一个可取消的Proxy实例
```javascript
let { proxy, revoke } = Proxy.revocable({}, {});  proxy下的[[isRevoked]]变为true
revoke();
proxy.foo  //TypeError: Revoked
```
#### this问题
* 在Proxy代理的情况下，目标对象内部的this关键字会指向Proxy代理
* new Proxy(target, handler)实际上就是将target赋值到[[Target]]下
* 一般操作下proxy.arg就会找到targrt.arg,不会出错，但是如果以this作为参数去取map的值，this是不同的，这种情况下会报错
#### 实例
* Proxy的get可以拦截目标对象的任意属性，所以不用为每种数据写一个适配方法，只需要一个Proxy拦截

### Reflect
* es6新增，用于操作对象提供的新的api
* 将一些明显用于语言内部的方法放到Reflect对象上，现阶段，有些方法同时存在Object，Reflect对象上
* 修改一些Object方法的返回结果，使其变得更合理
```javascript
try {
  Object.defineProperty(target, key, descriptor);
} catch (e) {

}

if (Reflect.defineProperty(target, key, descriptor)) {
  //success
} else {
  // failure
}
//明显新写法更优，老写法如果没用try...catch报错会导致程序终止
```
* 让Object操作都变成函数行为，而不是命令式
```javascript
'assign' in Object  // 老写法
Reflect.has(Object, 'assign')  //新写法
```
* Reflect对象的方法可以和Proxy对象的方法对应，Proxy对象的方法，Reflect对象上也存在,当我们使用proxy修改了对象的行为，总可以使用Reflect.get(target, name)获取到默认行为
* 这个可以用来在保留默认行为的情况下，部署额外功能
* Reflect.get(target, name, receiver)   Reflect.set(target, name, value, receiver)
```javascript
const obj = {
  foo: 1,
  get foo1() {
    return this.foo;
  },
  set foo1(value) {
    this.foo = value;
  }
}
const handler = {
  get(target, name, receiver) {
    console.log(this,target, name, receiver);
    Reflect.set(target, 'foo1', 2)  // ovj.foo = 2
    return target.name;
  }
}
const p = new Proxy(obj, handler);
Reflect.get(obj, 'foo', p);  //1, obj.foo,虽然this === p,但是并没有用到
Reflect.get(obj, 'foo1', p)//  obj.foo1 return p.foo, p.foo触发handler， return obj.foo === 2
Reflect.get(p, 'foo') //p.foo触发handler， return p.foo,2

//Proxy和Reflect里面的参数receiver，Proxy里指代proxy实例，Reflect用于改变this
// 注意在Proxy中使用receiver一定要慎重，否则有可能造成死循环，例如如果return target.name修改为recevicer.name, get拦截会不断调用
```
* Reflect.construct(A, [...args])  等同于new A(...args),可以用来创建实例
* Reflect.apply  可以简化给一个函数绑定 this对象并执行的操作，更容易理解
```javascript
Math.max.apply(null, arr);
Object.prototype.toString.apply(arr)
Function.prototype.call.apply(Math.max, null, arr);
// 旧写法 fn.apply(this, args);
// 如果fn部署了自己的apply方法，则需要使用Function.prototype.apply方法，即Function.prototype.apply.call(fn, this, args);
Reflect.apply(fn, this, args); 
//新写法就是调用默认的apply，所以等价于Function.prototype.apply.call()
```
### 使用Proxy实现观察者模式
* 观察者模式指的时函数自动观察数据对象，一旦对象变化，函数就会自动执行
* 观察者模式核心点：1.将普通对象生成观察这对象。2.添加观察者函数
```javascript
//实现
const handler = {
  set(target, prop, value, receiver) {
    const result = Reflect.set(target, prop, value, receiver);
    for (let fn of observeSet) {
      fn();
    }
    return result;
  }
}
const observeSet = new Set();
const observable = obj => new Proxy(obj, handler);
const observe = fn => observeSet.add(fn);
//使用
const obj = {
  name: 'cassie',
}
let observableObj = observable(obj);
observe(function(){ console.log('ok1') });
observe(function(){ console.log('ok2') });
observableObj.name = 'my';  //ok1, ok2,发布成功
```


### Promise
* Promise是一种异步编程的解决方案，最早由社区实现，es6统一了写法，原生提供Promise对象
* 因为Promise是es6新API（包括Reflect，Proxy，Symbol，Set， Map，Generator，Iterator等），所以为了支持这些新API，需要babel-polyfill作为垫片.
* es6-promise只为Promise提供垫片
* Promise就是一个容器，里面保存着未来才会结束的事件
* Promise是一个对象，提供了统一的api，各种异步操作都可以用同样的方式进行处理
* Promise对象的状态只由异步操作的结果决定，其他手段无法改变
* Promise的状态一旦改变，就不会再变，任何时候都可以得到这个结果
* Promise的缺点，无法取消Promise，一旦创建会立即执行，如果不设置回调，Promise内部的错误不会反应到外部，处于pending状态时，只知道在进行中，不清楚具体是刚刚开始还是即将完成
* 如果某件事不断反复的发生，使用Stream模式比Promise更好
* resolve函数的参数，除正常值外，也可能是另一个promise实例，即resolve(promise1), 那么这时，promise2会等待promise1的状态完成，才会执行.then()
```javascript
let p1 = new Promise((resolve, reject) => {
  console.log('p1 start');
  setTimeout(() => resolve('11'), 3000);
})  //new Promise()时会立即执行，只是状态还是pending，等待resolve，reject改变状态  

let p2 = new Promise((resolve, reject) => {
  console.log('p2 start');
  setTimeout(() => resolve(p1), 1000);  //resolve一个promise，等待p1 resolved或rejected
})

p2.then(result => {
  console.log(result);  //11
})
```
* resolve,reject是在本轮事件循环的末尾执行，总是晚于同步任务，所以resolve和reject并不会终结Promise参数函数的执行。
* 一般来说，resolve，reject后的后续操作应放在then()后执行，所以一般加上return，return resolve()
#### Promise.prototyoe.then
* then方法返回的是一个新的Promise实例，可以使用链式方法， 前一个方法return的值就是后一个方法的参数
* .then()方法总是返回promsie实例，如果return 普通对象，会包装成Promsie.resolve(obj), 如果没有回调函数，就返回promise实例本身，
* .then() 回调内会在promsie回调内，抛出错误，则相当于reject(new Error())
* promsie.then().then().catch()  catch内会捕获promsie回调内的错误和reject()，then内的错误和reject()
#### Promsise.prototype.catch
* .catch()是.then(null, rejection)的别名
* .catch() 会捕获前面所有.then()和promsie回调内的错误和reject
#### Promise.prototype.finally()
* es2018引入.finally()方法  babel-polyfill可以转码
* 不论promise的最后状态是什么都会执行
#### Promise.all()
* 用于将多个promise实例包装成新的Promise实例，接受数组作为参数
* const p = Promise.all([p1, p2, p3]) //p1,p2,p3如果不是Promise实例，会调用Promise.resolve()将其转为promise实例
* p1,p2,p3都resolved，此时p才resolved，此时p1,p2,p3的返回值组成数组作为p回调的参数
* p1,p2,p3其中一个reject，p马上reject，此时第一个reject的promise的返回值作为p的参数
* 如果p1,p2,p3自己定义了catch，如果p1发生了错误，实际上p1 = new Promsie().then().catch()到catch里，然后返回一个新的promise，状态时resolved,
```javascript
const p1 = new Promise((resolve, reject) => {
  resolve('hello');
})
.then(result => result)
.catch(e => e);

const p2 = new Promise((resolve, reject) => {
  throw new Error('报错了');
})
.then(result => result)
.catch(e => e);  //如果promsie没有自己catch reject，则p2状态为reject，当catch了后，promise实际上return e ,相当于 resolve(e) ,p2状态为resolved
Promise.all([p1, p2])
.then(result => console.log(result))
.catch(e => console.log(e));
// ["hello", Error: 报错了]
```
```javascript
// 在获取数据上的应用
let promises = ['/url1', 'url2', 'url3'].map((val) => {
  return getData(val);  // 生成一个promise实例数组
})

Promise.all(promises)
  .then((result) => {
    result.forEach(() => {});  
    // 如果promises没有catch，则必须全部获取到数据才会到then
    // 如果promsies，catch了数据，则一定会到then，可以根据结果渲染需要的数据
  })
  .catch((error) => {
    console.log(error);
  })
```
#### Promise.race()
* 将多个promise实例包装为一个新的promise实例
* 其中一个实例状态发生改变，则p的状态就跟着改变