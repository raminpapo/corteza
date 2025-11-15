# EditorTextPlain.vue

## File Metadata
- **Path**: `client/web/admin/src/components/Template/CTemplateEditorContent/EditorTextPlain.vue`
- **Size**: 513 bytes
- **Language**: vue
- **Lines**: 31

## Source Code

```vue
<template>
  <c-ace-editor
    v-model="template.template"
    data-test-id="template-plain-text-editor"
    name="editor/plain_text"
    lang="plain_text"
    height="400px"
    font-size="14px"
    show-line-numbers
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

This file contains 31 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

