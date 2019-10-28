# Array

```ts
const a1 = [0 as 0, 1 as 1]

const a1: (0 | 1)[]
```

```ts
const zero: 0 = 0
const one: 1 = 1
const a1 = [zero, one]

const a1: (0 | 1)[]
```

# Tuple

```ts
const t = [false, 1, '2'] as [boolean, number, string]
t.push(true)
```

# lib

```ts
let list = ['this', 'is', 'a', 'test']

let message = list.reduce((prev, current) => `${ prev } ${ current }`)

// This is a test
// prev: string, current: string
```

```ts
const list = [['this', 'is'], ['a', 'test']] // const list: string[][]

const flatten = list.flat() // const flatten: string[]