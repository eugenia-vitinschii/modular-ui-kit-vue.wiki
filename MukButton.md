## Import

```
import { MukButton} from 'modular-ui-kit-vue'
```

## Props

* variant?: UIButtonVariant, default: "primary";
* size?: UISize, default: "lg";
* type?: UIButtonType, default: "button";
* loading?: boolean, default: false;
* disabled?: boolean, default: false;

## Types

* UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
* UIButtonVariant = UIVariant | 'ghost'
* UISize = 'sm' | 'md' | 'lg'
* UIButtonType = "button" | "submit" | "reset"

## Usage
```vue
 <muk-button :variant="'secondary'" @click="handleRegister">register</muk-button>
```
```js
const handleRegister = () => {
   router.push('/auth/register')
}
```

