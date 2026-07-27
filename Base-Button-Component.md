# Base Text Component

##  Params
* variant?: UIButtonVariant

```
export type UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
export type UIButtonVariant = UIVariant | 'ghost'

```
* size?: UISize
```
export type UISize = 'sm' | 'md' | 'lg'
```
* type?: UIButtonType
```
export type UIButtonType = "button" | "submit" | "reset"
```
* loading?: boolean
* disabled?: boolean

* ## Deafult params
* variant: "primary",
* type: "button",
* size: "lg",
* loading: false,
* disabled: false

## Usage
```
<base-button :variant="'secondary'" @click="handleRegister">register</base-button>
<base-button :type="'submit'" :loading="auth.isLoading" :disabled="auth.isLoading">login</base-button>
```

## Demo
<img width="1073" height="132" alt="Снимок экрана 2026-07-27 в 16 46 17" src="https://github.com/user-attachments/assets/3cc3e14a-0444-4988-b588-dc6add90402a" />
