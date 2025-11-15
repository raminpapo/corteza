# resource-translations.js

## File Metadata
- **Path**: `client/web/one/src/mixins/resource-translations.js`
- **Size**: 657 bytes
- **Language**: javascript
- **Lines**: 33

## Source Code

```javascript
export default {
  computed: {
    currentLanguage () {
      return this.$i18n.i18next.language
    },
  },

  methods: {
    /**
     * Returns directionality of the page according to the language
     *  - Arabic (ar)
     *  - Hebrew (he)
     *  - Pashto (pa)
     *  - Persian (fa)
     *  - Urdu (ur)
     *  - Sindhi (sd)
     * @returns {string} rtl | ltr
     */
    textDirectionality (language = this.currentLanguage) {
      switch (language) {
        case 'ar':
        case 'he':
        case 'pa':
        case 'fa':
        case 'ur':
        case 'sd':
          return 'rtl'
        default:
          return 'ltr'
      }
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 33 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

