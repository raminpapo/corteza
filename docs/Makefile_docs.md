# Makefile

## File Metadata
- **Path**: `Makefile`
- **Size**: 257 bytes
- **Language**: text
- **Lines**: 9

## Source Code

```text
.PHONY: dev

dev:
	@echo "---Processing libs---"
	@(cd $(CURDIR)/lib && make dev) || (echo "Failed to build libs"; exit 1)
	@echo "---Processing clients---"
	@(cd $(CURDIR)/client && make dev) || (echo "Failed to yarn clients"; exit 1)

.DEFAULT_GOAL := dev
```



## Overview

This is a text file.

This file contains 9 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

