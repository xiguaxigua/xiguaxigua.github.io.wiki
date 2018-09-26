# gc

## 引用计数
如果有零个引用指向它，该对象被认为是垃圾。
## 标记清除
任何 root 不能达到的，将被标记为垃圾。

# 常见的内存泄漏

## 全局变量
```js
function foo () {
  bar = "text"
}
```

### 解决方案：
1. 增加 'use strict'
2. 通过 eslint 等工具限制

## 定时器或回调
```js
var serverData = loadData();
setInterval(function() {
    var renderer = document.getElementById('renderer');
    if(renderer) renderer.innerHTML = JSON.stringify(serverData);
}, 5000);
```

### 解决方案
1. 在合适的时候清除定时器和事件监听

## 闭包
```js
function out() {
  const bigData = new Buffer(100);
  inner = function () {
    void bigData;
  }
}
```

### 解决方案
1. 在使用完闭包后清除闭包变量
