# word_general.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/word_general.go`
- **Size**: 879 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package gofakeit

import (
	"math/rand"
	"strings"

	"github.com/brianvoe/gofakeit/v6/data"
)

// Word will generate a random word
func Word() string { return word(globalFaker.Rand) }

// Word will generate a random word
func (f *Faker) Word() string { return word(f.Rand) }

func word(r *rand.Rand) string {
	word := getRandValue(r, []string{"word", randomString(r, data.WordKeys)})

	// Word may return a couple of words, if so we will split on space and return a random word
	if strings.Contains(word, " ") {
		return randomString(r, strings.Split(word, " "))
	}

	return word
}

func addWordGeneralLookup() {
	AddFuncLookup("word", Info{
		Display:     "Word",
		Category:    "word",
		Description: "Random word",
		Example:     "man",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return word(r), nil
		},
	})
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: Word, Word, word, addWordGeneralLookup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

