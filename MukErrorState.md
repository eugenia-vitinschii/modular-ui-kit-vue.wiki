## Import
```ts
import { MukErrorState } from 'modular-ui-kit-vue'
```

## Props
* title?: string, default: "Oops! Something went wrong",
* description?: string, default: 'Failed to fetch data. Please try again.'

### Slots

```<slot name="action"></slot>```

## Usage
```vue
<muk-error-state>
 <template #action>
  <muk-button @click="handleRetry" variant="ghost">Try again</muk-button>
 </template>
</muk-error-state>
```