#JavaScript笔记

##严格模式

###目的

- 消除Javascript语法的一些不合理、不严谨之处，减少一些怪异行为;
- 消除代码运行的一些不安全之处，保证代码运行的安全；
- 提高编译器效率，增加运行速度；
- 为未来新版本的Javascript做好铺垫。

###增强的安全措施

- 禁止this关键字指向全局对象

```
function f(){
	return !this;
} 
// 返回false，因为"this"指向全局对象，"!this"就是false
function f(){ 
	"use strict";
	return !this;
} 
// 返回true，因为严格模式下，this的值为undefined，所以"!this"为true。
```

因此，使用构造函数时，如果忘了加new，this不再指向全局对象，而是报错。

```
function f(){
	"use strict";
	this.a = 1;
};
f();// 报错，this未定义
```

- 禁止在函数内部遍历调用栈

```
function f1(){
	"use strict";
	f1.caller; // 报错
	f1.arguments; // 报错
}
f1();
```

###arguments对象的限制

- 不允许对arguments赋值
- arguments不再追踪参数的变化
- 禁止使用arguments.callee