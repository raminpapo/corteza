# 18190431_transitions.scss

## File Metadata
- **Path**: `server/assets/src/scss/main/18190431_transitions.scss`
- **Size**: 261 bytes
- **Language**: text
- **Lines**: 20

## Source Code

```text
.fade {
  @include transition($transition-fade);

  &:not(.show) {
    opacity: 0;
  }
}

.collapse {
  &:not(.show) {
    display: none;
  }
}

.collapsing {
  position: relative;
  height: 0;
  overflow: hidden;
  @include transition($transition-collapse);
}

```



## Overview

This is a text file.

This file contains 20 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

