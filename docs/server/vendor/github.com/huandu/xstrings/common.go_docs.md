# common.go

## File Metadata
- **Path**: `server/vendor/github.com/huandu/xstrings/common.go`
- **Size**: 520 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
// Copyright 2015 Huan Du. All rights reserved.
// Licensed under the MIT license that can be found in the LICENSE file.

package xstrings

const bufferMaxInitGrowSize = 2048

// Lazy initialize a buffer.
func allocBuffer(orig, cur string) *stringBuilder {
	output := &stringBuilder{}
	maxSize := len(orig) * 4

	// Avoid to reserve too much memory at once.
	if maxSize > bufferMaxInitGrowSize {
		maxSize = bufferMaxInitGrowSize
	}

	output.Grow(maxSize)
	output.WriteString(orig[:len(orig)-len(cur)])
	return output
}

```



## Overview

Copyright 2015 Huan Du. All rights reserved.
Licensed under the MIT license that can be found in the LICENSE file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: allocBuffer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

