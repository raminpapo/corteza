# ExportConfiguration.vue

## File Metadata
- **Path**: `client/web/admin/src/components/User/CUserExportModal/ExportConfiguration.vue`
- **Size**: 1,413 bytes
- **Language**: vue
- **Lines**: 71

## Source Code

```vue
<template>
  <div>
    <b-form-group>
      <b-form-checkbox
        v-model="inclRoleMembership"
        data-test-id="checkbox-include-role-membership"
        :value="true"
        :unchecked-value="false"
      >
        {{ $t('export.inclRoleMembership') }}
      </b-form-checkbox>
    </b-form-group>

    <b-form-group
      :description="!inclRoleMembership
        ? $t('export.membershipRequiredLabel')
        : ''
      "
      class="mb-0"
    >
      <b-form-checkbox
        v-model="inclRoles"
        data-test-id="checkbox-include-roles"
        :value="true"
        :unchecked-value="false"
        :disabled="!inclRoleMembership"
      >
        {{ $t('export.inclRoles') }}
      </b-form-checkbox>
    </b-form-group>

    <div slot="footer">
      <b-button
        data-test-id="button-export"
        variant="primary"
        class="float-right"
        @click="nextStep"
      >
        {{ $t('export.export') }}
      </b-button>
    </div>
  </div>
</template>

<script>
export default {
  i18nOptions: {
    namespaces: 'system.users',
  },

  name: 'CUserExportConfiguration',

  data () {
    return {
      inclRoleMembership: false,
      inclRoles: false,
    }
  },

  methods: {
    nextStep () {
      const rtr = {
        inclRoleMembership: this.inclRoleMembership,
        inclRoles: this.inclRoles,
      }

      this.$emit('configured', rtr)
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 71 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

