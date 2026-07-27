## Params
* title?: string
* description?: string
* variant?: UIEmptyStateVariant
```ts
export type UIEmptyStateVariant = 'secondary' | 'primary'
```

## Default Params
* variant: 'secondary',
* title: "No data available",
* description: 'There is nothing to display here at the moment. Please try refreshing the page'

## Usage
```vue
 <empty-state variant="primary" class="section__item"></empty-state>
```
```vue
<empty-state class="section__item">
 <template #action>
  <base-button @click="handleRetry" variant="ghost">Try again</base-button>
  </template>
</empty-state>
```