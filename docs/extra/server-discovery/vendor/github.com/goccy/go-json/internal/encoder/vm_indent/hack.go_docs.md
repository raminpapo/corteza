# hack.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/goccy/go-json/internal/encoder/vm_indent/hack.go`
- **Size**: 343 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
package vm_indent

import (
	// HACK: compile order
	// `vm`, `vm_indent`, `vm_color`, `vm_color_indent` packages uses a lot of memory to compile,
	// so forcibly make dependencies and avoid compiling in concurrent.
	// dependency order: vm => vm_indent => vm_color => vm_color_indent
	_ "github.com/goccy/go-json/internal/encoder/vm_color"
)

```



## Overview

HACK: compile order
`vm`, `vm_indent`, `vm_color`, `vm_color_indent` packages uses a lot of memory to compile,
so forcibly make dependencies and avoid compiling in concurrent.
dependency order: vm => vm_indent => vm_color => vm_color_indent

This file contains 9 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

