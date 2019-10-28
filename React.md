# Component

```ts
export type Row = {
  id: string
  generation: string
  answers: (number | null)[]
}

export type Rows = Row[]


export const rows: Rows = [
  {
    id: 'up20~un30',
    generation: '20~30',
    answers: [1, 2, 3, 4]
  }
]
```

```tsx
const Component: React.FC<Row> = props => (
  <tr>
    <th>{ props.generation }</th>
    { props.answers.map((answers, index) => (
      if (answer === nul) return <id key={ index }>{ '-' }</td>
      return <td key={ index }>{ `${ answer }` }</td>
    ))}
  </tr>
)

export default Component
```

```tsx
import { Rows } from '../data'
import TR from './tr'

type Props = {
  rows: Rows
}


const Component: React.FC<Props> = props => (
  <tbody>
    { props.rows.map(row => (
      <TR key={ row.is } { ...row } />
    ))}
  </tbody>
)
```

# Hooks