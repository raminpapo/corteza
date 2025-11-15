# Aggregate.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Datasources/Aggregate/Aggregate.vue`
- **Size**: 2,063 bytes
- **Language**: vue
- **Lines**: 111

## Source Code

```vue
<template>
  <c-form-table-wrapper
    :labels="{
      addButton: $t('general:label.add')
    }"
    @add-item="addColumn"
  >
    <b-table-simple
      v-if="columns.length"
      responsive
      borderless
      small
    >
      <b-thead>
        <b-tr>
          <b-th
            class="w-25"
          >
            {{ $t('datasources:name') }}
          </b-th>

          <b-th
            class="w-25"
          >
            {{ $t('datasources:label') }}
          </b-th>

          <b-th
            class="w-50"
          >
            {{ $t('datasources:expression') }}
          </b-th>
        </b-tr>
      </b-thead>

      <b-tbody>
        <b-tr
          v-for="(column, index) in columns"
          :key="index"
        >
          <b-td>
            <b-form-input
              v-model="column.name"
              :placeholder="$t('datasources:new.name')"
            />
          </b-td>

          <b-td>
            <b-form-input
              v-model="column.label"
              :placeholder="$t('datasources:new.label')"
            />
          </b-td>

          <b-td>
            <b-form-input
              v-model="column.def.raw"
              :placeholder="$t('datasources:expression')"
            />
          </b-td>

          <b-td class="align-middle">
            <c-input-confirm
              show-icon
              @confirmed="deleteColumn(index)"
            />
          </b-td>
        </b-tr>
      </b-tbody>
    </b-table-simple>
  </c-form-table-wrapper>
</template>

<script>
export default {
  props: {
    aggregate: {
      type: Array,
      required: true,
    },
  },

  computed: {
    columns: {
      get () {
        return this.aggregate || []
      },

      set (aggregate) {
        this.$emit('update:aggregate', aggregate)
      },
    },
  },

  methods: {
    addColumn () {
      this.columns.push({
        name: '',
        label: '',
        def: {
          raw: '',
        },
      })
    },

    deleteColumn (index) {
      this.columns.splice(index, 1)
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 111 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

