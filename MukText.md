## Import

```ts
import { MukText } from 'modular-ui-kit-vue'
```
Polymorphic typography component that dynamically renders text as any HTML tag or Vue component (p, h1-h6, span, a, router-link) using Vue's <component :is="...">.

```vue
<component :is="as"><slot></slot></component>
```
## Props
* variant?: UITextVariant, default: 'secondary'
* as?: string, default: 'p'
* type?: UITextType, default: 'muk-body-text'
* align?: UITextAlign, default: 'left'

## Types
* UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
* UITextVariant = UIVariant | 'muted'
* UITextType = 'muk-heading' | 'muk-subheading' | 'muk-body-text'
* UITextAlign = 'left' | 'center' | 'right'

## Usage
```vue
<muk-text align="center" variant="success">{{ description }}</muk-text>
<muk-text as="span" type="muk-subheading">Text</muk-text>
<muk-text as="h4" type="muk-heading">Text</muk-text>
```

