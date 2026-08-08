## Import
```ts
import { MukEmptyState } from 'modular-ui-kit-vue'
```

## Props
* title?: string, default: "No data available"
* description?: string, default: 'There is nothing to display here at the moment. Please try refreshing the page'
* variant?: UIEmptyStateVariant, default: 'secondary'

### Slots

```<slot name="action"></slot>```

## Types

* UIEmptyStateVariant = 'secondary' | 'primary'


## Usage
```vue
 <empty-state variant="primary"></empty-state>
```
```vue
<empty-state class="section__item">
 <template #action>
  <muk-button @click="handleRetry" variant="ghost">Try again</base-button>
  </template>
</empty-state>
```