## Import
```ts
import { MukInput } from 'modular-ui-kit-vue'
```
## Props

* modelValue: string | number | undefined
* label?: string
* placeholder?: string
* hint?: string
* error?: string
* disabled?: boolean
* type?: UIInputType, default: 'text'
* autocomplete?: string
* showPasswordToggle?: boolean, default: true

## Types

* UIInputType = "text" | "email" | "password" | "search" | "date" | "tel" | "number"

## Usage

```vue
<muk-input v-model="email" type="email" label="*Enter email" placeholder="example@email.com" autocomplete="email" />
```
```ts
const email = ref('')
```