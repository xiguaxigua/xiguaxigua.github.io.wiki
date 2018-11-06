# 重写setState方法
```js
componentWillUnmount(){
  this.setState = _ => { return; };
}
```

# 设置标识位
```js
componentWillMount() {
  this._isMounted = true
  fetch('网络请求').then(status, response)=>{
    if (this._isMounted) this.setState({ xxx })
  });
}
componentWillUnmount() {
  this._isMounted = false
}
```