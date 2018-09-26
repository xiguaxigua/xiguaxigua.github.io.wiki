# defer 与 async

## <script src="script.js"></script>
浏览器立即加载并执行
## <script async src="script.js"></script>
并行进行加载和执行
## <script defer src="script.js"></script>
执行在所有元素解析完成，在 `DomContentLoaded` 事件触发前完成

![](https://dn-quietcoder.qbox.me/284aec5bb7f16b3ef4e7482110c5ddbb_articlex.jpeg)

# es module
```html
<script type="module">
  import { add } from './a.js'
  console.log(add(1, 2))  
</script>
```
```js
export function add (a, b) {
  return a + b
}
```
## 路径
```js
import {foo} from'https://jakearchibald.com/utils/bar.mjs';
import {foo} from'/utils/bar.mjs';
import {foo} from'./bar.mjs';
import {foo} from'../bar.mjs';
```
## 兼容
```html
<script type="module"src="module.mjs"></script>
<script nomodule src="fallback.js"></script>
```
## 特点
1. 加载形式类似于defer,先于 defer
2. 模块只执行一次
3. 遵循cors







