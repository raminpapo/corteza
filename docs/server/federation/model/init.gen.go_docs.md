# init.gen.go

## File Metadata
- **Path**: `server/federation/model/init.gen.go`
- **Size**: 412 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package model

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/dal"
)

type (
	modelReplacer interface {
		ReplaceModel(ctx context.Context, model *dal.Model) (err error)
	}
)

var (
	models []*dal.Model
)

func Models() dal.ModelSet {
	return models
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.


This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Models

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

