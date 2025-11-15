# logs.ts

## File Metadata
- **Path**: `server/webconsole/src/libs/logs.ts`
- **Size**: 1,241 bytes
- **Language**: typescript
- **Lines**: 53

## Source Code

```typescript
import axios from 'axios'
import type { AxiosInstance, AxiosRequestConfig } from 'axios'

export interface LogEntry {
  ts: Date
  level: string
  logger: string
  msg: string
  index: number
  extra?: Record<string, unknown>
}

interface LogEntryResponse extends Omit<LogEntry, 'ts'> {
  ts: string
  [_:string]: unknown
}

interface LogFetchParams {
  after?: number
  limit?: number
}


let baseURL = '/console'

const storedBaseURL = window.localStorage.getItem('console-api-base-url')
if (storedBaseURL !== null) {
  baseURL = storedBaseURL
  console.warn('using base URL from local store (key: console-api-base-url)', { baseURL })
}

export async function fetchLoggedEvents (params: LogFetchParams = {}): Promise<Array<LogEntry>> {
  const config: AxiosRequestConfig = {
    params
  }

  return api()
    .get<Array<LogEntryResponse>>('/server-log-feed.json', config)
    .then(({ data }) => {
      return data.map(({ ts, index, level, logger, msg, ...extra }) => ({
        ts: new Date(Date.parse(ts)),
        index,
        level,
        logger,
        msg,
        extra: Object.getOwnPropertyNames(extra).length > 0 ? extra : undefined
      }))
    })
}

function api(): AxiosInstance {
  return axios.create({ baseURL })
}

```



## Overview

This is a typescript file.

This file contains 53 lines of typescript code.

## Detailed Analysis

**Functions**: fetchLoggedEvents, api

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

