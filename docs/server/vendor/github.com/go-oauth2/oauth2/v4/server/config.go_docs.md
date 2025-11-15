# config.go

## File Metadata
- **Path**: `server/vendor/github.com/go-oauth2/oauth2/v4/server/config.go`
- **Size**: 1,435 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package server

import (
	"net/http"
	"time"

	"github.com/go-oauth2/oauth2/v4"
)

// Config configuration parameters
type Config struct {
	TokenType                   string                // token type
	AllowGetAccessRequest       bool                  // to allow GET requests for the token
	AllowedResponseTypes        []oauth2.ResponseType // allow the authorization type
	AllowedGrantTypes           []oauth2.GrantType    // allow the grant type
	AllowedCodeChallengeMethods []oauth2.CodeChallengeMethod
	ForcePKCE                   bool
}

// NewConfig create to configuration instance
func NewConfig() *Config {
	return &Config{
		TokenType:            "Bearer",
		AllowedResponseTypes: []oauth2.ResponseType{oauth2.Code, oauth2.Token},
		AllowedGrantTypes: []oauth2.GrantType{
			oauth2.AuthorizationCode,
			oauth2.PasswordCredentials,
			oauth2.ClientCredentials,
			oauth2.Refreshing,
		},
		AllowedCodeChallengeMethods: []oauth2.CodeChallengeMethod{
			oauth2.CodeChallengePlain,
			oauth2.CodeChallengeS256,
		},
	}
}

// AuthorizeRequest authorization request
type AuthorizeRequest struct {
	ResponseType        oauth2.ResponseType
	ClientID            string
	Scope               string
	RedirectURI         string
	State               string
	UserID              string
	CodeChallenge       string
	CodeChallengeMethod oauth2.CodeChallengeMethod
	AccessTokenExp      time.Duration
	Request             *http.Request
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Types**: Config, AllowGetAccessRequest, AllowedGrantTypes, AllowedCodeChallengeMethods, AuthorizeRequest

**Functions**: NewConfig

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

