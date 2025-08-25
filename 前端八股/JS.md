# JS

## 1. **数据类型和类型转换**

### 原始类型（Primitive）

- `Number`、`String`、`Boolean`
- `null`、`undefined`
- `Symbol`、`BigInt`

👉 **存储在栈内存，值不可变**。

### 引用类型（Reference）

- `Object`（包括 Array、Function、Date、RegExp、Map、Set 等）

👉 **存储在堆内存，变量存的是引用地址**。

### 类型转换

- **显式转换**：`Number()`、`String()`、`Boolean()`。
- **隐式转换**：常见在 `+`、`==`、if 判断中。

```
console.log(1 + '1');  // "11" （字符串拼接）
console.log(1 - '1');  // 0   （转数字）
console.log([] == ![]); // true ( [] -> 0, ![] -> false -> 0 )
```

📌 **面试常问**：`==` 和 `===` 的区别？
 👉 `==` 会进行类型转换，`===` 不会。

------

## 2. **原型与原型链、继承方式**

### 原型（prototype）

- 每个函数有 `prototype` 属性（构造函数专属）。
- 每个对象有 `__proto__` 属性，指向其构造函数的 `prototype`。

### 原型链

对象在访问属性时：

1. 先查自身。
2. 查 `__proto__`（构造函数原型）。
3. 一直向上，直到 `Object.prototype` → `null`。

### 继承方式

- **原型链继承**：子构造函数的原型 = 父构造函数实例。
- **构造函数继承**：在子构造函数中 `Parent.call(this)`。
- **组合继承**：原型链 + 构造函数（最常见）。
- **ES6 class 继承**：`class Child extends Parent {}`

------

## 3. **闭包、作用域、作用域链**

### 作用域

- **全局作用域**
- **函数作用域**（ES5 没有块级作用域）
- **块级作用域**（`let`、`const` 引入）

### 闭包（Closure）

函数能够记住其定义时的作用域，即使在外部被调用：

```
function outer() {
  let count = 0;
  return function inner() {
    count++;
    return count;
  }
}
const fn = outer();
console.log(fn()); // 1
console.log(fn()); // 2
```

📌 面试常问：**闭包的作用？**
 👉 数据私有化、缓存变量、工厂函数。

------

## 4. **this 指向**

- **普通函数**：谁调用指向谁（默认全局 → `window` / `undefined` 严格模式）。
- **箭头函数**：继承定义时的 `this`，不会被 `call/apply/bind` 改变。
- **事件绑定**：指向触发事件的元素。
- **构造函数**：`new` 出来的实例对象。

📌 **优先级**：`new` > `bind/call/apply` > 对象调用 > 默认绑定。

------

## 5. **ES6+ 新特性**

- `let`、`const`：块级作用域，const 不可重新赋值。
- 解构赋值、展开运算符：简化数据提取。
- 模板字符串：`${}` 插值。
- `Promise`、`async/await`：异步编程。
- 模块化：`export` / `import`。
- 新数据结构：`Map`、`Set`。
- 可选链 `?.`、空值合并 `??`。

------

## 6. **事件机制**

### 事件流：

- **捕获阶段**（由外到内）
- **目标阶段**
- **冒泡阶段**（由内到外）

```
element.addEventListener("click", handler, true); // 捕获
element.addEventListener("click", handler, false); // 冒泡
```

### 事件委托

利用冒泡，把事件绑定到父元素：

```
ul.addEventListener("click", e => {
  if (e.target.tagName === "LI") {
    console.log("点击了 li");
  }
});
```

------

## 7. **深拷贝 vs 浅拷贝**

- **浅拷贝**：只复制第一层，引用对象共享。

```
let obj = {a: 1, b: {c: 2}};
let shallow = {...obj}; 
```

- **深拷贝**：完全复制，不共享引用。

```
let deep = JSON.parse(JSON.stringify(obj)); // 局限：丢失函数/undefined/Symbol
```

👉 手写深拷贝需要递归。

------

## 8. **防抖与节流**

- **防抖（debounce）**：一段时间内只执行最后一次。
   应用：搜索框输入、resize 事件。

```
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  }
}
```

- **节流（throttle）**：固定时间间隔只执行一次。
   应用：滚动事件、按钮点击。

```
function throttle(fn, delay) {
  let last = 0;
  return function(...args) {
    let now = Date.now();
    if (now - last > delay) {
      fn.apply(this, args);
      last = now;
    }
  }
}
```

------

## 9. **执行上下文、调用栈、事件循环**

### 执行上下文

- **全局执行上下文**
- **函数执行上下文**
- **Eval 执行上下文**（极少用）

### 调用栈

函数调用时压栈，执行完弹栈。

### 事件循环（Event Loop）

- **宏任务（MacroTask）**：`setTimeout`、`setInterval`、script 整体。
- **微任务（MicroTask）**：`Promise.then`、`queueMicrotask`、`MutationObserver`。

👉 事件循环执行顺序：

1. 执行栈清空
2. 执行微任务
3. 执行下一个宏任务

------

## 10. **垃圾回收机制**

- **引用计数**：对象引用数为 0 时回收（缺陷：循环引用）。
- **标记清除**（现代浏览器）：从根对象出发，不可达的对象被清除。
- **分代回收**：新生代、老生代分区，提升效率

## 11. **常见手写题**

### 手写 `bind`

```
Function.prototype.myBind = function(context, ...args) {
  let fn = this;
  return function(...innerArgs) {
    return fn.apply(context, [...args, ...innerArgs]);
  }
}
```

### 手写 `new`

```
function myNew(fn, ...args) {
  let obj = Object.create(fn.prototype);
  let res = fn.apply(obj, args);
  return res instanceof Object ? res : obj;
}
```

### 手写 `Promise`

需要实现 `then`、状态 `pending/fulfilled/rejected`，比较复杂。

### 手写深拷贝

```
function deepClone(obj, map = new WeakMap()) {
  if (obj === null || typeof obj !== "object") return obj;
  if (map.has(obj)) return map.get(obj);
  
  let clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);
  
  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepClone(obj[key], map);
    }
  }
  return clone;
}
```

### 柯里化

```
function curry(fn, ...args) {
  return args.length >= fn.length
    ? fn(...args)
    : (...next) => curry(fn, ...args, ...next);
}
```