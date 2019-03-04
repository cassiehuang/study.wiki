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

