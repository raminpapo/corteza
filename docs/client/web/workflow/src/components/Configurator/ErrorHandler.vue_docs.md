# ErrorHandler.vue

## File Metadata
- **Path**: `client/web/workflow/src/components/Configurator/ErrorHandler.vue`
- **Size**: 987 bytes
- **Language**: vue
- **Lines**: 55

## Source Code

```vue
<script>
import Function from './Function'

export default {
  extends: Function,

  data () {
    return {
      showFunctionList: false,
      functionRef: 'error-handler',
    }
  },

  mounted () {
    if (!this.workflowOptions.length) {
      this.searchWorkflows('', () => {})
    }
  },

  methods: {
    async getFunctionTypes () {
      this.functions = [
        {
          ref: 'error-handler',
          kind: 'function',
          meta: {
            short: 'Handle error',
          },
          parameters: [],
          results: [
            {
              name: 'error',
              types: [
                'Any',
              ],
            },
            {
              name: 'errorMessage',
              types: [
                'String',
              ],
            },
            {
              name: 'errorStepID',
              types: [
                'Integer',
              ],
            },
          ],
        },
      ]
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 55 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

