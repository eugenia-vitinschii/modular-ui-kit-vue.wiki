## Params
* modelValue: boolean | string | number | null
* value: boolean | string | number
* label?: string
* name: string
* hint?: string
* error?: string
* disabled?: boolean

## Default Params
* disabled: false

## Usage
```
<base-radio v-model="selectedPlan" value="starter" name="billing-group" label="Starter Plan" hint="Free forever, includes 3 active projects" />
<base-radio v-model="selectedPlan" value="pro" name="billing-group" label="Pro Business" hint="$19/month, unlimited projects & team sharing" />
```