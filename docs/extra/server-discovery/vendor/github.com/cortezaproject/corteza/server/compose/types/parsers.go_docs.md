# parsers.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/compose/types/parsers.go`
- **Size**: 426 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package types

import "encoding/json"

func ParsePageLayoutMeta(ss []string) (p PageLayoutMeta, err error) {
	p = PageLayoutMeta{}
	return p, parseStringsInput(ss, &p)
}

func ParsePageMeta(ss []string) (p PageMeta, err error) {
	p = PageMeta{}
	return p, parseStringsInput(ss, &p)
}

func parseStringsInput(ss []string, p interface{}) (err error) {
	if len(ss) == 0 {
		return
	}

	return json.Unmarshal([]byte(ss[0]), &p)
}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: ParsePageLayoutMeta, ParsePageMeta, parseStringsInput

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

