# compose_module.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/compose_module.go`
- **Size**: 1,444 bytes
- **Language**: go
- **Lines**: 68

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	systemTypes "github.com/cortezaproject/corteza/server/system/types"
)

type (
	mappingTpl struct {
		resource.MappingTpl `yaml:",inline"`
	}
	mappingTplSet []*mappingTpl

	composeRecordTpl struct {
		Source string `yaml:"from"`

		Key         []string
		Mapping     mappingTplSet
		Defaultable bool
	}

	composeModule struct {
		res    *types.Module
		fields composeModuleFieldSet
		ts     *resource.Timestamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		relNs        *types.Namespace
		refNamespace string
		rbac         rbacRuleSet
		locale       resourceTranslationSet

		recTpl *composeRecordTpl
	}
	composeModuleSet []*composeModule

	composeModuleField struct {
		res  *types.ModuleField
		ts   *resource.Timestamps
		cfg  *EncoderConfig
		expr composeModuleFieldExpr

		relMod   *types.Module
		relRoles systemTypes.RoleSet

		rbac   rbacRuleSet
		locale resourceTranslationSet
	}
	composeModuleFieldSet []*composeModuleField

	// aux struct for decoding module field expressions
	composeModuleFieldExpr types.ModuleFieldExpr
)

func (nn composeModuleSet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.encoderConfig = cfg
	}
}

func (ff composeModuleFieldSet) configureEncoder(cfg *EncoderConfig) {
	for _, f := range ff {
		f.cfg = cfg
	}
}

```



## Overview

This is a go file.

This file contains 68 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder, configureEncoder

## Related Files

- Test: [compose_module_test.go](./compose_module_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

