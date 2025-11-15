# postgres.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/dialect/postgres/postgres.go`
- **Size**: 301 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package postgres

import (
	"github.com/doug-martin/goqu/v9"
)

func DialectOptions() *goqu.SQLDialectOptions {
	do := goqu.DefaultDialectOptions()
	do.PlaceHolderFragment = []byte("$")
	do.IncludePlaceholderNum = true
	return do
}

func init() {
	goqu.RegisterDialect("postgres", DialectOptions())
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: DialectOptions, init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

