## Import 
```ts
import { MukModal } from 'modular-ui-kit-vue'
```
_[inside components]_

## Props
* open: boolean
* title?: string
* variant?: UIVariant

## Emits
* @update:open, value:boolean

### Slots
* ```<slot name="content"></slot>```
* ```<slot name="actions"></slot>```

## Types
* UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'

## Usage
```vue
<muk-button @click="isModalOpen = true">Open Modal</muk-button>

<muk-modal v-model:open="isModalOpen" title="Confirm Action" variant="secondary">
  <template #content>
    <muk-text>Are you sure you want to proceed with this operation?</muk-text>
  </template>
  <template #actions>
   <muk-button variant="secondary" @click="isModalOpen = false">Cancel</muk-button>
   <muk-button variant="primary" @click="handleConfirm">Confirm</muk-button>
  </template>
</muk-modal>
```

```ts
const isModalOpen = ref(false)

const handleConfirm = () => {
  isModalOpen.value = false
}
```