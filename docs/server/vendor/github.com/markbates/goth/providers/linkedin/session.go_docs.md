# session.go

## File Metadata
- **Path**: `server/vendor/github.com/markbates/goth/providers/linkedin/session.go`
- **Size**: 1,411 bytes
- **Language**: go
- **Lines**: 58

## Source Code

```go
package linkedin

import (
	"encoding/json"
	"errors"
	"time"

	"github.com/markbates/goth"
)

// Session stores data during the auth process with Linkedin.
type Session struct {
	AuthURL     string
	AccessToken string
	ExpiresAt   time.Time
}

// GetAuthURL will return the URL set by calling the `BeginAuth` function on the Linkedin provider.
func (s Session) GetAuthURL() (string, error) {
	if s.AuthURL == "" {
		return "", errors.New(goth.NoAuthUrlErrorMessage)
	}
	return s.AuthURL, nil
}

// Authorize the session with Linkedin and return the access token to be stored for future use.
func (s *Session) Authorize(provider goth.Provider, params goth.Params) (string, error) {
	p := provider.(*Provider)
	token, err := p.config.Exchange(goth.ContextForClient(p.Client()), params.Get("code"))
	if err != nil {
		return "", err
	}

	if !token.Valid() {
		return "", errors.New("Invalid token received from provider")
	}

	s.AccessToken = token.AccessToken
	s.ExpiresAt = token.Expiry
	return token.AccessToken, err
}

// Marshal the session into a string
func (s Session) Marshal() string {
	b, _ := json.Marshal(s)
	return string(b)
}

func (s Session) String() string {
	return s.Marshal()
}

// UnmarshalSession will unmarshal a JSON string into a session.
func (p *Provider) UnmarshalSession(data string) (goth.Session, error) {
	s := Session{}
	err := json.Unmarshal([]byte(data), &s)
	return &s, err
}

```



## Overview

This is a go file.

This file contains 58 lines of go code.

## Detailed Analysis

**Types**: Session

**Functions**: GetAuthURL, Authorize, Marshal, String, UnmarshalSession

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

