# namespace.go

## File Metadata
- **Path**: `server/vendor/google.golang.org/appengine/namespace.go`
- **Size**: 743 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
// Copyright 2012 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

package appengine

import (
	"context"
	"fmt"
	"regexp"

	"google.golang.org/appengine/internal"
)

// Namespace returns a replacement context that operates within the given namespace.
func Namespace(c context.Context, namespace string) (context.Context, error) {
	if !validNamespace.MatchString(namespace) {
		return nil, fmt.Errorf("appengine: namespace %q does not match /%s/", namespace, validNamespace)
	}
	return internal.NamespacedContext(c, namespace), nil
}

// validNamespace matches valid namespace names.
var validNamespace = regexp.MustCompile(`^[0-9A-Za-z._-]{0,100}$`)

```



## Overview

Copyright 2012 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: Namespace

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

