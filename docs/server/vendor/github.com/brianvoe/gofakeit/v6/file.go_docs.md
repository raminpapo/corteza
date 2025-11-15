# file.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/file.go`
- **Size**: 1,380 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package gofakeit

import "math/rand"

// FileExtension will generate a random file extension
func FileExtension() string { return fileExtension(globalFaker.Rand) }

// FileExtension will generate a random file extension
func (f *Faker) FileExtension() string { return fileExtension(f.Rand) }

func fileExtension(r *rand.Rand) string { return getRandValue(r, []string{"file", "extension"}) }

// FileMimeType will generate a random mime file type
func FileMimeType() string { return fileMimeType(globalFaker.Rand) }

// FileMimeType will generate a random mime file type
func (f *Faker) FileMimeType() string { return fileMimeType(f.Rand) }

func fileMimeType(r *rand.Rand) string { return getRandValue(r, []string{"file", "mime_type"}) }

func addFileLookup() {
	AddFuncLookup("fileextension", Info{
		Display:     "File Extension",
		Category:    "file",
		Description: "Random file extension",
		Example:     "nes",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return fileExtension(r), nil
		},
	})

	AddFuncLookup("filemimetype", Info{
		Display:     "File Mime Type",
		Category:    "file",
		Description: "Random file mime type",
		Example:     "application/json",
		Output:      "string",
		Generate: func(r *rand.Rand, m *MapParams, info *Info) (interface{}, error) {
			return fileMimeType(r), nil
		},
	})
}

```



## Overview

FileExtension will generate a random file extension

This file contains 43 lines of go code.

## Detailed Analysis

**Types**: func, func

**Functions**: FileExtension, FileExtension, fileExtension, FileMimeType, FileMimeType, fileMimeType, addFileLookup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

