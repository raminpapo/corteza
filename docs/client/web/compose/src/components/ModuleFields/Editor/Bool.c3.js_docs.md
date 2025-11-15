# Bool.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Editor/Bool.c3.js`
- **Size**: 1,025 bytes
- **Language**: javascript
- **Lines**: 44

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Bool.vue'
import { compose } from '@cortezaproject/corteza-js'

// const namespace = ({
//   canCreateChart: true,
//   canCreateModule: true,
//   canCreatePage: true,
//   canDeleteNamespace: true,
//   canGrant: true,
//   canManageNamespace: true,
//   canUpdateNamespace: true,
//   createdAt: 'Fri Jul 30 2021 18:25:13 GMT+0300 (Eastern European Summer Time)',
//   deletedAt: undefined,
//   enabled: true,
//   // labels: Object (empty),
//   meta: {
//     iconID: '0',
//     logoID: '0',
//   },
//   name: 'CRM',
//   namespaceID: '242313184189546499',
//   slug: 'crm',
// })

const props = {
  // compose.Namespace
  namespace: new compose.Namespace(),
  // compose.Module
  module: new compose.Module(),
  // compose.ModuleField
  field: new compose.ModuleFieldBool({
    options: { trueLabel: 'foo' },
  }),
  // options
}

export default {
  name: 'Bool',
  group: ['ModuleFields', '/Configurator'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line
const namespace = ({
canCreateChart: true,
canCreateModule: true,
canCreatePage: true,
canDeleteNamespace: true,
canGrant: true,
canManageNamespace: true,
canUpdateNamespace: true,
createdAt: 'Fri Jul 30 2021 18:25:13 GMT+0300 (Eastern European Summer Time)',
deletedAt: undefined,
enabled: true,
labels: Object (empty),
meta: {
iconID: '0',
logoID: '0',
},
name: 'CRM',
namespaceID: '242313184189546499',
slug: 'crm',
})

This file contains 44 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

