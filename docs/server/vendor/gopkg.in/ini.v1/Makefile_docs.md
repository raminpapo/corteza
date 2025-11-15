# Makefile

## File Metadata
- **Path**: `server/vendor/gopkg.in/ini.v1/Makefile`
- **Size**: 239 bytes
- **Language**: text
- **Lines**: 15

## Source Code

```text
.PHONY: build test bench vet coverage

build: vet bench

test:
	go test -v -cover -race

bench:
	go test -v -cover -test.bench=. -test.benchmem

vet:
	go vet

coverage:
	go test -coverprofile=c.out && go tool cover -html=c.out && rm c.out

```



## Overview

This is a text file.

This file contains 15 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

