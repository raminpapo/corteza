# resource_translation.go

## File Metadata
- **Path**: `server/pkg/envoy/store/resource_translation.go`
- **Size**: 556 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package store

import (
	"fmt"

	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	resourceTranslation struct {
		cfg *EncoderConfig

		locales types.ResourceTranslationSet

		// point to the resource translation
		refResourceTranslation string
		refLocaleRes           *resource.Ref

		refPathRes []*resource.Ref
	}
)

func resourceTranslationErrUnidentifiable(ii resource.Identifiers) error {
	return fmt.Errorf("resource translation unidentifiable %v", ii.StringSlice())
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: resourceTranslationErrUnidentifiable

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

