# node_js.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/google/uuid/node_js.go`
- **Size**: 498 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2017 Google Inc.  All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

// +build js

package uuid

// getHardwareInterface returns nil values for the JS version of the code.
// This removes the "net" dependency, because it is not used in the browser.
// Using the "net" library inflates the size of the transpiled JS code by 673k bytes.
func getHardwareInterface(name string) (string, []byte) { return "", nil }

```



## Overview

Copyright 2017 Google Inc.  All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
+build js
getHardwareInterface returns nil values for the JS version of the code.
This removes the "net" dependency, because it is not used in the browser.
Using the "net" library inflates the size of the transpiled JS code by 673k bytes.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: getHardwareInterface

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

