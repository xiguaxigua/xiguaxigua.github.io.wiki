localStorage 本身存在一些问题：
- 存储大小受限，一般是 5M
- 域名级存储，key 覆盖时不容易被感知
- safari 隐身模式下无法使用

同时，localStorage 中只能存字符串，一般我们在使用的时候都会使用 `JSON.stringify/parse` 做一次转化，这又增加了一种可能的问题：
- JSON.stringify 处理循环引用的对象时会报错

综上，使用 localStorage 可以使用如下方式

```js
// key 统一定义，避免重复
const StorageKey = {
  FOO: 'FOO'
}
// ts: enum StorageKey { FOO = 'FOO' }

export function getStore (key) {
  try {
    return JSON.parse(window.localStorage.getItem(key))
  } catch (e) {}
}

export function setStore (key, value) {
  try {
    window.localStorage.setItem(key, JSON.stringify(value))
  } catch (e) {}
}

```

备注：
- 上面这种方式未从根本上解决循环引用的问题，只是吞掉了报错，如果需要解决的话，可以使用 [JSON.cycle](https://github.com/douglascrockford/JSON-js/blob/master/cycle.js) 来处理