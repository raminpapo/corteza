# ast_nodes_test.go

## File Metadata
- **Path**: `server/pkg/ql/ast_nodes_test.go`
- **Size**: 539 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package ql

import (
	"testing"
)

// Ensure the parser can parse strings into Statement ASTs.
func Test_Validators(t *testing.T) {
	var tests = []struct {
		tree parserNode
	}{
		{
			tree: parserNodes{
				Ident{Value: "foo"},
				operator{kind: "="},
			},
		},
		{
			tree: parserNodes{
				operator{kind: "="},
				Ident{Value: "foo"},
			},
		},
	}

	for i, test := range tests {
		if err := test.tree.Validate(); err == nil {
			t.Fatalf("expecting error, got nil:\n"+
				"      test case: %d. %q", i, test.tree.String())
		}
	}
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: Test_Validators

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

