# 表格数据结构

## 基本结构
```js
{
  columns: ['a', 'b'],
  rows: [
    { a: 1, b: 2 },
    { a: 1, b: 2 }
  ],
  total: 100
}
```

## 复杂结构
```
{
  columns: [{ label: 'a名字', prop: 'a', [other props] }, { label: 'b名字', prop: 'b', [other props] }],
  rows: [
    { a: 1, b: 2 },
    { a: 1, b: 2 }
  ]
}
```

### columns 中属性：
- label: 表格中显示的文字
- prop: rows 中对对应的属性
- width: 宽度
- minWidth: 最小宽度
- align: 对齐方式 (left,center,right)
- header-align: 表头对齐方式
- type: 数值格式 ([numerify](https://daxigua.me/numerify/))
- fixed: 是否冻结
- sortable: 是否排序
- resizable: 是否可以 resize
- show-overflow-tooltip: 隐藏后显示tooltip

### 接口参数
- page: 页码
- rows: 条数
- sortItem: 排序字段
- sortType: 排序类型 (asc, desc)

# 图表数据结构

## 基本结构
```js
{
  columns: ['dim', 'metrics'],
  rows: [
    { dim: 1, metrics: 2 },
    { dim: 1, metrics: 2 }
  ]
}
```

## 复杂结构
```js
{
  columns: ['dim', 'metrics'],
  rows: [
    { dim: 1, metrics: 2 },
    { dim: 1, metrics: 2 }
  ],
  settings: {}
}
```

### settings 属性
- metricsTypes 数据格式 eg: { pageView: '0,0', rate: '0.[00]%' }
- labelMap 指标别名 eg: { pageView: '页面访问量', rate: '下单率' }
- axisSite 坐标轴配置




