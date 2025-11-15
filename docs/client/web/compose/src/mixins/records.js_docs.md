# records.js

## File Metadata
- **Path**: `client/web/compose/src/mixins/records.js`
- **Size**: 2,065 bytes
- **Language**: javascript
- **Lines**: 65

## Source Code

```javascript
export default {
  methods: {
    fetchRecords (namespaceID, fields = [], records = []) {
      if (records.length === 0 || fields.length === 0) {
        return
      }

      const moduleRecords = {}

      fields.filter(c => c.kind === 'Record').forEach(f => {
        const { moduleID } = f.options || {}
        if (!moduleRecords[moduleID]) {
          moduleRecords[moduleID] = new Set()
        }

        records.forEach(r => {
          let recordIDs = []

          if (f.isSystem) {
            recordIDs = [r[f.name]]
          } else {
            recordIDs = f.isMulti ? r.values[f.name] : [r.values[f.name]]
          }

          recordIDs.forEach(recordID => {
            if (!recordID) return
            moduleRecords[moduleID].add(recordID)
          })
        })
      })

      // Dispatch resolution per module
      return Promise.all(Object.entries(moduleRecords).map(([moduleID, recordIDs]) => {
        recordIDs = [...recordIDs]

        if (recordIDs.length) {
          return this.$store.dispatch('record/resolveRecords', { namespaceID, moduleID, recordIDs })
        }
      }))
    },

    isFieldEditable (field) {
      if (!field) return false

      const { canCreateRecord, canCreateOwnedRecord } = this.module || {}
      const { canManageOwnerOnRecord, canUpdateRecord } = this.record || {}
      const { name, canReadRecordValue, canUpdateRecordValue, isSystem, expressions = {} } = field || {}

      // If new record check canCreateRecord module permissions, otherwise check canUpdateRecord and only then canUpdateRecordValue
      if (this.isNew ? !canCreateRecord : !(canUpdateRecord && canReadRecordValue && canUpdateRecordValue)) return false

      if (isSystem) {
        // Make ownedBy field editable if correct permissions
        if (name === 'ownedBy') {
          // If created we check module permissions, otherwise the canManageOwnerOnRecord
          return this.isNew ? canCreateOwnedRecord : canManageOwnerOnRecord
        }

        return false
      }

      return !expressions.value
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 65 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

