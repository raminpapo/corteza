# namespace_export_unexisting_test.go

## File Metadata
- **Path**: `server/tests/compose/namespace_export_unexisting_test.go`
- **Size**: 279 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package compose

import (
	"testing"
)

func Test_namespace_export_unexisting(t *testing.T) {
	ctx, h, s := setup(t)
	grantImportExport(h)
	_ = ctx
	_ = s

	_, err := namespaceExport(t, h, 42)
	h.a.Error(err)
	h.a.Contains(err.Error(), "namespace does not exist")

	cleanup(t)
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: Test_namespace_export_unexisting

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

