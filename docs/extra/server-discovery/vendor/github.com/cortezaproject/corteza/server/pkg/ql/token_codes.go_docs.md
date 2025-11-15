# token_codes.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/ql/token_codes.go`
- **Size**: 370 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package ql

type (
	tokenCode int
)

const (
	CHAR_WHITELIST_WHITESPACE = " \n\t"
	CHAR_WHITELIST_OPERATORS  = "!+-/*=<>&|"
	CHAR_WHITELIST_QUOTES     = "'"
)

const (
	// Special tokens
	ILLEGAL tokenCode = iota
	EOF
	WS // 2
	IDENT
	LNULL
	LBOOL // 4
	LNUMBER
	LSTRING
	COMMA    // ,
	DOT      // .
	OPERATOR // + - / *
	PARENTHESIS_OPEN
	PARENTHESIS_CLOSE
	KEYWORD
)

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

