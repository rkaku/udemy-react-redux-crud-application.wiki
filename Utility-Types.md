# Readonly

```ts
type ReadonlyWrapUser = Readonly<User>


type ReadonlyWrapUser = {
  readonly name: string
  readonly age: number | null
  readonly gender: "male" | "female" | "other"
  readonly birthplace?: string | undefined
}
```

# Required

```ts
type RequiredWrapUser = Required<User>
```

# ReturnType\<T>

```ts
type X = ReturnType<() => string> //string

type Y = ReturnType<string> //Error!
```

```ts
type IncrementAction = ReturnType<typeof increment>

type Actions = IncrementAction | DecrementAction | SetCountAction


type Actions = {
  type: "LONG_PREFIX_INCREMENT"
} | {
  type: "LONG_PREFIX_DECREMENT"
} | {
  type: "LONG_PREFIX_SET_COUNT"
  payload: { amount: number }
}
```

```ts
type ReturnType<T> = {
  [K in keyof T]: T[K] extends (...args: any[]) => any ? ReturnType<T[K]> : never
}
```

# Unbox

```ts
type Unbox<T> = T extends { [K in keyof T]: infer U } ? U : never

type T = Unbox<{ a: 'A'; b: 'B'; c: 'C' }>


type T = 'A' | 'B' | 'C'
```

```ts
export type CreatorsToActions<T> = Unbox<Return<T>>
```