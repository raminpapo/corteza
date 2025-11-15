# module_field_options_test.go

## File Metadata
- **Path**: `server/compose/types/module_field_options_test.go`
- **Size**: 954 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package types

import (
	"testing"
)

func TestModuleFieldOptions_Int64Def(t *testing.T) {
	tests := []struct {
		name string
		opt  ModuleFieldOptions
		key  string
		def  int64
		want int64
	}{
		{"unexisting", ModuleFieldOptions{}, "k", 42, 42},
		{"nil", ModuleFieldOptions{"k": nil}, "k", 42, 42},
		{"bool", ModuleFieldOptions{"k": true}, "k", 42, 42},
		{"int", ModuleFieldOptions{"k": 1}, "k", 42, 1},
		{"float", ModuleFieldOptions{"k": 1.00000000001}, "k", 42, 1},
		{"stringed-int", ModuleFieldOptions{"k": "1"}, "k", 42, 1},
		{"stringed-float-1", ModuleFieldOptions{"k": "1.0"}, "k", 42, 1},
		{"stringed-float-2", ModuleFieldOptions{"k": "1.01"}, "k", 42, 1},
		{"stringed-float-3", ModuleFieldOptions{"k": "1.00000000001"}, "k", 42, 1},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := tt.opt.Int64Def(tt.key, tt.def); got != tt.want {
				t.Errorf("Int64Def() = %v, want %v", got, tt.want)
			}
		})
	}
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: TestModuleFieldOptions_Int64Def

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

