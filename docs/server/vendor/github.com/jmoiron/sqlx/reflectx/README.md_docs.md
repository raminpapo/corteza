# README.md

## File Metadata
- **Path**: `server/vendor/github.com/jmoiron/sqlx/reflectx/README.md`
- **Size**: 687 bytes
- **Language**: markdown
- **Lines**: 17

## Source Code

```markdown
# reflectx

The sqlx package has special reflect needs.  In particular, it needs to:

* be able to map a name to a field
* understand embedded structs
* understand mapping names to fields by a particular tag
* user specified name -> field mapping functions

These behaviors mimic the behaviors by the standard library marshallers and also the
behavior of standard Go accessors.

The first two are amply taken care of by `Reflect.Value.FieldByName`, and the third is
addressed by `Reflect.Value.FieldByNameFunc`, but these don't quite understand struct
tags in the ways that are vital to most marshallers, and they are slow.

This reflectx package extends reflect to achieve these goals.

```



## Overview

reflectx

This file contains 17 lines of markdown code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

