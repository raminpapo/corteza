# main_test.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/main_test.go`
- **Size**: 293 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package yaml

import (
	"fmt"
	"os"

	"gopkg.in/yaml.v3"
)

func parseDocument(name string) (*Document, error) {
	doc := &Document{}
	f, err := os.Open(fmt.Sprintf("testdata/%s.yaml", name))
	if err != nil {
		return nil, err
	}
	defer f.Close()

	return doc, yaml.NewDecoder(f).Decode(doc)
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: parseDocument

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

