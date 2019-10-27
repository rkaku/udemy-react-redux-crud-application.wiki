# Generics

```ts
interface Box<T = string extends string | number> {
  value: T
}


const box1: Box<string> = { value: 'test' }
const box2: Box<number> = { value: 10 }
```

```ts
function boxed<T extends string | boolean | null>(props: T) {
  return { value: props }
}

const boxed = <T>(props: T) => ({ value: props })


const box3 = boxed(false as boolean | null)
const box4 = boxed<string | null>(null)
```

```ts
interface Props {
  amount: number
}

function boxed<T extends Props>(props: T) {
  return { value: props.amount.toFixed(1) }
}
```

```ts
function pick<T, K extends keyof T>(props: T, key: K) {
  return props[key]
}
```

```ts
class Person<T extends string> {
  name: T
  constructor (name: T) {
    this.name = name
  }
}
```

```ts
interface PersonProps {
  name: string
  age: number
  gender: 'male' | 'female' | 'other'
}

class Person<T extends PersonProps> {
  name: T['name']
  age: T['age']
  gender: T['gender']

  constructor (props: T) {
    this.name = props.name
    this.age = props.age
    this.gender = props.gender
  }
}
```