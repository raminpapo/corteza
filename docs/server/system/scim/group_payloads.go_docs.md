# group_payloads.go

## File Metadata
- **Path**: `server/system/scim/group_payloads.go`
- **Size**: 1,490 bytes
- **Language**: go
- **Lines**: 61

## Source Code

```go
package scim

import (
	"encoding/json"
	"fmt"
	"github.com/cortezaproject/corteza/server/system/types"
	"io"
	"strconv"
)

const (
	urnGroup                   = "urn:ietf:params:scim:schemas:core:2.0:Group"
	groupLabel_SCIM_externalId = "SCIM_externalId"
)

type (
	groupResourceResponse struct {
		Schemas    []string      `json:"schemas"`
		Meta       *metaResponse `json:"meta,omitempty"`
		ID         string        `json:"id,omitempty"`
		ExternalId string        `json:"externalId,omitempty"`
		Name       string        `json:"displayName"`
	}

	groupResourceRequest struct {
		Schemas    []string      `json:"schemas"`
		Meta       *metaResponse `json:"meta,omitempty"`
		ExternalId *string       `json:"externalId,omitempty"`
		Name       *string       `json:"displayName"`
	}
)

func newGroupResourceResponse(u *types.Role) *groupResourceResponse {
	rsp := &groupResourceResponse{
		Schemas:    []string{urnGroup},
		Meta:       newGroupMetaResponse(u),
		ID:         strconv.FormatUint(u.ID, 10),
		ExternalId: u.Labels[groupLabel_SCIM_externalId],
		Name:       u.Name,
	}

	return rsp
}

func (req *groupResourceRequest) decodeJSON(r io.Reader) error {
	if err := json.NewDecoder(r).Decode(req); err != nil {
		return fmt.Errorf("could not decode group payload: %w", err)
	}

	return nil
}

func (req *groupResourceRequest) applyTo(u *types.Role) {
	if req.Name != nil {
		u.Name = *req.Name
	}

	if req.ExternalId != nil {
		u.SetLabel("SCIM_externalId", *req.ExternalId)
	}
}

```



## Overview

This is a go file.

This file contains 61 lines of go code.

## Detailed Analysis

**Functions**: newGroupResourceResponse, decodeJSON, applyTo

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

