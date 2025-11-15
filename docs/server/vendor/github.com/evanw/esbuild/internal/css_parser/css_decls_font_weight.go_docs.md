# css_decls_font_weight.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/css_parser/css_decls_font_weight.go`
- **Size**: 459 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package css_parser

import (
	"strings"

	"github.com/evanw/esbuild/internal/css_ast"
	"github.com/evanw/esbuild/internal/css_lexer"
)

func (p *parser) mangleFontWeight(token css_ast.Token) css_ast.Token {
	if token.Kind != css_lexer.TIdent {
		return token
	}

	switch strings.ToLower(token.Text) {
	case "normal":
		token.Text = "400"
		token.Kind = css_lexer.TNumber
	case "bold":
		token.Text = "700"
		token.Kind = css_lexer.TNumber
	}

	return token
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: mangleFontWeight

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

