# stylesheet.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/aymerick/douceur/css/stylesheet.go`
- **Size**: 441 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package css

// Stylesheet represents a parsed stylesheet
type Stylesheet struct {
	Rules []*Rule
}

// NewStylesheet instanciate a new Stylesheet
func NewStylesheet() *Stylesheet {
	return &Stylesheet{}
}

// Returns string representation of the Stylesheet
func (sheet *Stylesheet) String() string {
	result := ""

	for _, rule := range sheet.Rules {
		if result != "" {
			result += "\n"
		}
		result += rule.String()
	}

	return result
}

```



## Overview

Stylesheet represents a parsed stylesheet

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: Stylesheet

**Functions**: NewStylesheet, String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

