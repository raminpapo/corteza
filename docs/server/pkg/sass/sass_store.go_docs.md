# sass_store.go

## File Metadata
- **Path**: `server/pkg/sass/sass_store.go`
- **Size**: 790 bytes
- **Language**: go
- **Lines**: 49

## Source Code

```go
package sass

import "sync"

type stylesheetCache struct {
	stylesheet map[string]string
	mu         sync.RWMutex
}

func newStylesheetCache() *stylesheetCache {
	return &stylesheetCache{
		stylesheet: make(map[string]string),
	}
}

func (c *stylesheetCache) Set(key, value string) {
	c.mu.Lock()
	defer c.mu.Unlock()

	c.stylesheet[key] = value
}

func (c *stylesheetCache) Get(key string) string {
	c.mu.RLock()
	defer c.mu.RUnlock()

	value, exists := c.stylesheet[key]
	if !exists {
		return ""
	}
	return value
}

func (c *stylesheetCache) Keys() (keys []string) {
	c.mu.RLock()
	defer c.mu.RUnlock()

	for k := range c.stylesheet {
		keys = append(keys, k)
	}
	return
}

func (c *stylesheetCache) IsEmpty() bool {
	c.mu.RLock()
	defer c.mu.RUnlock()

	return len(c.stylesheet) == 0
}

```



## Overview

This is a go file.

This file contains 49 lines of go code.

## Detailed Analysis

**Types**: stylesheetCache

**Functions**: newStylesheetCache, Set, Get, Keys, IsEmpty

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

