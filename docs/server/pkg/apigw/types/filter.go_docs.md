# filter.go

## File Metadata
- **Path**: `server/pkg/apigw/types/filter.go`
- **Size**: 922 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package types

const (
	PreFilter  FilterKind = "prefilter"
	PostFilter FilterKind = "postfilter"
	Processer  FilterKind = "processer"
)

type (
	FilterKind string

	FilterMeta struct {
		Wgt   int              `json:"-"`
		Name  string           `json:"name"`
		Label string           `json:"label"`
		Kind  FilterKind       `json:"kind"`
		Args  []*FilterMetaArg `json:"params,omitempty"`
	}

	FilterMetaList []*FilterMeta

	FilterMetaArg struct {
		Label   string                 `json:"label"`
		Type    string                 `json:"type"`
		Example string                 `json:"example"`
		Options map[string]interface{} `json:"options"`
	}
)

func (fm FilterMetaList) Filter(f func(*FilterMeta) (bool, error)) (out FilterMetaList, err error) {
	var ok bool
	out = FilterMetaList{}

	for i := range fm {
		if ok, err = f(fm[i]); err != nil {
			return
		} else if ok {
			out = append(out, fm[i])
		}
	}

	return
}

```



## Overview

This is a go file.

This file contains 43 lines of go code.

## Detailed Analysis

**Functions**: Filter

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

