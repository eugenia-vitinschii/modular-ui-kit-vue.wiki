## Import

```ts
import { MukSelect } from 'modular-ui-kit-vue'
```

## Params
* modelValue: string | number
* label?: string
* placeholder?: string
* options: Option[]
* error?: string
* hint?: string
* disabled?: boolean, default: false

## Types
```ts
type Option = {
   label: string
   value: string | number
}
```
## Usage

```vue
<muk-select v-model="selectedRole" :options="roleOptions" label="Choose role" placeholder="Select a role..." />
```

```ts
const selectedRole = ref('')

const roleOptions = [
  { label: 'Developer', value: 'developer' },
  { label: 'Designer', value: 'designer' },
  { label: 'Project Manager', value: 'pm' }
]
```
