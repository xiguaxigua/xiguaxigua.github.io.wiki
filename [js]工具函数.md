### 获取图片大小

```js
export const getImageFileSize = url => {
  if (!url) return Promise.reject()
  return new Promise((resolve, reject) => {
    const xhr = new window.XMLHttpRequest()
    xhr.open('HEAD', url, true)
    xhr.onload = () => {
      if (xhr.status >= 200 && xhr.status < 400) {
        resolve(xhr.getResponseHeader('Content-Length'))
      } else {
        reject(xhr)
      }
    }
    xhr.onerror = () => {
      reject(xhr)
    }
    xhr.send(null)
  })
}
```

### 交换数组中两个元素的位置

```js
export const swapArray = (arr, source, target) => {
  arr[source] = arr.splice(target, 1, arr[source])[0]
  return arr
}
```

### 扁平结构数据转树状结构

```js
/**
 * 将数组类型数据转化成树状结构数据
 * @param {array} source 原始数组
 * @param {array} propList 节点顺序
 * @param {function} getChild 子节点对象生成函数，参数为 { parentKey, childTitle, child, loopIndex }
 * @param {object} sortList 用于排序的列表
 */
export function array2tree (source, propList, getChild, sortList) {
  if (!getChild) getChild = (p, s) => ({ key: `${p}${p && '-'}${s}` })
  let result = [{ title: '__tempArray', children: [], tempChildren: source }]

  function getOperateArray (target) {
    const result = []
    target &&
      target.forEach(item => {
        result.push(item.tempChildren ? item : getOperateArray(item.children))
      })
    return result
  }

  function loopTemp (target, propName, loopIndex) {
    let tempArr = flattenDeep(getOperateArray(target))
    tempArr.forEach(item => {
      if (item.tempChildren) {
        item.tempChildren.forEach(tempItem => {
          const targetTreeNode = item.children.filter(
            child => tempItem[propName] === child.title
          )
          if (targetTreeNode.length) {
            targetTreeNode[0].tempChildren.push(tempItem)
          } else {
            item.children.push(
              Object.assign(
                {
                  title: tempItem[propName],
                  children: [],
                  tempChildren: [tempItem]
                },
                getChild({
                  parentKey: item.key || '',
                  childTitle: tempItem[propName],
                  child: tempItem,
                  loopIndex: loopIndex
                })
              )
            )
          }
        })
        if (item.children && sortList) {
          item.children.sort(
            (a, b) =>
              sortList[propName].indexOf(a.title) -
              sortList[propName].indexOf(b.title)
          )
        }
        delete item.tempChildren
      }
    })
    return target
  }

  propList.forEach((propName, loopIndex) => {
    result = loopTemp(result, propName, loopIndex)
  })

  return result[0].children
}
```