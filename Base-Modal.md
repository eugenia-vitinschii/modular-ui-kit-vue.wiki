## Params
* message: string
* variant: UIVariant
```
export type UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
```
* duration: number

## Default Params
* variant:'secondary'
* duration: 3000

## Usage
```
const { addToast } = useToast()

addToast('Something went wrong!, 'danger', 3000)

```