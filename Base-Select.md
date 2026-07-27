## Params
* modelValue: string | number
* label?: string
* placeholder?: string
* options: Option[]
```
type Option = {
   label: string
   value: string | number
}
```
* error?: string
* hint?: string
* disabled?: boolean

## Default Params
* disabled: false

## Usage
```
 <base-select v-model="lockedWorkModel" :options="workModelOptions" placeholder="Select sity..."
 label="Preferred Work Model" hint="Work model cannot be changed for this role." disabled />
```
## Demo