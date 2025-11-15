# gen.sh

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwt/gen.sh`
- **Size**: 187 bytes
- **Language**: bash
- **Lines**: 9

## Source Code

```bash
#!/bin/bash

pushd internal/cmd/gentoken
go build -o gentoken main.go
popd

./internal/cmd/gentoken/gentoken -objects=internal/cmd/gentoken/objects.yml

rm internal/cmd/gentoken/gentoken

```



## Overview

!/bin/bash

This file contains 9 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

