# compose_record_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/compose_record_unmarshal.go`
- **Size**: 536 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

func newComposeRecordFromAux(rec *composeRecordAux) *composeRecord {
	return &composeRecord{
		rec:    rec,
		relMod: rec.relMod,
	}
}

func (rec *composeRecord) MarshalEnvoy() ([]resource.Interface, error) {
	rr := resource.NewComposeRecordSet(rec.rec.walker, rec.rec.refNs, rec.rec.refMod)
	rr.SetUserFlakes(rec.rec.relUsers)
	rr.RelMod = rec.relMod

	return envoy.CollectNodes(
		rr,
	)
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: newComposeRecordFromAux, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

