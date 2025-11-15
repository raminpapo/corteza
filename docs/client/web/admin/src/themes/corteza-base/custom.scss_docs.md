# custom.scss

## File Metadata
- **Path**: `client/web/admin/src/themes/corteza-base/custom.scss`
- **Size**: 539 bytes
- **Language**: text
- **Lines**: 27

## Source Code

```text
// custom height for resource lists with buttons
.custom-resource-list-height {
  height: calc(100vh - 120px);
}

// custom height for resource lists without buttons
.custom-resource-list-height-no-buttons {
  height: calc(100vh - 105px);
}

.loading {
  display: inline-block;
}

.loading::after {
  display: inline-block;
  animation: ellipsis steps(1,end) 1s infinite;
  content: '';
}

@keyframes ellipsis {
  0%   { content: ''; }
  25%  { content: '.'; }
  50%  { content: '..'; }
  75%  { content: '...'; }
  100% { content: ''; }
}
```



## Overview

custom height for resource lists with buttons

This file contains 27 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

