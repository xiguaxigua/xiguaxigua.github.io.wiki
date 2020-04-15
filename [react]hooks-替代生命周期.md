# componentDidMount

```js
React.useEffect(() => {
  console.log('componentDidMount');
}, []);
```

# componentDidUpdate

```js
const isFirstUpdate = React.useRef(true);
React.useEffect(() => {
  if (isFirstUpdate.current) {
    isFirstUpdate.current = false;
    return;
  }

  console.log('componentDidUpdate');
});
```

# componentWillUnmount

```js
React.useEffect(() => {
  return () => {
    console.log('componentWillUnmount');
  };
}, []);
```

# getDerivedStateFromProps

```js
function ScrollView({ row }) {
  let [isScrollingDown, setIsScrollingDown] = useState(false);
  let [prevRow, setPrevRow] = useState(null);

  if (row !== prevRow) {
    // Row changed since last render. Update isScrollingDown.
    setIsScrollingDown(prevRow !== null && row > prevRow);
    setPrevRow(row);
  }

  return `Scrolling down: ${isScrollingDown}`;
}
```