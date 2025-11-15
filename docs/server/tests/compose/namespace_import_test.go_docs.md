# namespace_import_test.go

## File Metadata
- **Path**: `server/tests/compose/namespace_import_test.go`
- **Size**: 503 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package compose

import (
	"testing"
)

func Test_namespace_import(t *testing.T) {
	t.Run("nested", func(_ *testing.T) {
		_, h, _ := setup(t)
		grantImportExport(h)

		sessionID := namespaceImportInitPathSafe(t, h, "nested.zip")
		h.a.NotEqual(0, sessionID)
	})

	t.Run("no namespace", func(_ *testing.T) {
		_, h, _ := setup(t)
		grantImportExport(h)

		_, err := namespaceImportInitPath(t, h, "no-ns.zip")
		h.a.Error(err)
		h.a.Contains(err.Error(), "namespace.errors.importMissingNamespace")
	})
}

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: Test_namespace_import

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

