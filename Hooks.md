```tsx
type Props = {
  children?: React.ReactNode
}

const Child = (props: Props) => (
  <div>{ props.children }</div>
)

const Parent = (props: Props & { childLabel: string }) => (
  <Child>
    { props.childLabel }
  </Child>
)
```

```tsx
const Child: React.FC = props => (
  <div>{ props.children }</div>
)

const Parent: React.FC<{ childLabel: string }> = props => (
  <Child>
   { props.childLabel }
  </Child>
)
```

```ts
const [count1, setCount1] = useState<number | null>(0)

const [count2, setCount2] = useState(0 as number | null)
```

```ts
const double = useMemo<number | null>(() => {
  if (count === null) return null
  return count * 2
}, [count])
```

```ts
const handleClick = useCallback(() => {
  setCount(prev => {
    if (prev === null) return 0
    return prev + 1
  })
}, [])
```

```ts
type Props = {
  handleClick: (event: React.MouseEvent<HTMLElement, MouseEvent>) => void
}
```

```tsx
const Component: React.FC<Props> = props => (
)
```

```tsx
const handleClick = useCallback(
  (event: React.MouseEvent<HTMLElement, MouseEvent>) => {
    event.persist()
    const { top, left } = event.currentTarget.getBoundingClientRect()
    update(prev => ({
      ...prev,
      clickedX: event.clientX - left,
      clickedY: event.clientY - top
    }))
  },[]
)
```

```tsx
const Component: React.FC = () => {
  const ref = useRef<null | HTMLDivElement>(null)

  return (<div ref={ ref }></div>)
}
```