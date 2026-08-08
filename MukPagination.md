## Import
```ts
import { MukPagination } from 'modular-ui-kit-vue'
```

## Props
* page: number
* totalPages: number

## Emits
* @change=""
## Types

## Usage
```vue
 <muk-pagination :total-pages="13" :page="currentPage" @change="currentPage = $event" />
```
```ts
const currentPage = ref(2)
```