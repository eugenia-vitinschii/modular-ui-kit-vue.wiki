## Import

```ts
import { MukIconButton} from 'modular-ui-kit-vue'
```

## Props

* ariaLabel?: string | number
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
 <muk-button variant="warning" @click="handleRegister"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M160-160q-33 0-56.5-23.5T80-240v-480q0-33 23.5-56.5T160-800h240l80 80h320q33 0 56.5 23.5T880-640v400q0 33-23.5 56.5T800-160H160Zm0-80h640v-400H447l-80-80H160v480Zm0 0v-480 480Z"/></svg></muk-button>
```

