# CPermissionClone.vue

## File Metadata
- **Path**: `client/web/admin/src/components/Permissions/CPermissionClone.vue`
- **Size**: 2,340 bytes
- **Language**: vue
- **Lines**: 105

## Source Code

```vue
<template>
  <div
    class="d-inline-block"
  >
    <b-button
      data-test-id="button-clone"
      variant="light"
      class="mr-2"
      @click="showModal = true"
    >
      {{ $t('ui.clone.label') }}
    </b-button>

    <b-modal
      v-model="showModal"
      data-test-id="modal-clone-permission"
      ok-variant="primary"
      cancel-variant="light"
      centered
      :title="$t('ui.clone.title')"
      :ok-title="$t('ui.clone.clone')"
      :ok-disabled="!selectedRoles.length || processingRoles || processingSubmit"
      @ok="clonePermissions()"
    >
      <b-form-group
        :description="$t('ui.clone.description')"
        class="mb-0"
      >
        <c-input-select
          v-model="selectedRoles"
          data-test-id="select-role-list"
          label="name"
          :options="roles"
          :get-option-key="getOptionKey"
          :reduce="role => role.roleID"
          :loading="processingRoles"
          multiple
          :placeholder="$t('ui.clone.pick-role')"
        />
      </b-form-group>
    </b-modal>
  </div>
</template>

<script>
export default {
  i18nOptions: {
    namespaces: 'permissions',
  },

  props: {
    roleId: {
      type: String,
      required: false,
      default: undefined,
    },
  },

  data () {
    return {
      showModal: false,

      roles: [],
      selectedRoles: [],

      processingSubmit: false,
      processingRoles: false,
    }
  },

  mounted () {
    this.processingRoles = true

    this.$SystemAPI.roleList()
      .then(({ set: roles = [] }) => {
        this.roles = roles
      })
      .catch(this.toastErrorHandler(this.$t('notification:role.fetch.error')))
      .finally(() => {
        this.processingRoles = false
      })
  },

  methods: {
    clonePermissions () {
      this.processingSubmit = true

      this.$SystemAPI.roleCloneRules({ roleID: this.roleId, cloneToRoleID: this.selectedRoles })
        .then(() => {
          this.selectedRoles = []
          this.toastSuccess(this.$t('notification:permissions.clone.success'))
        })
        .catch(this.toastErrorHandler(this.$t('notification:permissions.clone.error')))
        .finally(() => {
          this.processingSubmit = false
          this.showModal = false
        })
    },

    getOptionKey ({ roleID }) {
      return roleID
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 105 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

