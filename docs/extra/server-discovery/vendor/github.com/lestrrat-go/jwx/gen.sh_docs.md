# gen.sh

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/gen.sh`
- **Size**: 308 bytes
- **Language**: bash
- **Lines**: 14

## Source Code

```bash
#!/bin/bash

# Script to perform code generation. This exists to overcome
# the fact that go:generate doesn't really allow you to change directories

set -e

pushd internal/cmd/genreadfile
go build -o genreadfile main.go
popd

./internal/cmd/genreadfile/genreadfile 

rm internal/cmd/genreadfile/genreadfile

```



## Overview

!/bin/bash
Script to perform code generation. This exists to overcome
the fact that go:generate doesn't really allow you to change directories

This file contains 14 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

