# np-queue
[![Build Status](https://www.travis-ci.org/ngtmuzi/np-queue.svg?branch=master)](https://www.travis-ci.org/ngtmuzi/np-queue)
[![Coverage Status](https://coveralls.io/repos/github/ngtmuzi/np-queue/badge.svg?branch=master)](https://coveralls.io/github/ngtmuzi/np-queue?branch=master)

np-queue是用于promise的队列，可以用来控制并发数和任务的暂停/恢复

## 安装

```
npm i np-queue
```

## 用法

```javascript
const q = new Queue();
const delay = (value) =>  
  new Promise(resolve => {
    setTimeout(() => resolve(value), 1000);  
  });

q.add(()=>delay(1)).then(console.log);
q.add(()=>delay(2)).then(console.log);

const delay_wrap = q.wrap(delay);

delay_wrap(3).then(console.log);
delay_wrap(4).then(console.log);
```
上面会间隔1秒依次输出1,2,3,4

## 接口

### new Queue({promiseLibrary,concurrency})

#### `promiseLibrary`
你可以指定队列使用的promise库，默认使用全局的 `global.Promise`

#### `concurrency`
限制该队列可同时运行的promise任务数量，默认是1（即顺序串行执行）

### queue.add(fn,\[key\])

#### `fn`
需要放在队列里的异步函数，它可以返回一个Promise对象或者其他东西，注意这个函数不会接收任何参数，所以你需要把任何需要的参数封在函数内部

#### `key`
指定任务的key，可以是除了`undefined`外的任意值，如果队列里已存在相同key则会返回一个失败的`Promise`

### queue.wrap(fn, \[thisArg\])
该方法返回一个本队列对于原函数`fn`的封装函数，会使用队列的并发数来限制原函数被执行的并发数
比如，你可以这样来快速定义一个串行执行的异步函数:

```javascript
const serial_fn = new Queue().wrap(fn);
```

在很多时候这是非常有用的

### queue.pause & queue.resume

暂停/恢复整个队列的运行，即阻止队列执行新的任务和阻止已完成的promise返回，直到queue.resume，要注意的是内部的fn过程是必然没办法控制的

## 测试
```
mocha
```