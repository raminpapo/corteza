# func_json.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/expr/func_json.go`
- **Size**: 382 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package expr

import (
	"encoding/json"
	"github.com/PaesslerAG/gval"
)

func JsonFunctions() []gval.Language {
	return []gval.Language{
		// TODO: Json decoding, parsing, stringify, JQ, JSONPath
		gval.Function("toJSON", toJSON),
	}
}

func toJSON(f interface{}) string {
	if _, is := f.(json.Marshaler); !is {
		f = UntypedValue(f)
	}
	b, _ := json.Marshal(f)
	return string(b)
}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: JsonFunctions, toJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

