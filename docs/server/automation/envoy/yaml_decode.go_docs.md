# yaml_decode.go

## File Metadata
- **Path**: `server/automation/envoy/yaml_decode.go`
- **Size**: 397 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package envoy

import (
	"github.com/cortezaproject/corteza/server/pkg/envoyx"
	"gopkg.in/yaml.v3"
)

func (d *auxYamlDoc) unmarshalTriggersExtendedNode(dctx documentContext, n *yaml.Node, meta ...*yaml.Node) (out envoyx.NodeSet, err error) {
	return d.unmarshalTriggerNode(dctx, n, meta...)
}

func (d *auxYamlDoc) unmarshalYAML(k string, n *yaml.Node) (out envoyx.NodeSet, err error) { return }

```



## Overview

This is a go file.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: unmarshalTriggersExtendedNode, unmarshalYAML

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

