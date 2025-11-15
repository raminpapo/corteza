# jsonpath.go

## File Metadata
- **Path**: `server/vendor/github.com/PaesslerAG/jsonpath/jsonpath.go`
- **Size**: 1,592 bytes
- **Language**: go
- **Lines**: 54

## Source Code

```go
// Package jsonpath is an implementation of http://goessner.net/articles/JsonPath/
// If a JSONPath contains one of
// [key1, key2 ...], .., *, [min:max], [min:max:step], (? expression)
// all matchs are listed in an []interface{}
//
// The package comes with an extension of JSONPath to access the wildcard values of a match.
// If the JSONPath is used inside of a JSON object, you can use placeholder '#' or '#i' with natural number i
// to access all wildcards values or the ith wildcard
//
// This package can be extended with gval modules for script features like multiply, length, regex or many more.
// So take a look at github.com/PaesslerAG/gval.
package jsonpath

import (
	"context"

	"github.com/PaesslerAG/gval"
)

// New returns an selector for given JSONPath
func New(path string) (gval.Evaluable, error) {
	return lang.NewEvaluable(path)
}

//Get executes given JSONPath on given value
func Get(path string, value interface{}) (interface{}, error) {
	eval, err := lang.NewEvaluable(path)
	if err != nil {
		return nil, err
	}
	return eval(context.Background(), value)
}

var lang = gval.NewLanguage(
	gval.Base(),
	gval.PrefixExtension('$', parseRootPath),
	gval.PrefixExtension('@', parseCurrentPath),
)

//Language is the JSONPath Language
func Language() gval.Language {
	return lang
}

var placeholderExtension = gval.NewLanguage(
	lang,
	gval.PrefixExtension('{', parseJSONObject),
	gval.PrefixExtension('#', parsePlaceholder),
)

//PlaceholderExtension is the JSONPath Language with placeholder
func PlaceholderExtension() gval.Language {
	return placeholderExtension
}

```



## Overview

Package jsonpath is an implementation of http://goessner.net/articles/JsonPath/
If a JSONPath contains one of
[key1, key2 ...], .., *, [min:max], [min:max:step], (? expression)
all matchs are listed in an []interface{}

The package comes with an extension of JSONPath to access the wildcard values of a match.
If the JSONPath is used inside of a JSON object, you can use placeholder '#' or '#i' with natural number i
to access all wildcards values or the ith wildcard

This package can be extended with gval modules for script features like multiply, length, regex or many more.
So take a look at github.com/PaesslerAG/gval.

This file contains 54 lines of go code.

## Detailed Analysis

**Functions**: New, Get, Language, PlaceholderExtension

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

