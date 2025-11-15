# index.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/index.vue`
- **Size**: 2,617 bytes
- **Language**: vue
- **Lines**: 128

## Source Code

```vue
<template>
  <b-tabs
    active-tab-class="tab-content h-auto overflow-auto"
    card
    lazy
  >
    <b-tab
      active
      :title="$t('general:label.general')"
    >
      <basic
        :namespace="namespace"
        :module="module"
        :field.sync="f"
      />
    </b-tab>

    <b-tab
      v-if="fieldComponent"
      :title="$t(`general:fieldKinds.${field.kind}.label`)"
    >
      <component
        :is="fieldComponent"
        :namespace="namespace"
        :module="module"
        :field.sync="f"
        :has-records="hasRecords"
      />
    </b-tab>

    <b-tab
      v-if="field.cap.multi"
      :disabled="!field.isMulti"
      :title="$t('label.multi')"
    >
      <multi
        :namespace="namespace"
        :field.sync="f"
      />
    </b-tab>

    <b-tab
      :title="$t('general:label.validation')"
    >
      <validation
        :namespace="namespace"
        :module="module"
        :field.sync="f"
      />
    </b-tab>

    <b-tab
      :title="$t('general:label.privacy')"
    >
      <data-privacy-settings
        v-if="connection"
        :resource="field"
        :connection="connection"
        :sensitivity-levels="sensitivityLevels"
        :max-level="maxLevelID"
        :translations="{
          sensitivity: {
            label: $t('privacy.sensitivity-level.label'),
            placeholder: $t('privacy.sensitivity-level.placeholder'),
          },
          usage: {
            label: $t('privacy.usage-disclosure.label'),
          },
        }"
      />
    </b-tab>
  </b-tabs>
</template>
<script>
import { NoID } from '@cortezaproject/corteza-js'
import base from './base'
import * as Configurators from './loader'
import multi from './multi'
import basic from './basic'
import validation from './validation'
import DataPrivacySettings from 'corteza-webapp-compose/src/components/Admin/Module/DataPrivacySettings'

export default {
  i18nOptions: {
    namespaces: 'field',
  },

  components: {
    ...Configurators,
    multi,
    basic,
    validation,
    DataPrivacySettings,
  },

  extends: base,

  props: {
    connection: {
      type: Object,
      required: true,
    },

    sensitivityLevels: {
      type: Array,
      default: () => [],
    },
  },

  computed: {
    fieldComponent () {
      // If field doesn't have a configurator, we show no field tab
      return Configurators[this.field.kind]
    },

    maxLevelID () {
      const { sensitivityLevelID = NoID } = this.module.config.privacy || {}
      return sensitivityLevelID
    },
  },
}
</script>

<style lang="scss" scoped>
.tab-content {
  max-height: 70vh;
}
</style>

```



## Overview

This is a vue file.

This file contains 128 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

