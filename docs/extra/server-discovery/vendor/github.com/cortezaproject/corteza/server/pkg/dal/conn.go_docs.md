# conn.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/dal/conn.go`
- **Size**: 790 bytes
- **Language**: go
- **Lines**: 42

## Source Code

```go
package dal

import "regexp"

type (
	ConnectionWrap struct {
		ID uint64

		connection Connection
		params     ConnectionParams
		Config     ConnectionConfig
	}

	ConnectionConfig struct {
		SensitivityLevelID uint64
		Label              string

		// When model does not specify the ident (table name for example), fallback to this
		ModelIdent string

		// when a new model is added on a connection, it's ident
		// is verified against this regexp
		//
		// ident is considered valid if it matches one of the expressions
		// or if the list of checks is empty
		ModelIdentCheck []*regexp.Regexp
	}
)

func checkIdent(ident string, rr ...*regexp.Regexp) bool {
	if len(rr) == 0 {
		return true
	}

	for _, r := range rr {
		if r.MatchString(ident) {
			return true
		}
	}

	return false
}

```



## Overview

This is a go file.

This file contains 42 lines of go code.

## Detailed Analysis

**Functions**: checkIdent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

