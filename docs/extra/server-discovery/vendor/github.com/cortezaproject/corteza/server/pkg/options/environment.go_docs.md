# environment.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/environment.go`
- **Size**: 317 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package options

import "strings"

func (e EnvironmentOpt) IsDevelopment() bool {
	return strings.HasPrefix(e.Environment, "dev")
}

func (e EnvironmentOpt) IsTest() bool {
	return strings.HasPrefix(e.Environment, "test")
}

func (e EnvironmentOpt) IsProduction() bool {
	return !e.IsDevelopment() &&
		!e.IsTest()
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: IsDevelopment, IsTest, IsProduction

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

