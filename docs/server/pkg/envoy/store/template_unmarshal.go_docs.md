# template_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/template_unmarshal.go`
- **Size**: 410 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newTemplate(t *types.Template) *template {
	return &template{
		t: t,
	}
}

func (u *template) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewTemplate(u.t),
	)
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: newTemplate, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

