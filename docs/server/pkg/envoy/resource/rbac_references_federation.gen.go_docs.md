# rbac_references_federation.gen.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/rbac_references_federation.gen.go`
- **Size**: 1,646 bytes
- **Language**: go
- **Lines**: 56

## Source Code

```go
package resource

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//

import (
	"github.com/cortezaproject/corteza/server/federation/types"
)

// FederationNodeRbacReferences generates RBAC references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func FederationNodeRbacReferences(node string) (res *Ref, pp []*Ref, err error) {
	if node != "*" {
		res = &Ref{ResourceType: types.NodeResourceType, Identifiers: MakeIdentifiers(node)}
	}

	return
}

// FederationExposedModuleRbacReferences generates RBAC references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func FederationExposedModuleRbacReferences(nodeID string, exposedModule string) (res *Ref, pp []*Ref, err error) {
	if nodeID != "*" {
		pp = append(pp, &Ref{ResourceType: types.NodeResourceType, Identifiers: MakeIdentifiers(nodeID)})
	}
	if exposedModule != "*" {
		res = &Ref{ResourceType: types.ExposedModuleResourceType, Identifiers: MakeIdentifiers(exposedModule)}
	}

	return
}

// FederationSharedModuleRbacReferences generates RBAC references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func FederationSharedModuleRbacReferences(nodeID string, sharedModule string) (res *Ref, pp []*Ref, err error) {
	if nodeID != "*" {
		pp = append(pp, &Ref{ResourceType: types.NodeResourceType, Identifiers: MakeIdentifiers(nodeID)})
	}
	if sharedModule != "*" {
		res = &Ref{ResourceType: types.SharedModuleResourceType, Identifiers: MakeIdentifiers(sharedModule)}
	}

	return
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.


This file contains 56 lines of go code.

## Detailed Analysis

**Functions**: FederationNodeRbacReferences, FederationExposedModuleRbacReferences, FederationSharedModuleRbacReferences

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

