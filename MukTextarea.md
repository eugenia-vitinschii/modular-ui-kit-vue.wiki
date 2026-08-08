## Import

```ts
import { MukTextarea } from 'modular-ui-kit-vue'
```
## Props
* modelValue: string | undefined
* label?: string
* placeholder?: string
* error?: string
* hint?: string
* disabled?: boolean, default: false
* rows?: number, default: 6

## Usage
```vue
<muk-textarea v-model="feedback" label="Your Feedback" placeholder="Write your comments here..." :rows="4" />
```
```ts
const feedback = ref('')
```
