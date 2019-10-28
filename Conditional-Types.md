```ts
interface Properties {
  name: string
  age: number
  flag: boolean
}

type IsType<T, U> = {
  [K in keyof T]: T[K] extends U ? true : false
}


type IsString = IsType<Properties, string>


type IsString = {
  name: true
  age: false
  flag: false
}
```

```ts
interface Properties {
  name: string
  age: number
  walk: () => void
  jump: () => Promise<void>
}

type Filter<T, U> = {
  [K in keyof T]: T[K] extends U ? K : never
}[keyof T]


type ReturnPromiseKeys = Filter<Properties, () => Promise<any>>


type ReturnPromiseKeys = "jump"
```

```ts
type ReturnPromiseKeys = Filter<Properties, () => Promise<any>>

type ReturnPromises = Pick<Properties, ReturnPromiseKeys<Properties>>


type ReturnPromises = {
  jump: () => Promise<void>
}
```

```ts
interface DeepNest {
  deep: { nest: { value: string } }
}

interface ShallowNest {
  shallow: { value: string }
}

interface Properties {
  deep: DeepNest
  shallow: ShallowNest
}
```

```ts
type Salvage<T extends DeepNest> = T['deep']['nest']['value']

type DeepDive<T> = {
  [K in keyof T]: T[K] extends DeepNest ? Salvage<T[K]> : never
}

type X = DeepDive<Properties> // type x = string
```

```ts
function greet() {
  return 'Hello!'
}

type Return<T> = T extends (..arg: any[]) => infer U ? U : never

type R = Return<typeof greet> // type R = string
```

```ts
function greet(name: string, age: number) {
  return `Hello! I'm ${ name }. ${ age } years old.`
}


type A1<T> = T extends (...arg: [infer U, ...any[]]) => any ? U : never

type A2<T> = T extends (...arg: [any, infer U, ...any[]]) => any ? U : never

type AA<T> = T extends (..arg: infer U) => any ? U : never


type Z = AA<typeof greet> // type Z = [string, number]
```

```ts
async function greet() {
  return 'Hello!'
}


type ResolveArg<T> = T extends () => Promise<infer U> ? U : never


type X = typeof greet // type X = () => Promise<string>

type Y = ResolveArg<typeof greet> // type Y = string
```