# Base Text Component

Polymorphic typography component that dynamically renders text as any HTML tag or Vue component (p, h1-h6, span, a, router-link) using Vue's <component :is="...">.

```
<component :is="as">
      <slot></slot>
   </component>
```
##  Params
* variant: color types 
```
export type UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
export type UITextVariant = UIVariant | 'muted'
```
* align
```
export type UITextAlign = 'left' | 'center' | 'right'
```
* as: tag

* type:basic classes (responsive)
```
export type UITextType = 'heading' | 'subheading' | 'body-text'
```
## Deafult params
* variant: 'secondary',
* align: 'left',
* as: 'p',
* type: 'body-text'

## Usage

```
<base-text as="h3" :type="'heading'">Custom Tags & Links (`as` prop) </base-text>
```
```
<base-text as="a" href="#" :type="'subheading'">This is a Subheading rendered as a link (a tag)</base-text>
```
```
<base-text>Rendered as default paragraph</base-text>
```
<img width="1098" height="279" alt="Снимок экрана 2026-07-27 в 16 33 41" src="https://github.com/user-attachments/assets/f3bbdfdc-eddb-4c77-9175-924c0806a784" />

