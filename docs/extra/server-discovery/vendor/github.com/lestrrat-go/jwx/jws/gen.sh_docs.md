# gen.sh

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jws/gen.sh`
- **Size**: 339 bytes
- **Language**: bash
- **Lines**: 14

## Source Code

```bash
#!/bin/bash

# Script to perform code generation. This exists to overcome
# the fact that go:generate doesn't really allow you to change directories

set -e

pushd internal/cmd/genheader
go build -o genheader main.go
popd

./internal/cmd/genheader/genheader -objects=internal/cmd/genheader/objects.yml

rm internal/cmd/genheader/genheader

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

