# model.go

## File Metadata
- **Path**: `server/vendor/github.com/gabriel-vasile/mimetype/internal/magic/model.go`
- **Size**: 753 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package magic

// Glb matches a glTF model format file.
// GLB is the binary file format representation of 3D models save in
// the GL transmission Format (glTF).
// see more: https://docs.fileformat.com/3d/glb/
//           https://www.iana.org/assignments/media-types/model/gltf-binary
// GLB file format is based on little endian and its header structure
// show  below:
//
// <-- 12-byte header                             -->
// | magic            | version          | length   |
// | (uint32)         | (uint32)         | (uint32) |
// | \x67\x6C\x54\x46 | \x01\x00\x00\x00 | ...      |
// | g   l   T   F    | 1                | ...      |
var Glb = prefix([]byte("\x67\x6C\x54\x46\x02\x00\x00\x00"),
	[]byte("\x67\x6C\x54\x46\x01\x00\x00\x00"))

```



## Overview

Glb matches a glTF model format file.
GLB is the binary file format representation of 3D models save in
the GL transmission Format (glTF).
see more: https://docs.fileformat.com/3d/glb/
https://www.iana.org/assignments/media-types/model/gltf-binary
GLB file format is based on little endian and its header structure
show  below:

<-- 12-byte header                             -->
| magic            | version          | length   |
| (uint32)         | (uint32)         | (uint32) |
| \x67\x6C\x54\x46 | \x01\x00\x00\x00 | ...      |
| g   l   T   F    | 1                | ...      |

This file contains 17 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

