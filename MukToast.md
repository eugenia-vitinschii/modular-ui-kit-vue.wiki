## Import
```ts
import { MukToastContainer  } from 'modular-ui-kit-vue'
```
```vue
<muk-toast-container />
```
_[inside App.vue]_

## Props
* message: string,
* variant: UIVariant, default: 'secondary',
* duration: number, default: 3000

## Types
* UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'

## Usage
```ts
import { useMukToast } from 'modular-ui-kit-vue'
const { addToast } = useMukToast()

addToast("Failed to update the user", 'danger', 2000)
```
_[inside components]_