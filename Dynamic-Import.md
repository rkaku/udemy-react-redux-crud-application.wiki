```ts
import('./test').then(module => {
  const amount = module.value // const amount: 10
})


async function main() {
  const { value } = await(import('./test'))
  const amount = value // const amount: 10
}
```