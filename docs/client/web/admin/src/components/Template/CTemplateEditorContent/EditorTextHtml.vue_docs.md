# EditorTextHtml.vue

## File Metadata
- **Path**: `client/web/admin/src/components/Template/CTemplateEditorContent/EditorTextHtml.vue`
- **Size**: 542 bytes
- **Language**: vue
- **Lines**: 33

## Source Code

```vue
<template>
  <c-ace-editor
    v-model="template.template"
    data-test-id="template-html-editor"
    name="editor/html"
    lang="html"
    height="400px"
    show-line-numbers
    highlight-active-line
    show-print-margin
    :border="false"
  />
</template>

<script>
import { components } from '@cortezaproject/corteza-vue'

const { CAceEditor } = components

export default {
  components: {
    CAceEditor,
  },

  props: {
    template: {
      type: Object,
      required: true,
      default: () => ({}),
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 33 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

