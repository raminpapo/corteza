# identity_classic.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/appengine/internal/identity_classic.go`
- **Size**: 1,409 bytes
- **Language**: go
- **Lines**: 62

## Source Code

```go
// Copyright 2015 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

//go:build appengine
// +build appengine

package internal

import (
	"context"

	"appengine"
)

func init() {
	appengineStandard = true
}

func DefaultVersionHostname(ctx context.Context) string {
	c := fromContext(ctx)
	if c == nil {
		panic(errNotAppEngineContext)
	}
	return appengine.DefaultVersionHostname(c)
}

func Datacenter(_ context.Context) string { return appengine.Datacenter() }
func ServerSoftware() string              { return appengine.ServerSoftware() }
func InstanceID() string                  { return appengine.InstanceID() }
func IsDevAppServer() bool                { return appengine.IsDevAppServer() }

func RequestID(ctx context.Context) string {
	c := fromContext(ctx)
	if c == nil {
		panic(errNotAppEngineContext)
	}
	return appengine.RequestID(c)
}

func ModuleName(ctx context.Context) string {
	c := fromContext(ctx)
	if c == nil {
		panic(errNotAppEngineContext)
	}
	return appengine.ModuleName(c)
}
func VersionID(ctx context.Context) string {
	c := fromContext(ctx)
	if c == nil {
		panic(errNotAppEngineContext)
	}
	return appengine.VersionID(c)
}

func fullyQualifiedAppID(ctx context.Context) string {
	c := fromContext(ctx)
	if c == nil {
		panic(errNotAppEngineContext)
	}
	return c.FullyQualifiedAppID()
}

```



## Overview

Copyright 2015 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.
go:build appengine
+build appengine

This file contains 62 lines of go code.

## Detailed Analysis

**Functions**: init, DefaultVersionHostname, Datacenter, ServerSoftware, InstanceID, IsDevAppServer, RequestID, ModuleName, VersionID, fullyQualifiedAppID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

