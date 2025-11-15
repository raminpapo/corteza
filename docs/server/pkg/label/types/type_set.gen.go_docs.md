# type_set.gen.go

## File Metadata
- **Path**: `server/pkg/label/types/type_set.gen.go`
- **Size**: 981 bytes
- **Language**: go
- **Lines**: 47

## Source Code

```go
package types

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//
// Definitions file that controls how this file is generated:
// pkg/label/types/types.yaml

type (

	// LabelSet slice of Label
	//
	// This type is auto-generated.
	LabelSet []*Label
)

// Walk iterates through every slice item and calls w(Label) err
//
// This function is auto-generated.
func (set LabelSet) Walk(w func(*Label) error) (err error) {
	for i := range set {
		if err = w(set[i]); err != nil {
			return
		}
	}

	return
}

// Filter iterates through every slice item, calls f(Label) (bool, err) and return filtered slice
//
// This function is auto-generated.
func (set LabelSet) Filter(f func(*Label) (bool, error)) (out LabelSet, err error) {
	var ok bool
	out = LabelSet{}
	for i := range set {
		if ok, err = f(set[i]); err != nil {
			return
		} else if ok {
			out = append(out, set[i])
		}
	}

	return
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

Definitions file that controls how this file is generated:
pkg/label/types/types.yaml

This file contains 47 lines of go code.

## Detailed Analysis

**Types**: is

**Functions**: Walk, Filter

## Related Files

- Test: [type_set.gen_test.go](./type_set.gen_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

