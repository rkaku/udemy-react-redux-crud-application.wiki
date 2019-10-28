- Value
- Type
- Namespace

```ts
interface User {
  name: string
}

interface User {
  age: number
}
```

```ts
namespace Test {
  export interface Properties {
    name: string
  }
}


const properties: Test.Properties = {
  name: 'Taro'
}
```

| Declaration Type | Namespace | Type | Value |
| :--- | :---: | :---: | :---: |
| Namespace | x |  | x | 
| Class |  | x | x | 
| Enum |  | x | x | 
| Interface |  | x |  | 
| Tyep Alias |  | x |  | 
| Function |  |  | x | 
| Variable |  |  | x | 

```ts
interface Bounds {
  width: number
  height: number
  move(amount: string): string
}

interface Bounds {
  left: number
  top: number
  move(amount: number): string
}


const bounds: Bounds = {
  width: 0,
  height: 0,
  left: 0,
  top: 0,
  move(amount: string | number) => {
    return `${ amount }`
  }
}
```