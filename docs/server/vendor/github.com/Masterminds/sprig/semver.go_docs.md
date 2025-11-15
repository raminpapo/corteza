# semver.go

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/sprig/semver.go`
- **Size**: 398 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package sprig

import (
	sv2 "github.com/Masterminds/semver"
)

func semverCompare(constraint, version string) (bool, error) {
	c, err := sv2.NewConstraint(constraint)
	if err != nil {
		return false, err
	}

	v, err := sv2.NewVersion(version)
	if err != nil {
		return false, err
	}

	return c.Check(v), nil
}

func semver(version string) (*sv2.Version, error) {
	return sv2.NewVersion(version)
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: semverCompare, semver

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

