## Params
* modelValue: string | number | undefined
* label?: string
* placeholder?: string
* hint?: string
* error?: string
* disabled?: boolean
* type?: UIInputType
```
export type UIInputType = "text" | "email" | "password" | "search" | "date" | "tel" | "number"
```
## Default Params
* type: 'text'
## Usage
```
<base-input v-model="password" type="password" label="*Enter password" autocomplete="current-password" />
```