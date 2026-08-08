## Import
```ts
import { MukSkeleton } from 'modular-ui-kit-vue'
```
## Props
* type?: UISkeletonType, default: 'text'
* width?: string | number
* height?: string | number
* shimmer?: boolean, default: true

## Types
* UISkeletonType = 'text' | 'circle' | 'rect'

## Usage
```vue
<muk-skeleton type="circle" width="50px" />
<muk-skeleton type="rect" width="130px" />
<muk-skeleton width="550px"/>
```