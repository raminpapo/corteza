# word_grammar.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/word_grammar.go`
- **Size**: 954 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package gofakeit

import (
	"math/rand"
	"unicode"
)

// SentenceSimple will generate a random simple sentence
func SentenceSimple() string { return sentenceSimple(globalFaker.Rand) }

// SentenceSimple will generate a random simple sentence
func (f *Faker) SentenceSimple() string { return sentenceSimple(f.Rand) }

func sentenceSimple(r *rand.Rand) string {
	// simple sentence consists of a noun phrase and a verb phrase
	str := phraseNoun(r) + " " + phraseVerb(r) + "."

	// capitalize the first letter
	strR := []rune(str)
	strR[0] = unicode.ToUpper(strR[0])
	return string(strR)
}

func addWordGrammerLookup() {
	AddFuncLookup("sentencesimple", Info{
		Display:     "Simple Sentence",
		Category:    "word",
		Description: "Random simple sentence",
		Example:     "A tribe fly the lemony kitchen.",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return sentenceSimple(r), nil
		},
	})
}

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Functions**: SentenceSimple, SentenceSimple, sentenceSimple, addWordGrammerLookup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

