# corteza.go

## File Metadata
- **Path**: `server/pkg/federation/corteza.go`
- **Size**: 872 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package federation

import (
	"io"

	"github.com/cortezaproject/corteza/server/pkg/options"
)

type (
	EncoderAdapterCortezaInternal struct{}

	ResponseWrapper struct {
		Response interface{} `json:"response"`
	}
)

// Build a default Corteza response
func (a EncoderAdapterCortezaInternal) BuildStructure(w io.Writer, o options.FederationOpt, p interface{}) (interface{}, error) {
	return ResponseWrapper{
		Response: listModuleResponseCortezaInternal{
			Filter: p.(ListStructurePayload).Filter,
			Set:    p.(ListStructurePayload).Set,
		}}, nil
}

// Build a default Corteza response
func (a EncoderAdapterCortezaInternal) BuildData(w io.Writer, o options.FederationOpt, p interface{}) (interface{}, error) {
	return ResponseWrapper{
		Response: listRecordResponseCortezaInternal{
			Filter: p.(ListDataPayload).Filter,
			Set:    p.(ListDataPayload).Set,
		}}, nil
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: BuildStructure, BuildData

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

