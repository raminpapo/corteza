# locale.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/locale.go`
- **Size**: 135 bytes
- **Language**: go
- **Lines**: 7

## Source Code

```go
package options

func (o *LocaleOpt) Defaults() {
	if Environment().IsDevelopment() || o.DevelopmentMode {
		o.Path = "../locale"
	}
}

```



## Overview

This is a go file.

This file contains 7 lines of go code.

## Detailed Analysis

**Functions**: Defaults

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

