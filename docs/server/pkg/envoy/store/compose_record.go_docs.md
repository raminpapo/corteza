# compose_record.go

## File Metadata
- **Path**: `server/pkg/envoy/store/compose_record.go`
- **Size**: 714 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

type (
	composeRecordAux struct {
		refMod string
		relMod *types.Module

		refNs    string
		relUsers resource.UserstampIndex
		walker   resource.CrsWalker
	}

	composeRecord struct {
		cfg *EncoderConfig

		res *resource.ComposeRecord
		rec *composeRecordAux

		relNS  *types.Namespace
		relMod *types.Module

		fieldModRef map[string]resource.Identifiers
		// module identifier -> record identifier -> recordID
		externalRef map[string]map[string]uint64
		recMap      map[string]*types.Record

		// Little helper flag for conditional encoding
		missing bool
	}
)

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

