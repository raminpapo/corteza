# namespace_export_empty_test.go

## File Metadata
- **Path**: `server/tests/compose/namespace_export_empty_test.go`
- **Size**: 549 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package compose

import (
	"testing"
)

func Test_namespace_export_empty(t *testing.T) {
	ctx, h, s := setup(t)
	loadScenario(ctx, defStore, t, h)
	grantImportExport(h)

	ns, _, _, _, _, err := fetchEntireNamespace(ctx, s, "ns1")
	h.a.NoError(err)

	arch := namespaceExportSafe(t, h, ns.ID)
	sessionID := namespaceImportInitSafe(t, h, arch)
	ns, mm, pp, cc := namespaceImportRun(ctx, s, t, h, sessionID, "imported", "imported")

	h.a.Equal("imported", ns.Slug)
	h.a.NotEqual(0, ns.ID)

	h.a.Len(mm, 0)
	h.a.Len(pp, 0)
	h.a.Len(cc, 0)

	cleanup(t)
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: Test_namespace_export_empty

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

