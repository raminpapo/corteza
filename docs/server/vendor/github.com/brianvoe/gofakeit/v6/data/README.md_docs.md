# README.md

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/data/README.md`
- **Size**: 491 bytes
- **Language**: markdown
- **Lines**: 33

## Source Code

```markdown
# Gofakeit Data

Gofakeit data set

## List

```go
List()
```

## Get/Set/Remove Data

```go
data.Get("desserts")

data.Set("desserts", map[string][]string{
    "cake":      {"chocolate", "vanilla"},
    "pie":       {"apple", "pecan"},
    "ice cream": {"strawberry", "vanilla"},
})

data.Remove("desserts")
```

## Get/Set/Remove Sub Data

```go
data.GetSubData("desserts", "cake")

data.SetSub("desserts", "cake", []string{"chocolate", "vanilla"})

data.RemoveSub("desserts", "cake")
```

```



## Overview

Gofakeit Data

This file contains 33 lines of markdown code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

