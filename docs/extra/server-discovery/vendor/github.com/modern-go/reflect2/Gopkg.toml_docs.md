# Gopkg.toml

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/Gopkg.toml`
- **Size**: 668 bytes
- **Language**: text
- **Lines**: 31

## Source Code

```text
# Gopkg.toml example
#
# Refer to https://golang.github.io/dep/docs/Gopkg.toml.html
# for detailed Gopkg.toml documentation.
#
# required = ["github.com/user/thing/cmd/thing"]
# ignored = ["github.com/user/project/pkgX", "bitbucket.org/user/project/pkgA/pkgY"]
#
# [[constraint]]
#   name = "github.com/user/project"
#   version = "1.0.0"
#
# [[constraint]]
#   name = "github.com/user/project2"
#   branch = "dev"
#   source = "github.com/myfork/project2"
#
# [[override]]
#   name = "github.com/x/y"
#   version = "2.4.0"
#
# [prune]
#   non-go = false
#   go-tests = true
#   unused-packages = true

ignored = []

[prune]
  go-tests = true
  unused-packages = true

```



## Overview

Gopkg.toml example

Refer to https://golang.github.io/dep/docs/Gopkg.toml.html
for detailed Gopkg.toml documentation.

required = ["github.com/user/thing/cmd/thing"]
ignored = ["github.com/user/project/pkgX", "bitbucket.org/user/project/pkgA/pkgY"]

[[constraint]]
name = "github.com/user/project"
version = "1.0.0"

[[constraint]]
name = "github.com/user/project2"
branch = "dev"
source = "github.com/myfork/project2"

[[override]]
name = "github.com/x/y"
version = "2.4.0"

[prune]
non-go = false
go-tests = true
unused-packages = true

This file contains 31 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

