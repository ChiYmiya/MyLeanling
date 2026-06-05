# js的异步函数async/await的浅显理解

## 基本定义

异步函数是由关键字async声明而成。内部一般使用promise方法调用。async function name();为隐式调用promise。

## promise

promise自身拥有三个状态，"pending"，"fulfilled//resolved"，"rejected"。由固有函数更新后。

### 固有函数

promise有两个固有回调函数resolve（已完成）和reject（已失败），他们归属于JavaScript引擎。

在两个函数调用完成后，返回promise状态。更新promise的状态，并且将状态结果固定。

### then方法

then方法在promise状态固定为resolved之后，会被触发。而promise在被构造时，即被执行

### 实例：

```js
let promise = new Promise(function(resolve, reject) {
  console.log('Promise');
  resolve();
});

promise.then(function() {
  console.log('resolved.');
});

console.log('Hi!');

// Promise
// Hi!
// resolved
```

上面代码中，Promise 新建后立即执行，所以首先输出的是`Promise`。然后，`then`方法指定的回调函数，将在当前脚本所有同步任务执行完才会执行，所以`resolved`最后输出。