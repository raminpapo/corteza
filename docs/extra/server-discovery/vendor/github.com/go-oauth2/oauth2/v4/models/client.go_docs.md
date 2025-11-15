# client.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-oauth2/oauth2/v4/models/client.go`
- **Size**: 440 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package models

// Client client model
type Client struct {
	ID     string
	Secret string
	Domain string
	UserID string
}

// GetID client id
func (c *Client) GetID() string {
	return c.ID
}

// GetSecret client secret
func (c *Client) GetSecret() string {
	return c.Secret
}

// GetDomain client domain
func (c *Client) GetDomain() string {
	return c.Domain
}

// GetUserID user id
func (c *Client) GetUserID() string {
	return c.UserID
}

```



## Overview

Client client model

This file contains 29 lines of go code.

## Detailed Analysis

**Types**: Client

**Functions**: GetID, GetSecret, GetDomain, GetUserID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

