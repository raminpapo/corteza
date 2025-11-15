# toast.js

## File Metadata
- **Path**: `client/web/compose/src/mixins/toast.js`
- **Size**: 1,590 bytes
- **Language**: javascript
- **Lines**: 57

## Source Code

```javascript
export default {
  methods: {
    toastSuccess (message, title = undefined) {
      if (title === undefined) {
        title = this.$t('notification:general.success')
      }

      this.toast(message, { title, variant: 'success' })
    },

    toastWarning (message, title = undefined) {
      if (title === undefined) {
        title = this.$t('notification:general.warning')
      }

      this.toast(message, { title, variant: 'warning' })
    },

    toastInfo (message, title = undefined) {
      if (title === undefined) {
        title = this.$t('notification:general.info')
      }

      this.toast(message, { title, variant: 'info' })
    },

    toastDanger (message, title = undefined) {
      if (title === undefined) {
        title = this.$t('notification:general.error')
      }

      this.toast(message, { title, variant: 'danger' })
    },

    toast (msg, opt = { variant: 'success' }) {
      this.$root.$bvToast.toast(msg, opt)
    },

    toastErrorHandler (opt) {
      if (typeof opt === 'string') {
        opt = { prefix: opt }
      }

      const { prefix, title } = opt

      return (err = {}) => {
        // only messages starting with 'notification:' or 'notification.' should be translated
        if (err.message && err.message.startsWith('notification')) {
          err.message = this.$t(`notification:${err.message.substring('notification.'.length)}`)
        }
        // all other messages should be shown as they are
        const msg = err.message ? `${prefix}: ${err.message}` : prefix
        this.toastDanger(msg, title)
      }
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 57 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

