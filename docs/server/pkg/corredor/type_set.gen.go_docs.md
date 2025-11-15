# type_set.gen.go

## File Metadata
- **Path**: `server/pkg/corredor/type_set.gen.go`
- **Size**: 993 bytes
- **Language**: go
- **Lines**: 47

## Source Code

```go
package corredor

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//
// Definitions file that controls how this file is generated:
// pkg/corredor/types.yaml

type (

	// ScriptSet slice of Script
	//
	// This type is auto-generated.
	ScriptSet []*Script
)

// Walk iterates through every slice item and calls w(Script) err
//
// This function is auto-generated.
func (set ScriptSet) Walk(w func(*Script) error) (err error) {
	for i := range set {
		if err = w(set[i]); err != nil {
			return
		}
	}

	return
}

// Filter iterates through every slice item, calls f(Script) (bool, err) and return filtered slice
//
// This function is auto-generated.
func (set ScriptSet) Filter(f func(*Script) (bool, error)) (out ScriptSet, err error) {
	var ok bool
	out = ScriptSet{}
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
pkg/corredor/types.yaml

This file contains 47 lines of go code.

## Detailed Analysis

**Types**: is

**Functions**: Walk, Filter

## Related Files

- Test: [type_set.gen_test.go](./type_set.gen_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

