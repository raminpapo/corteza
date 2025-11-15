# lock.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/lock.go`
- **Size**: 770 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package exp

type (
	LockStrength int
	WaitOption   int
	Lock         interface {
		Strength() LockStrength
		WaitOption() WaitOption
		Of() []IdentifierExpression
	}
	lock struct {
		strength   LockStrength
		waitOption WaitOption
		of         []IdentifierExpression
	}
)

const (
	ForNolock LockStrength = iota
	ForUpdate
	ForNoKeyUpdate
	ForShare
	ForKeyShare

	Wait WaitOption = iota
	NoWait
	SkipLocked
)

func NewLock(strength LockStrength, option WaitOption, of ...IdentifierExpression) Lock {
	return lock{
		strength:   strength,
		waitOption: option,
		of:         of,
	}
}

func (l lock) Strength() LockStrength {
	return l.strength
}

func (l lock) WaitOption() WaitOption {
	return l.waitOption
}

func (l lock) Of() []IdentifierExpression {
	return l.of
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: NewLock, Strength, WaitOption, Of

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

