## Params
* open: boolean
* title?: string
* variant?: UIVariant
```
export type UIVariant = 'primary' | 'danger' | 'warning' | 'success' | 'secondary'
```

### Slots
```
 <div class="base-modal__content"> <slot name="content"></slot></div>
 <div class="base-modal__footer"><slot name="actions"></slot></div>
```

## Default Params
* variant: 'secondary'

## Usage
```
<template>
<base-modal v-model:open="isModalOpen" title="Delete Confirmation" variant="danger">
  <template #content>
   <base-text> Are you sure you want to delete all items? This action cannot be undone.</base-text>
   </template>
   <template #actions>
    <base-button variant="secondary" @click="handleCancel"> No, cancel</base-button>
     <base-button  variant="danger" @click="handleConfirm">Yes, delete</base-button>
    </template>
  </base-modal>
</template>