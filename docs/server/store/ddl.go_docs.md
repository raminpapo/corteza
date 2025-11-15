# ddl.go

## File Metadata
- **Path**: `server/store/ddl.go`
- **Size**: 355 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package store

import "github.com/cortezaproject/corteza/server/pkg/dal"

type (
	DDL interface {
		// EnsureModel ensures model exists in the store in form of a collection or a database table
		//
		// This includes all model's attributes, constraints and indexes.
		// All must exist and be of the right type.
		EnsureModel(model *dal.Model) error
	}
)

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

