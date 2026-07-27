## Params
* modelValue: string | undefined
* label?: string
* placeholder?: string
* error?: string
* hint?: string
* disabled?: boolean
* rows?: number

## Default Params
* rows: 6
* disabled: false

## Usage
```
<base-textarea v-model="orderComment" label="Order Comments" placeholder="Add special instructions for delivery..."
error="Comment length cannot exceed 150 characters." />
```
