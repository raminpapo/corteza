# celebrity.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/celebrity.go`
- **Size**: 2,203 bytes
- **Language**: go
- **Lines**: 64

## Source Code

```go
package gofakeit

import "math/rand"

// CelebrityActor will generate a random celebrity actor
func CelebrityActor() string { return celebrityActor(globalFaker.Rand) }

// CelebrityActor will generate a random celebrity actor
func (f *Faker) CelebrityActor() string { return celebrityActor(f.Rand) }

func celebrityActor(r *rand.Rand) string { return getRandValue(r, []string{"celebrity", "actor"}) }

// CelebrityBusiness will generate a random celebrity business person
func CelebrityBusiness() string { return celebrityBusiness(globalFaker.Rand) }

// CelebrityBusiness will generate a random celebrity business person
func (f *Faker) CelebrityBusiness() string { return celebrityBusiness(f.Rand) }

func celebrityBusiness(r *rand.Rand) string {
	return getRandValue(r, []string{"celebrity", "business"})
}

// CelebritySport will generate a random celebrity sport person
func CelebritySport() string { return celebritySport(globalFaker.Rand) }

// CelebritySport will generate a random celebrity sport person
func (f *Faker) CelebritySport() string { return celebritySport(f.Rand) }

func celebritySport(r *rand.Rand) string { return getRandValue(r, []string{"celebrity", "sport"}) }

func addCelebrityLookup() {
	AddFuncLookup("celebrityactor", Info{
		Display:     "Celebrity Actor",
		Category:    "celebrity",
		Description: "Random celebrity actor",
		Example:     "Brad Pitt",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return celebrityActor(r), nil
		},
	})

	AddFuncLookup("celebritybusiness", Info{
		Display:     "Celebrity Business",
		Category:    "celebrity",
		Description: "Random celebrity business person",
		Example:     "Elon Musk",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return celebrityBusiness(r), nil
		},
	})

	AddFuncLookup("celebritysport", Info{
		Display:     "Celebrity Sport",
		Category:    "celebrity",
		Description: "Random celebrity sport person",
		Example:     "Michael Phelps",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return celebritySport(r), nil
		},
	})
}

```



## Overview

CelebrityActor will generate a random celebrity actor

This file contains 64 lines of go code.

## Detailed Analysis

**Functions**: CelebrityActor, CelebrityActor, celebrityActor, CelebrityBusiness, CelebrityBusiness, celebrityBusiness, CelebritySport, CelebritySport, celebritySport, addCelebrityLookup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

