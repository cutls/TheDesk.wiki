TheDesk builder has type declaration for TypeScript.

```ts
import build from './app/builder'
const options = {}
build(options)
```

Command line option can be also used for programmatic build.
For example, to add `onlyStore` option,
```ts
const options = {
     onlyStore: true
}
```