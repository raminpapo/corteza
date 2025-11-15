# Gopkg.toml

## File Metadata
- **Path**: `server/vendor/github.com/json-iterator/go/Gopkg.toml`
- **Size**: 712 bytes
- **Language**: text
- **Lines**: 26

## Source Code

```text
# Gopkg.toml example
#
# Refer to https://github.com/golang/dep/blob/master/docs/Gopkg.toml.md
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
#  name = "github.com/x/y"
#  version = "2.4.0"

ignored = ["github.com/davecgh/go-spew*","github.com/google/gofuzz*","github.com/stretchr/testify*"]

[[constraint]]
  name = "github.com/modern-go/reflect2"
  version = "1.0.1"

```



## Overview

Gopkg.toml example

Refer to https://github.com/golang/dep/blob/master/docs/Gopkg.toml.md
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

This file contains 26 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

