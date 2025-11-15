# events.yaml

## File Metadata
- **Path**: `server/compose/service/event/events.yaml`
- **Size**: 2,466 bytes
- **Language**: yaml
- **Lines**: 106

## Source Code

```yaml
compose:
  on: ['manual', 'interval', 'timestamp']

compose:namespace:
  on: ['manual']
  ba: ['create', 'update', 'delete']
  props:
    - name: 'namespace'
      type: '*types.Namespace'
    - name: 'oldNamespace'
      type: '*types.Namespace'
      immutable: true
  constraints:
    - name: namespace.handle
    - name: namespace.name

compose:page:
  on: ['manual']
  ba: ['create', 'update', 'delete']
  props:
    - name: 'page'
      type: '*types.Page'
    - name: 'oldPage'
      type: '*types.Page'
      immutable: true
    - name: 'namespace'
      type: '*types.Namespace'
      immutable: true
    - name: 'selected'
      type: '[]interface{}'
      immutable: true
  constraints:
    - name: namespace.handle
    - name: namespace.name
    - name: page.handle
    - name: page.name

compose:page-layout:
  on: ['manual']
  ba: ['create', 'update', 'delete']
  props:
    - name: 'pageLayout'
      type: '*types.PageLayout'
    - name: 'oldPageLayout'
      type: '*types.PageLayout'
      immutable: true
    - name: 'namespace'
      type: '*types.Namespace'
      immutable: true
    - name: 'selected'
      type: '[]interface{}'
      immutable: true
  constraints:
    - name: namespace.handle
    - name: namespace.name
    - name: pageLayout.handle
    - name: pageLayout.name

compose:module:
  on: ['manual']
  ba: ['create', 'update', 'delete']
  props:
    - name: 'module'
      type: '*types.Module'
    - name: 'oldModule'
      type: '*types.Module'
      immutable: true
    - name: 'namespace'
      type: '*types.Namespace'
      immutable: true
  constraints:
    - name: namespace.handle
    - name: namespace.name
    - name: module.handle
    - name: module.name

compose:record:
  on: ['manual', 'iteration']
  ba: ['create', 'update', 'delete', 'undelete']
  props:
    - name: 'record'
      type: '*types.Record'
    - name: 'oldRecord'
      type: '*types.Record'
      immutable: true
    - name: 'module'
      type: '*types.Module'
      immutable: true
    - name: 'namespace'
      type: '*types.Namespace'
      immutable: true
    - name: 'recordValueErrors'
      type: '*types.RecordValueErrorSet'
    - name: 'selected'
      type: '[]interface{}'
      immutable: true

  constraints:
    - name: namespace.handle
    - name: namespace.name
    - name: module.handle
    - name: module.name
    - name: record.created-at
    - name: record.updated-at
    - name: record.deleted-at
    - name: record.values.*

```



## Overview

This is a yaml file.

This file contains 106 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

