# marshal.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/google/uuid/marshal.go`
- **Size**: 907 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
// Copyright 2016 Google Inc.  All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package uuid

import "fmt"

// MarshalText implements encoding.TextMarshaler.
func (uuid UUID) MarshalText() ([]byte, error) {
	var js [36]byte
	encodeHex(js[:], uuid)
	return js[:], nil
}

// UnmarshalText implements encoding.TextUnmarshaler.
func (uuid *UUID) UnmarshalText(data []byte) error {
	id, err := ParseBytes(data)
	if err != nil {
		return err
	}
	*uuid = id
	return nil
}

// MarshalBinary implements encoding.BinaryMarshaler.
func (uuid UUID) MarshalBinary() ([]byte, error) {
	return uuid[:], nil
}

// UnmarshalBinary implements encoding.BinaryUnmarshaler.
func (uuid *UUID) UnmarshalBinary(data []byte) error {
	if len(data) != 16 {
		return fmt.Errorf("invalid UUID (got %d bytes)", len(data))
	}
	copy(uuid[:], data)
	return nil
}

```



## Overview

Copyright 2016 Google Inc.  All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
MarshalText implements encoding.TextMarshaler.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: MarshalText, UnmarshalText, MarshalBinary, UnmarshalBinary

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

