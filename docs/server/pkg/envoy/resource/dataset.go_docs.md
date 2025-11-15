# dataset.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/dataset.go`
- **Size**: 471 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package resource

type (
	provider interface {
		Fields() []string
		Count() uint64
		Reset() error
		Next() (map[string]string, error)
	}

	ResourceDataset struct {
		*base

		P provider
	}
)

func NewResourceDataset(name string, p provider) *ResourceDataset {
	r := &ResourceDataset{base: &base{}}
	r.P = p

	r.SetResourceType(DataSourceResourceType)
	r.AddIdentifier(identifiers(name)...)

	return r
}

func (r *ResourceDataset) Resource() interface{} {
	return nil
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: NewResourceDataset, Resource

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

