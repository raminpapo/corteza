# go_below_19.go

## File Metadata
- **Path**: `server/vendor/github.com/modern-go/concurrent/go_below_19.go`
- **Size**: 642 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
//+build !go1.9

package concurrent

import "sync"

// Map implements a thread safe map for go version below 1.9 using mutex
type Map struct {
	lock sync.RWMutex
	data map[interface{}]interface{}
}

// NewMap creates a thread safe map
func NewMap() *Map {
	return &Map{
		data: make(map[interface{}]interface{}, 32),
	}
}

// Load is same as sync.Map Load
func (m *Map) Load(key interface{}) (elem interface{}, found bool) {
	m.lock.RLock()
	elem, found = m.data[key]
	m.lock.RUnlock()
	return
}

// Load is same as sync.Map Store
func (m *Map) Store(key interface{}, elem interface{}) {
	m.lock.Lock()
	m.data[key] = elem
	m.lock.Unlock()
}

```



## Overview

+build !go1.9
Map implements a thread safe map for go version below 1.9 using mutex

This file contains 33 lines of go code.

## Detailed Analysis

**Types**: Map

**Functions**: NewMap, Load, Store

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

