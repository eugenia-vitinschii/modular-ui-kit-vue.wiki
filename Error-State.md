## Params
* title?: string
* description?: string

### Slots
```
<div class="error-state__action"> <slot name="action"></slot></div>
```

## Default Params
* title: "Oops! Something went wrong"
* description: 'Failed to fetch data. Please try again.'

## Usage
```vue
<div class="demo-info section__item" v-else-if="hasError" key="error">
 <error-state>
  <template #action>
    <base-button @click="handleRetry" variant="ghost">Try again</base-button>
  </template>
 </error-state>
</div>
```