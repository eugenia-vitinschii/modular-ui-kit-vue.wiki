## Import
```ts
import { MukRadio } from 'modular-ui-kit-vue'

```
## Props
* modelValue: boolean | string | number | null
* value: boolean | string | number
* label?: string
* name: string
* hint?: string
* error?: string
* disabled?: boolean, default: false

## Usage
```vue
<muk-radio v-model="selectedPlan" value="starter" label="Starter Plan" />
<muk-radio v-model="selectedPlan" value="pro" label="Pro Plan"/>
```

```ts
const selectedPlan = ref('pro')
```