## Params
* variant?: UIButtonVariant
```
export type UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
export type UIButtonVariant = UIVariant | 'ghost'
```
* type?: UIButtonType
```
export type UIButtonType = "button" | "submit" | "reset"
```
* loading?: boolean
* disabled?: boolean
* size?: UISize
```
export type UISize = 'sm' | 'md' | 'lg'
```

## Default Params
* variant: "primary",
* type: "button",
* loading: false,
* size: "lg",
* disabled: false

## Usage
```
<base-icon-button @click="remove" :variant="toast.variant">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m256-200-56-56 224-224-224-224 56-56 224 224 224-224 56 56-224 224 224 224-56 56-224-224-224 224Z" />
</svg>
 </base-icon-button>
```
## Demo
