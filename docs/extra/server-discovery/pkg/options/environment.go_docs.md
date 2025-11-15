# environment.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/options/environment.go`
- **Size**: 865 bytes
- **Language**: go
- **Lines**: 42

## Source Code

```go
package options

import "strings"

type (
	EnvironmentOpt struct {
		Environment string `env:"ENVIRONMENT"`
	}
)

// Environment initializes and returns a EnvironmentOpt with default values
func Environment() (o *EnvironmentOpt) {
	o = &EnvironmentOpt{
		Environment: "production",
	}

	fill(o)

	// Function that allows access to custom logic inside the parent function.
	// The custom logic in the other file should be like:
	// func (o *Environment) Defaults() {...}
	func(o interface{}) {
		if def, ok := o.(interface{ Defaults() }); ok {
			def.Defaults()
		}
	}(o)

	return
}

func (e EnvironmentOpt) IsDevelopment() bool {
	return strings.HasPrefix(e.Environment, "dev")
}

func (e EnvironmentOpt) IsTest() bool {
	return strings.HasPrefix(e.Environment, "test")
}

func (e EnvironmentOpt) IsProduction() bool {
	return !e.IsDevelopment() &&
		!e.IsTest()
}

```



## Overview

This is a go file.

This file contains 42 lines of go code.

## Detailed Analysis

**Functions**: Environment, Defaults, IsDevelopment, IsTest, IsProduction

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

