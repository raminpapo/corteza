# Index.vue

## File Metadata
- **Path**: `client/web/admin/src/views/Federation/Permissions/Index.vue`
- **Size**: 1,311 bytes
- **Language**: vue
- **Lines**: 66

## Source Code

```vue
<template>
  <b-container
    fluid
    class="d-flex flex-column h-100 pt-2 pb-3"
  >
    <c-content-header
      :title="$t('ui.title.federation')"
    />

    <c-permission-list
      :roles="sortedRoles"
      :all-roles="allRoles"
      :permissions="permissions"
      :role-permissions="rolePermissions"
      :can-grant="canGrant"
      :loaded="isLoaded"
      :processing="permission.processing"
      :success="permission.success"
      component="federation"
      class="flex-fill"
      @submit="onSubmit"
      @add="addRole"
      @hide="hideRole"
    />
  </b-container>
</template>

<script>
import permissionHelpers from 'corteza-webapp-admin/src/mixins/permissionHelpers'
import CPermissionList from 'corteza-webapp-admin/src/components/Permissions/CPermissionList'
import { mapGetters } from 'vuex'

export default {
  i18nOptions: {
    namespaces: 'permissions',
  },

  components: {
    CPermissionList,
  },

  mixins: [
    permissionHelpers,
  ],

  computed: {
    ...mapGetters({
      can: 'rbac/can',
    }),

    canGrant () {
      return this.can('federation/', 'grant')
    },
  },

  created () {
    /**
     * With this, we tell permissionHelpers mixin
     * what API it should use
     */
    this.api = this.$FederationAPI

    this.fetchPermissions()
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 66 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

