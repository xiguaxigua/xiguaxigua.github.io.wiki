### undefined, function, symbol

- 作为对象属性值时跳过对其的序列化
- 作为数组元素值是，将被序列化为 null
- 单独序列化时返回 undefined

### toJSON 函数

对于拥有 toJSON 函数的转化值，将返回该函数的返回值

### NaN 和 Infinity 格式的数值及 null 都会被当做 null

### 仅会序列化可枚举属性

### 无法直接处理循环引用