# ExecWorkflow.vue

## File Metadata
- **Path**: `client/web/workflow/src/components/Configurator/ExecWorkflow.vue`
- **Size**: 1,507 bytes
- **Language**: vue
- **Lines**: 75

## Source Code

```vue
<script>
import Function from './Function'

export default {
  extends: Function,

  data () {
    return {
      showFunctionList: false,
      expressionResults: true,
      functionRef: 'exec-workflow',

      workflowOptions: [],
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
          ref: 'exec-workflow',
          kind: 'function',
          meta: {
            short: 'Execute a workflow',
          },
          parameters: [
            {
              name: 'workflow',
              types: [
                'ID',
                'Handle',
              ],
              required: true,
            },
            {
              name: 'scope',
              types: [
                'Vars',
              ],
              required: false,
            },
          ],
          results: [],
        },
      ]
    },

    searchWorkflows (query = '', loading) {
      loading(true)

      this.$AutomationAPI.workflowList({ query, subWorkflow: 2 })
        .then(({ set }) => {
          this.workflowOptions = set.map(m => Object.freeze(m))
        })
        .finally(() => {
          loading(false)
        })
    },

    getWorkflowLabel ({ workflowID, handle, meta = {} }) {
      return meta.name || handle || workflowID
    },

    getWorkflowKey ({ workflowID, handle }) {
      return handle || workflowID
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 75 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

