# type_set.gen.go

## File Metadata
- **Path**: `server/discovery/types/type_set.gen.go`
- **Size**: 1,606 bytes
- **Language**: go
- **Lines**: 73

## Source Code

```go
package types

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//
// Definitions file that controls how this file is generated:
// discovery/types/types.yaml

type (

	// ResourceActivitySet slice of ResourceActivity
	//
	// This type is auto-generated.
	ResourceActivitySet []*ResourceActivity
)

// Walk iterates through every slice item and calls w(ResourceActivity) err
//
// This function is auto-generated.
func (set ResourceActivitySet) Walk(w func(*ResourceActivity) error) (err error) {
	for i := range set {
		if err = w(set[i]); err != nil {
			return
		}
	}

	return
}

// Filter iterates through every slice item, calls f(ResourceActivity) (bool, err) and return filtered slice
//
// This function is auto-generated.
func (set ResourceActivitySet) Filter(f func(*ResourceActivity) (bool, error)) (out ResourceActivitySet, err error) {
	var ok bool
	out = ResourceActivitySet{}
	for i := range set {
		if ok, err = f(set[i]); err != nil {
			return
		} else if ok {
			out = append(out, set[i])
		}
	}

	return
}

// FindByID finds items from slice by its ID property
//
// This function is auto-generated.
func (set ResourceActivitySet) FindByID(ID uint64) *ResourceActivity {
	for i := range set {
		if set[i].ID == ID {
			return set[i]
		}
	}

	return nil
}

// IDs returns a slice of uint64s from all items in the set
//
// This function is auto-generated.
func (set ResourceActivitySet) IDs() (IDs []uint64) {
	IDs = make([]uint64, len(set))

	for i := range set {
		IDs[i] = set[i].ID
	}

	return
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

Definitions file that controls how this file is generated:
discovery/types/types.yaml

This file contains 73 lines of go code.

## Detailed Analysis

**Types**: is

**Functions**: Walk, Filter, FindByID, IDs

## Related Files

- Test: [type_set.gen_test.go](./type_set.gen_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

