# context.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/locale/context.go`
- **Size**: 941 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package locale

import (
	"context"

	"golang.org/x/text/language"
)

func SetAcceptLanguageToContext(ctx context.Context, code language.Tag) context.Context {
	return context.WithValue(ctx, language.Tag{}, code)
}

// GetAcceptLanguageFromContext always returns language, either valid or default
func GetAcceptLanguageFromContext(ctx context.Context) language.Tag {
	if tag, ok := ctx.Value(language.Tag{}).(language.Tag); ok {
		return tag
	} else {
		return defaultLanguage
	}
}

type contentLanguageCtx struct{}

func SetContentLanguageToContext(ctx context.Context, code language.Tag) context.Context {
	return context.WithValue(ctx, contentLanguageCtx{}, code)
}

// GetContentLanguageFromContext always returns language, either valid or default
func GetContentLanguageFromContext(ctx context.Context) language.Tag {
	if tag, ok := ctx.Value(contentLanguageCtx{}).(language.Tag); ok {
		return tag
	} else {
		return language.Und
	}
}

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Types**: contentLanguageCtx

**Functions**: SetAcceptLanguageToContext, GetAcceptLanguageFromContext, SetContentLanguageToContext, GetContentLanguageFromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

