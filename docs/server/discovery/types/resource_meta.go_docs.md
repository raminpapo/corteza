# resource_meta.go

## File Metadata
- **Path**: `server/discovery/types/resource_meta.go`
- **Size**: 1,436 bytes
- **Language**: go
- **Lines**: 58

## Source Code

```go
package types

type (
	// ResponseMeta has all access restriction response
	ResponseMeta struct {
		Private   ResourceMeta `json:"private,omitempty"`
		Public    ResourceMeta `json:"public,omitempty"`
		Protected ResourceMeta `json:"protected,omitempty"`
	}

	// ResourceMeta have all resource related meta
	// 		for what to display in what order for each resource and its fields
	ResourceMeta struct {
		NamespaceMeta []NameMeta `json:"namespace_meta,omitempty"`
		ModuleMeta    []NameMeta `json:"module_meta,omitempty"`
		RecordMeta    []NameMeta `json:"record_meta,omitempty"`
	}

	// NameMeta is single row of discovery response fields with its weight
	NameMeta struct {
		Name   string `json:"name"`
		Title  string `json:"title"`
		Weight int    `json:"weight"`
	}

	/*
		"discovery": {
		    "public": {
		      "result": [
		          {
		            lang: "", // en, fr
		            fields: [] // “names”, ..
		          }
		        ]
		      } // struct
		    },
		    "private": {
		      "response": []
		    }
		  }
	*/
	ModuleMeta struct {
		Public    AccessJson `json:"public"`
		Private   AccessJson `json:"private"`
		Protected AccessJson `json:"protected"`
	}

	AccessJson struct {
		Result []Result `json:"result"`
	}

	Result struct {
		Lang   string   `json:"lang"`
		Fields []string `json:"fields"`

		// @todo? TBD? excludeModuleFields, includeModuleFields <- if passed filter module field accordingly.
	}
)

```



## Overview

This is a go file.

This file contains 58 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

