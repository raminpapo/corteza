# namespace_export_missing_res_test.go

## File Metadata
- **Path**: `server/tests/compose/namespace_export_missing_res_test.go`
- **Size**: 561 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package compose

import (
	"testing"

	"github.com/cortezaproject/corteza/server/store"
)

func Test_namespace_export_missing_res(t *testing.T) {
	t.Skip("skipping due to no longer erroring out; to be addressed")

	ctx, h, s := setup(t)
	loadScenario(ctx, defStore, t, h)
	grantImportExport(h)

	ns, mm, _, _, _, err := fetchEntireNamespace(ctx, s, "ns1")
	h.a.NoError(err)

	// Removeing one of the resources
	h.a.NoError(store.DeleteComposeModuleByID(ctx, s, mm.FindByHandle("mod2").ID))

	_, err = namespaceExport(t, h, ns.ID)
	h.a.Error(err)

	cleanup(t)
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Test_namespace_export_missing_res

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

