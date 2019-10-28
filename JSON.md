# tsconfig.json

```json
"resolveJsonModule": true

"esModuleInterop": true
```

```ts
interface Use {
  foo: string
  bar: number
  baz: boolean
}

type Users = User[]
```

```ts
import UsersJson from './sample.json'

type Users = typeof UsersJson
```