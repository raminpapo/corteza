# options.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/options.go`
- **Size**: 596 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package jwx

import "github.com/lestrrat-go/option"

type identUseNumber struct{}

type Option = option.Interface

type JSONOption interface {
	Option
	isJSONOption()
}

type jsonOption struct {
	Option
}

func (o *jsonOption) isJSONOption() {}

func newJSONOption(n interface{}, v interface{}) JSONOption {
	return &jsonOption{option.New(n, v)}
}

// WithUseNumber controls whether the jwx package should unmarshal
// JSON objects with the "encoding/json".Decoder.UseNumber feature on.
//
// Default is false.
func WithUseNumber(b bool) JSONOption {
	return newJSONOption(identUseNumber{}, b)
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Types**: identUseNumber, Option, JSONOption, jsonOption

**Functions**: isJSONOption, newJSONOption, WithUseNumber

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

