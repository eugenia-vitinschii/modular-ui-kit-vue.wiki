## Import

```ts
import {  MukChart } from 'modular-ui-kit-vue'
```

## Props
* title?: string
* loading?: boolean, default: false
* emptyText?: string, default: 'No data available',
* height?: string, default: '300px'
* type?: ChartType, default: 'bar'
* data: ChartData | null
* options?: ChartOptions


### Wrapper
* `.muk-chart__wrapper`

## Usage
```html
 <muk-chart type="bar" title="Monthly revenue ($)" :data="ChartData" :loading="isLoading" height="280px" />
```