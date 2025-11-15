# mapping.go

## File Metadata
- **Path**: `server/discovery/rest/internal/mapping/mapping.go`
- **Size**: 1,065 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package mapping

type (
	Mapping struct {
		Index   string               `json:"index"`
		Mapping map[string]*property `json:"mapping"`
	}

	property struct {
		// https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html
		Type string `json:"type,omitempty"`

		// Boost factor
		// https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-boost.html
		Boost float32 `json:"boost,omitempty"`

		Properties map[string]*property `json:"properties,omitempty"`
	}

	Context struct {
		AccessRestriction string
	}
)

func change() *property {
	return &property{
		Type: "nested",
		Properties: map[string]*property{
			"at": {Type: "date"},
			"by": {Type: "nested", Properties: map[string]*property{
				"id":     {Type: "long"},
				"email":  {Type: "keyword"},
				"name":   {Type: "keyword"},
				"handle": {Type: "keyword"},
			}},
		},
	}
}

func security() *property {
	return &property{
		Type: "nested",
		Properties: map[string]*property{
			"allowedRoles": {Type: "long"},
			"deniedRoles":  {Type: "long"},
		},
	}
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: change, security

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

